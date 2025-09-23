# SCMP

## Introduction

The purpose of this SCMP is to establish policies and procedures for managing software configuration items (CIs) throughout the ClosIT project lifecycle. It ensures consistency, integrity, and traceability of code, documentation, and related artifacts. This document also defines processes for documenting the project’s code, component and version control naming conventions, and establishes a process for requesting and accepting changes to the project’s source code.

The scope of this SCMP covers:

- Source code (frontend, backend, Firebase functions)
- Database schema definitions (Firestore models)
- API integrations (AccuWeather, Gemini, Canva AI)
- Documentation (requirements, design docs, SPMP, test reports)
- Deployment artifacts (builds, CI/CD pipeline, Firebase hosting)

## Configuration Identification

The ClosIT project will be split into two main components within a single 'mono' GitHub repository: a `frontend` component and a `backend` component. The frontend will contain the user facing code and components and includes a NuxtJS/React based application. The backend will encompass all Firebase endpoints that will be responsible for interacting with the Firebase Database and making calls to external APIs. Changes to these components will be done via Pull Request to the ‘main’ branch of our repository from a ‘feature/issue’ branch and will have to be approved by at least one other member of the team before being merged. Once a release cadence has been reached, a ‘release’ branch will be created for each new version. This branch will be the source of truth for that release and all feature branches will be based on it. When a release branch is ready for production, a pull request will be created to merge that release branch to the main branch. Release version numbers will follow the major.minor.patch semantic versioning scheme, for example: 1.00.00 A release branch and its merge to the main branch will be an official product baseline. ‘Feature’ or ‘Issue’ branches will be named by their respective issue number on Github: 00-name-of-issue. A wiki page should also be created for each feature or issue to document the feature and its capabilities.

## Configuration Control

To request changes to the source code ( i.e. a new feature request), a ticket/issue should be created on the appropriate project on Github, with the appropriate `frontend` or `backend` tag. Presently, there is one project for all development related tasks that uses these tags to sort accordingly, but in the future, this could be split between the two separate components. The feature request will be reviewed by a member of the development team, given a due date, timeline and assignee, and added to the project roadmap. When the work on the issue has been completed, a pull request will be made to the release branch, with another member of the development team being added as a reviewer. The code to be merged must meet all coding style guides, pass any tests, and include a wiki page that documents and describes the changes.

## Configuration Status Accounting

The roadmap and history of changes requests will be tracked through Github’s issue tracking, along with using the built in start and end dates on tasks, and visualised on the roadmap view. It will be managed collectively during a weekly task-prioritization meeting. Each pull request to both the release and main branches will serve as tracking of when changes were made and approved and should be attached to an issue created for time and process tracking. A wiki page will also be created for each major release with sub pages for all issues that are included in that release.

##Configuration Audits
After each release, a member of the development team, on a rotating basis, will go through the list of associated issues that were included in the release and ensure that there is a wiki page associated with each new feature. If there is one missing, a ticket will be created for the assignee on that issue to create the wiki page and document their work.

## Tools and Technologies

We will be using Github and Git as our main version control software. Our CI/CD pipeline for the frontend component will be managed through Github actions and connected to Netlify for deployments and builds. For Firebase functions and database deployments, we will use the built in Firebase CLI commands.

- Version Control and Tracking - Github
- Build Automation and CI/CD - Github Actions → Netlify, Firebase CLI/Github Actions → Firebase
- API Key Management - keys will be stored in the Firebase database with access restricted to certain Firebase functions

## Roles and Responsibilities

- Configuration Manager (Dhruv Prajapati): Oversees configuration control, approves merges, manages baselines.

- Frontend Developer (Jason Fong): Manages React/TypeScript code and integration with Firebase.

- Database Architect (Evyn Newton): Defines and maintains Firestore schema, validates data consistency.

- All Developers: Follow branch policy, review PRs, document changes.

- QA/Testers (shared): Run audits, validate changes, verify deployment stability.
