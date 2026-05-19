# Sprint 4 Kanban Board

**Sprint:** Sprint 4  
**Sprint Theme:** Final polishing, deployment preparation, demonstration, documentation completion and project closure.  
**Main Focus:** Prepare Panda Scooter for final submission and presentation.

---

## Sprint Goal

The goal of Sprint 4 is to complete the final polishing of the Panda Scooter system and prepare all deliverables for assessment. This sprint focuses on fixing remaining bugs, improving the user experience, completing documentation, preparing the final demonstration, and ensuring that the system can be presented as a coherent full-stack shared scooter platform.

By the end of this sprint, the project should have a stable demo version, updated GitHub Wiki documentation, clear README instructions, final testing evidence, and a complete presentation/demo workflow covering rider, dispatcher and administrator scenarios.

---

## Kanban Summary

| Status | Number of Items | Description |
|---|---:|---|
| Backlog | 4 | Optional or future improvement tasks beyond the final submission scope. |
| To Do | 3 | Remaining final documentation and presentation preparation tasks. |
| In Progress | 4 | Final integration, bug fixing and demo preparation tasks. |
| Review / Verification | 6 | Final checks before submission and demonstration. |
| Done | 12 | Completed implementation, documentation and project management outcomes. |

---

## Backlog

| ID | Item | Owner | Priority | Notes |
|---|---|---|---|---|
| S4-B01 | Real physical scooter hardware integration | Jingkun | Low | Current project version can use simulated scooter/device data for demonstration. |
| S4-B02 | Production-level payment gateway integration | Liheng / Zhicheng | Medium | Payment can be simulated in the demo version if external payment service is not required. |
| S4-B03 | Advanced vehicle dispatch optimisation algorithm | Kecen / Chenhao | Low | Useful future extension, but not necessary for the core coursework demo. |
| S4-B04 | Mobile app packaging and app store release | Zhicheng | Low | Final demo can run through development environment or local preview. |

---

## To Do

| ID | Item | Owner | Priority | Acceptance Criteria |
|---|---|---|---|---|
| S4-T01 | Finalise GitHub Wiki pages | Jingkun | High | Wiki includes project overview, sprint planning/review, meeting notes, API documentation, design diagrams and final evidence. |
| S4-T02 | Prepare final presentation slides and demo script | Liheng / Jingkun | High | Presentation clearly explains project background, system design, implementation, demo workflow and team contribution. |
| S4-T03 | Collect final screenshots and demo evidence | All | Medium | Key pages from rider, dispatcher and admin sides are captured and added to documentation. |

---

## In Progress

| ID | Item | Owner | Priority | Current Progress / Acceptance Criteria |
|---|---|---|---|---|
| S4-P01 | Fix remaining frontend-backend integration bugs | Jingkun / All | High | Major API, routing, data format and authentication issues are resolved before final demo. |
| S4-P02 | Polish rider-side user experience | Zhicheng | High | Rider flow is smooth from login to map view, scooter rental, return and ride record display. |
| S4-P03 | Polish dispatcher and admin interfaces | Kecen / Liheng / Chenhao | High | Operational and management pages are visually consistent and usable for demonstration. |
| S4-P04 | Prepare final local deployment and demo environment | Jingkun / Chenhao | High | Backend, database and frontend apps can be started reliably before presentation. |

---

## Review / Verification

| ID | Item | Owner | Priority | Verification Method |
|---|---|---|---|---|
| S4-R01 | Verify final rider workflow | Zhicheng / Jingkun | High | Test register/login, map view, scooter selection, rent, return, payment/status and ride history. |
| S4-R02 | Verify final dispatcher workflow | Kecen | High | Test faulty scooter view, operational map, scooter status update and remote management action. |
| S4-R03 | Verify final administrator workflow | Liheng / Chenhao | High | Test dashboard, parking point management, zone management, scooter management and staff/dispatcher management. |
| S4-R04 | Verify backend API and database consistency | Chenhao / Jingkun | High | Confirm API responses match frontend requirements and database changes are persisted correctly. |
| S4-R05 | Verify documentation completeness | Jingkun | Medium | README, Wiki, API documentation, diagrams and sprint documents are complete and consistent. |
| S4-R06 | Verify final demo flow | All | High | Run the full presentation demo from beginning to end without blocking errors. |

---

## Done

| ID | Item | Owner | Priority | Completion Evidence |
|---|---|---|---|---|
| S4-D01 | Complete full-stack project structure | All | High | Backend, rider app, dispatcher app and admin dashboard are organised in the repository. |
| S4-D02 | Complete backend core services | Chenhao / Jingkun | High | Spring Boot backend supports authentication, scooter, ride, parking, zone and management-related APIs. |
| S4-D03 | Complete database persistence | Chenhao | High | MySQL stores core business data such as users, scooters, rides, parking points and zones. |
| S4-D04 | Complete rider-side main workflow | Zhicheng | High | Rider can use the main map-based scooter rental workflow. |
| S4-D05 | Complete dispatcher-side main workflow | Kecen | High | Dispatcher can access operational views and manage abnormal/fault-related scooter information. |
| S4-D06 | Complete administrator-side main workflow | Liheng / Chenhao | High | Administrator can manage system resources through the admin dashboard. |
| S4-D07 | Complete map-based visualisation | Zhicheng / Liheng | High | Scooter, parking point and zone information can be displayed through map-based interfaces. |
| S4-D08 | Complete project README update | Jingkun | Medium | README explains project overview, technology stack, structure, main features and quick start commands. |
| S4-D09 | Complete sprint Kanban documentation | Jingkun | Medium | Sprint 1, Sprint 2, Sprint 3 and Sprint 4 Kanban documents are prepared. |
| S4-D10 | Complete final testing checklist | All | High | Main functional paths are tested and known risks are recorded. |
| S4-D11 | Complete final demo preparation | Liheng / Jingkun | High | Demo script, screenshots and presentation flow are prepared. |
| S4-D12 | Complete project retrospective preparation | All | Medium | Team reflection, completed work, limitations and future improvements are summarised. |

---

## Final Submission Checklist

| Item | Status | Notes |
|---|---|---|
| README completed | Done | Includes overview, structure, tech stack and quick start. |
| Wiki completed | To Review | Check sprint pages, diagrams, API documentation and meeting notes. |
| Sprint Kanban boards completed | Done | Sprint 1-4 Kanban documents prepared. |
| API documentation completed | To Review | Ensure endpoint descriptions match implementation. |
| Demo script completed | In Progress | Needs final rehearsal before submission. |
| Screenshots collected | In Progress | Add rider, dispatcher and admin screenshots. |
| Final bug testing completed | In Progress | Run full workflow before presentation. |
| Presentation slides completed | To Do | Prepare concise slides for project explanation and demo. |

---

## Final Bug / Risk List

| Risk / Bug | Impact | Mitigation |
|---|---|---|
| Map API key or external map service fails | Map page may not load during demo. | Prepare screenshots/video backup and local demo data. |
| Backend service fails to start on demo machine | Full workflow cannot be demonstrated. | Prepare clear startup commands and test environment before presentation. |
| Database seed data missing | Demo may lack scooters, users, zones or parking points. | Prepare SQL seed data or manually create demo records. |
| API request/response mismatch | Frontend pages may show empty or incorrect data. | Freeze API format before final demo and test all major endpoints. |
| Authentication token expires unexpectedly | Users may be redirected or blocked during demo. | Prepare test accounts and verify login flow before presentation. |
| UI inconsistency across different devices | Demo quality may be affected. | Use a fixed demo device/browser and prepare screenshots as backup. |

---

## Sprint 4 Review Notes

Sprint 4 is mainly a final delivery sprint. Compared with previous sprints, the focus is no longer adding many new features, but making the existing system stable, understandable and presentable. The most important outcome is that Panda Scooter can be demonstrated as a complete product with three clear roles: rider, dispatcher and administrator.

The final review should emphasise the following points:

1. The system has a complete multi-role architecture.
2. The rider can complete the main scooter rental workflow.
3. The dispatcher can support operational management.
4. The administrator can manage core system resources.
5. The backend and database support the main business logic.
6. The documentation records the development process clearly.
7. Remaining limitations are identified honestly as future work.

---

## Project Closure Notes

The Panda Scooter project successfully demonstrates a full-stack shared scooter management system. It combines a Spring Boot backend, MySQL database, UniApp-based rider and dispatcher applications, and a Vue-based administrator dashboard. The project covers requirement analysis, system design, implementation, testing, documentation and final presentation.

Future work can focus on real hardware integration, production-level payment service, real-time scooter telemetry, advanced dispatch optimisation, more detailed analytics, and improved deployment automation.