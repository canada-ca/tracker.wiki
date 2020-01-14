# Backend Tasks
* Finalize deployment infrastructure
    * DB && DB Schema (currently Postgres w/ jsonb fields: [see here for current schema.](https://dbdiagram.io/d/5e163120edf08a25543fbfa3))
    * Tasking and Scheduling: Celery/Redis
    * CSP and deployment types (K8s, Terraform, small containerized deploy, etc...)
* Scanners
    * Determine which scanners to use for https/hsts/ssl/dmarc/spf/dkim
        * Currently using: SSLYZE, PSHTT, checkdmarc, dkimpy
    * Containerize scanners
    * Three types of scans: scheduled/system initiated, user initiated, adhoc email address
    * Scan caching should be possible for user initiated scans that occur too closely to other scans on the same domains
* Installer

# UI Tasks
* Determine whether we will use track-web or move in a new direction in order to properly support things like mobile devices (most likely needs to be TW for initial release)
* Incorporate the following functionality:
    * Login/Auth (see CDS' Notification repo for an example -- should be able to do standalone auth and accommodate GoC SSO)
    * User Roles (System Admin, Organization Admin, Read Only user, etc....)
    * User Management (admins -> *.*, Org Admin -> Org users, etc...)
    * Domain Management (add/edit/remove domains, domain validation)
    * Historical analysis (i.e. notice config changes)
    * Provide organization wide or domain specific reports
    * Admin dashboard??
* Translation of all text for OL requirements
* Accessibility audit (does such a thing exist?)

# API
* Develop fully featured REST API

# Scoring
* Develop heuristics/scoring for scans, interpret results, and link to associated guidance (also identify phase according to CCCS implementation guidance) 

# CI Pipeline
* Proper Dev/Staging/Prod environments for releases
* Tagged container builds
* CircleCI

# Testing
* Implement testing in accordance with the test cases wiki page
