# Project Development Weekly Progress Report #3

**Team Name:** Collaborative Science Platform

**Date:** 17.10.2023

## Progress Summary
**This week** we focused on learning backend and frontend technologies. Creating the structure of out project. Creating first pages of the application.

**Subteams:**
- **Front-end Team**: Zülal, Bengisu, Abdullah, Mehmet, Ömer Faruk, Leyla
- **Back-end Team**: Ömer Şükrü, Ahmed Bera, Oğuz, Hakan, Arda, Ali Mert

**Our objective for the following week** 

## What was planned for the week? How did it go?
| Description | Issue | Assignee | Due | Estimated Duration | Actual Duration |
| --- | --- | --- | --- | --- | --- |
| Updating the requirements according to the decisions taken and discussions with the product owner | [#260](https://github.com/bounswe/bounswe2023group9/issues/260) | Team | 13.10.2023 | 1hr | 1.5hr |
| Updating the UML diagrams according to the updates in the requirements | [#261](https://github.com/bounswe/bounswe2023group9/issues/261) | Team | 17.10.2023 | 3hr | |
| Review of the Project Plan | [#252](https://github.com/bounswe/bounswe2023group9/issues/252) | Team | 12.10.2023 | 1hr | 1.5hr |
| Review of the RAM table | [#262](https://github.com/bounswe/bounswe2023group9/issues/262) | Team | 12.10.2023 | 1hr | 1h.5r|
| Designing file structure outlines for front-end | [#254](https://github.com/bounswe/bounswe2023group9/issues/254) | Front-end Team | 13.10.2023 | 2hr | 1.5hr |
| Designing file structure outlines for back-end | [#263](https://github.com/bounswe/bounswe2023group9/issues/263) | Back-end Team | 13.10.2023 | 2hr | 2hr |
| Deciding and setting up development, testing environment | [#264](https://github.com/bounswe/bounswe2023group9/issues/264) | Team | 13.10.2023 | 2hr | 2hr |
| Defining authentication mechanisms  | [#265](https://github.com/bounswe/bounswe2023group9/issues/265) | Team | 13.10.2023 | 2hr | 1.5hr |
| Creating User Models  | [#255](https://github.com/bounswe/bounswe2023group9/issues/255) | Back-end Team | 15.10.2023 | 5hr |1hr|
| Signup Page POST API | [#256](https://github.com/bounswe/bounswe2023group9/issues/256) | Back-end Team | 15.10.2023 | 3hr |2hr|
| Login Page POST API | [#257](https://github.com/bounswe/bounswe2023group9/issues/257) | Back-end Team | 15.10.2023 | 3hr |2hr|
| Signup Page | [#266](https://github.com/bounswe/bounswe2023group9/issues/266) | Front-end Team | 17.10.2023 | 5hr | 6hr |
| Login Page | [#267](https://github.com/bounswe/bounswe2023group9/issues/267) | Front-end Team | 17.10.2023 | 5hr | 5hr |


## Completed tasks that were not planned for the week
| Description  | Issue | Assignee | Due | PR |
| -------- | ----- | -------- | --- | --- |
| Get authenticated user API is written | [#275](https://github.com/bounswe/bounswe2023group9/issues/275) | Ömer Şükrü | 30mins | -- |
| CORS policy implamentation | [#279](https://github.com/bounswe/bounswe2023group9/issues/279) | Hakan | 1hr | -- |
| Implamenting Tests for API | [#279](https://github.com/bounswe/bounswe2023group9/issues/279) | Backend Team | 1hr | -- |

## Planned vs. Actual
- We planned to update UML diagrams according to changes in the requirements. However we decided wait for the requirement revision of the product owner before updating the diagrams.
- This week we planned to create all user models however we decided to implement only the basic user model since we won't need other models for now. So we decided to postpone implementing other models. 

## Your plans for the next week
| Description | Issue | Assignee | Due | Estimated Duration |
| --- | --- | --- | --- | --- |
|  | [#260](https://github.com/bounswe/bounswe2023group9/issues/260) | Team | 24.10.2023 | hr |
|  | [#261](https://github.com/bounswe/bounswe2023group9/issues/261) | Team | 24.10.2023 | hr |
|  | [#252](https://github.com/bounswe/bounswe2023group9/issues/252) | Team | 24.10.2023 | hr |
|  | [#262](https://github.com/bounswe/bounswe2023group9/issues/262) | Team | 24.10.2023 | hr |
|  | [#254](https://github.com/bounswe/bounswe2023group9/issues/254) | Front-end Team | 24.10.2023 | hr |
|  | [#263](https://github.com/bounswe/bounswe2023group9/issues/263) | Back-end Team | 24.10.2023 | hr |
|  | [#264](https://github.com/bounswe/bounswe2023group9/issues/264) | Team | 24.10.2023 | hr |
|  | [#265](https://github.com/bounswe/bounswe2023group9/issues/265) | Team | 24.10.2023 | hr |
|  | [#255](https://github.com/bounswe/bounswe2023group9/issues/255) | Back-end Team | 24.10.2023 | hr |
|  | [#256](https://github.com/bounswe/bounswe2023group9/issues/256) | Back-end Team | 24.10.2023 | hr |
|  | [#257](https://github.com/bounswe/bounswe2023group9/issues/257) | Back-end Team | 24.10.2023 | hr |
|  | [#266](https://github.com/bounswe/bounswe2023group9/issues/266) | Front-end Team | 24.10.2023 | hr |
|  | [#267](https://github.com/bounswe/bounswe2023group9/issues/267) | Front-end Team | 24.10.2023 | hr |


## Risks
-

## Participants
- Ahmed Bera Pay
- Ahmet Abdullah Susuz
- Arda Arslan
- Ali Mert Geben
- Bengisu Kübra Takkin
- Hakan Emre Aktaş
- Leyla Yayladere
- Mehmet Süzer
- Ömer Faruk Ünal
- Ömer Şükrü Uyduran
- Oğuz Pançuk


# Implementation Strategies
1. Main Branch Protection Strategy: Developers can not commit directly to main branch, backend branch and frontend branch.
2. Unit tests will be implemented by the developers who developed related features. They have to be included in the same pull request with the related feature.
3. In the frontend side of the project, vscode flutter plugin's default formatter will be used by all developers. And in the backend side of the project, vscode django plugin's default will be used by all developers.
4. Branch's will be created based on the features that will be implamented.
5. Pull requests will be connected to the related issues.