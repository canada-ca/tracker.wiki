# Coding Conventions

## Python

* In order to ensure standard format across our Python code base, all Python code should be [run through Black](https://github.com/psf/black) before being committed to the repository
* Code should also adhere to [the PEP 8 standard](https://www.python.org/dev/peps/pep-0008/) paying special attention to class/method/variable naming conventions
* Variables/methods that contain/return collections should be pluralized.
* Model classes return a single instance and should be singular
* Methods of a class should not be prefixed with the name of the class: ie: user.user_name > user.name

## React

* In order to ensure standard format across our React code base, all React code should be [run through Prettier](https://prettier.io/) before being committed to the repository

# Work Flow

## Git Branching

* Feature branches should only encompass a single feature and be short lived (1-2 days) -- each branch will be reviewed by at least 2 team members before being squashed and merged

## Schema Faker

* [GraphQL Faker](https://github.com/APIs-guru/graphql-faker) will be used as a starting point to determine exactly what data the front end developers need from the API
* Once the data required has been determined, the front end design work can commence, and the real API calls can be implemented.  No new API calls should be implemented unless explicitly asked for via our faker file
