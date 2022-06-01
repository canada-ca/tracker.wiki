The [monorepo](https://en.wikipedia.org/wiki/Monorepo) pattern is commonly [used alongside microservice architecture](https://circleci.com/blog/monorepo-dev-practices/). While Cloudbuild itself works nicely with monorepos, Google's [Cloudbuild GitHub Integration](https://github.com/marketplace/google-cloud-build) does not. It expects a single `cloudbuild.yaml` file in the repo root, while in a monorepo, services are parcelled off in subfolders each containing their own separate `cloudbuild.yaml` with the steps needed to build that service. 

Without being able to use the existing cloudbuild integration we have two problems:
* getting notifications from GitHub to Cloudbuild
* getting notifications from Cloudbuild to GitHub

This sheds some light on how we solve these problems for Tracker.

## From GitHub to Cloudbuild

We use a [Cloud Source repository](https://source.cloud.google.com/track-compliance/github_canada-ca_tracker?authuser=2) to mirror our GitHub repo inside GCP. This is done via a [webhook](https://github.com/canada-ca/tracker/settings/hooks) which is created when setting up the mirror.

![image](https://user-images.githubusercontent.com/109692/171496443-fddc8123-68c1-474a-85d2-fae8f500b450.png)

When we create [triggers](https://cloud.google.com/build/docs/triggers), those triggers fire based on events from the mirrored repository.

![image](https://user-images.githubusercontent.com/109692/171491470-f91fe37c-e8f7-4039-af6d-73ae59aec965.png)

## From Cloudbuild to GitHub

With build triggers firing based on events in the mirrored repo, we have to communicate the build status back to GitHub itself. Cloudbuild [publishes build status changes](https://cloud.google.com/build/docs/subscribe-build-notifications) to a Cloud Pub/Sub topic called cloud-builds.

Subscribing to that channel, converting the events to GitHub format and sending them is the job of the [cloudbuild-status-reporter](https://github.com/sleepycat/cloudbuild-status-reporter). It runs in [Cloud Run](https://cloud.google.com/run) so we don't have to worry that it will get overwhelmed with the number of events that happen.

### The image

The image in our registry was created by building an image for our project and pushing it:
```sh
git clone https://github.com/sleepycat/cloudbuild-status-reporter.git && cd cloudbuild-status-reporter
docker build -t gcr.io/track-compliance/cloudbuild-status-reporter .
docker push gcr.io/track-compliance/cloudbuild-status-reporter
```

### Deploying the image

Any updates to the env vars for the status-reporter will require you to redeploy. That's done like this:

```sh
gcloud beta run deploy --service-account=build-trigger-viewer@track-compliance.iam.gserviceaccount.com --platform=managed --region=us-central1 --update-env-vars=GCP_PROJECT=track-compliance,GITHUB_TOKEN=ghp_longghtoken,REPO_NAME=tracker,REPO_OWNER=canada-ca --allow-unauthenticated --image gcr.io/track-compliance/cloudbuild-status-reporter cloudbuild-status-reporter
```

### Details

The annoying first time setup stuff is detailed in the [cloudbuild-status-reporter repo](https://github.com/sleepycat/cloudbuild-status-reporter) and also covered in Google's documentation on [triggering Cloud run from PubSub](https://cloud.google.com/run/docs/tutorials/pubsub). These steps shouldn't need to be repeated.