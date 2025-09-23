# **SPMP**

## **Introduction**

The purpose of this project is to create a tool that helps users automatically generate various clothing combinations from their existing wardrobe, using a weather API to tailor outfits to specific climate conditions along with other factors such as seasons, events, etc.

Given the short timeframe allotted to us during the semester and limited manpower provided, the scope of the project will be limited to the core functionalities. These include allowing a user to input clothing items to a database, reading current local weather forecasts from an API, using a language model to recommend corresponding outfits from the database, and displaying the output on a front-end user interface.

## **Project Organization**

Taking our numbers into account, tasks will be distributed as evenly as possible between the team members, with each focusing on multiple aspects of the project. Roles and responsibilities will be coordinated beforehand as a group using a more function oriented method of delegating tasks.

Primary Roles  
**Dhruv Prajapati \-** Frontend developer, Frontend/backend integration engineer, Configuration manager, QA  
**Evyn Newton \-** Database architect, Frontend developer, UX designer, Configuration/Github organization and repository manager, CI/CD manager  
**Jason Fong \-** Frontend/Backend developer, QA and testing, meeting/task coordinator, documentation writer

## **Managerial process**

Risk Management

| Potential Risk           | Likelihood | Impact | Managing cost | Priority | Mitigation                                                |
| :----------------------- | :--------: | :----: | :-----------: | :------: | :-------------------------------------------------------- |
| Scalability/ Performance |     10     |   9    |       6       |    1     | Avoid, design robust scalable backend                     |
| Data Loss                |     2      |   10   |       8       |    2     | Avoid, redistribute tasks and buffer in schedule          |
| Security/Attacks         |     7      |  3-10  |       9       |    3     | Avoid, follow best practices Conquer, constant monitoring |
| Integration Failures     |     4      |   8    |       5       |    4     | Conquer, address issues as necessary                      |
| Legal Compliance         |     2      |   7    |       4       |    5     | Conquer, provide anonymity and privacy policy             |
| API Reliability          |     5      |   8    |       7       |    6     | Avoid, Fallback API                                       |
| Sustainability           |     5      |   6    |       5       |    7     | Avoid, efficient data hosting/API usage                   |

### Monitoring and Control

Github’s provided project board and roadmap will be used for monitoring development progress, while performance will be assessed by running test suites encompassing all aspects of our design including automated unit tests, integration tests, and end-to-end tests using Playwright.

### Resource allocation

With no monetary budget provided, we intend to make the most of free service tiers for APIs and databases, open-source frameworks, and available hardware. We also chose a set of development and productivity tools with the same constraints in mind, listed below. As previously noted, roles have been allocated between each member, with time allocation heavily dependent on availability and weekly tasks set out to be completed by each person.

## **Technical Process**

Alongside weekly meetings held during the time allotted to us during class, we plan to meet weekly on Thursdays to share progress, collaborate on group assignments, and determine our next objectives, following an Agile-like development schedule and methodology.

**Work Elements and Schedule**

### **Work Breakdown Structure (WBS)**

1. Requirement Documents & SCMP,SPMP
2. Database schema & design
3. Frontend setup & wireframes UI/UX
4. Backend API & Firebase integration
5. Internal Database API Endpoints
6. Weather \+ Gemini API integration
7. Outfit recommendation engine
8. Testing & validation
9. Documentation & presentation

Estimation and Scheduling

This project is expected to be completed over the duration of the semester, with a breakdown as follows:

| 9/2-9/16 | Weeks 1-3 | Development planning, Create initial documentation                                                                                  |
| :------- | :-------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| 9/18     | Week 3.5  | Documentation, Start _Sprint 1_                                                                                                     |
| 9/23     | Week 4    | Continue _Sprint 1_, Create a basic functional end-end release, SCMP/SPMP documents due, UX/UI Design, initial backend API setup    |
| 9/30     | Week 5    | Continue _Sprint 1_, SRS Document Due, also make presentation, start on frontend                                                    |
| 10/7     | Week 6    | Project Initial presentation, Reassess timeline, Start _Sprint 2,_ user closet interaction endpoints                                |
| 10/14    | Week 7    | NO CLASS, Continue _Sprint 2_, accuweather integration endpoints                                                                    |
| 10/21    | Week 8    | Midterm, Start _Sprint 3,_ Gemini Integration endpoints                                                                             |
| 10/28    | Week 9    | Continue _Sprint 3 \-_ SDD Document, Calls to gemini endpoints with internal closet data and weather data for outfit recommendation |
| 11/4     | Week 10   | SDD Document Due, Start _Sprint 4 \-_ Continue integrations                                                                         |
| 11/11    | Week 11   | Continue _Sprint 4_ \- Any stretch goals                                                                                            |
| 11/18    | Week 12   | Start _Sprint 5 \-_ E2E tests and documentation                                                                                     |
| 11/25    | Week 13   | Continue _Sprint 5 \-_ E2E tests and documentation                                                                                  |
| 12/2     | Week 14   | Short _Sprint 6_ \- BUG FIXES FOR PRESENTATION (INTERNAL MVP DUE), also make presentation                                           |
| 12/9     | Week 15   | Project Final Presentation                                                                                                          |
| 12/16    | Week 16   | Final Exam, no project activity                                                                                                     |

## **Supporting Process Plans**

- **Software Configuration Management Plan (SCMP):** GitHub branching strategy (`main`, `dev`, `feature/*`), version control, issue tracking.
- **Quality Assurance Plan:** Peer reviews, automated tests, functional validation against requirements.
- **Verification & Validation Plan:** Unit tests, integration tests, system tests, Beta/user acceptance testing with sample data.

## **Development and Productivity Tools \-**

**Scheduling \-** Github Projects Roadmap and Google Calendar  
**Task management \-** Github Projects Board  
**Documentation \-** Github Wiki and Google Drive for shared documents  
**Design \-** Figma  
**Software/Database Design \-** drawio.com  
**Configuration Management \-** Github  
**Development environment \-** Visual Studio Code  
**CI/CD \-** Github Actions → Netlify, CLI → Firebase deploy  
**Language \-** Typescript, Python  
**Libraries \-** NextJS \+ React, Firebase SDK  
**Code Style and Linting \-** ESLint  
**End to end testing library** **\-** Playwright (https://playwright.dev/docs/intro)
