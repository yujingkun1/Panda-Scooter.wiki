# Meeting Notes: Sprint 1 Progress Review & Initial Design

**Date:** Feb 26, 2025  
**Scope:** Sprint 1  
**Type:** Review Meeting  
**Attendance:** Full Attendance (5/5)

- **Liheng** (Product Owner)
- **Jingkun** (Scrum Master)
- **Kecen** (Backend / QA)
- **Chenhao** (Backend Lead)
- **Zhicheng** (Frontend Lead)

---

## 1. Meeting Objective

This meeting was held to review the progress of Sprint 1 and consolidate the initial design artifacts for the Electric Scooter Sharing System.  
The team focused on requirement clarification, API documentation drafting, UML-based system analysis, and wireframe preparation.

---

## 2. Sprint 1 Progress Summary

At this stage, the team has completed the major analysis and design tasks planned in the Sprint 1 kick-off meeting.

### 2.1 Requirements Analysis
- The team further refined the requirements for the three main roles:
  - **End Users (Customers)**
  - **Operational Managers**
  - **Administrators**
- Core business flows were clarified, including:
  - user registration and login
  - scooter discovery on map
  - scooter rental and return
  - payment process
  - fault reporting
  - monthly subscription/package purchase
  - operation-side maintenance and remote unlock
  - admin-side pricing and zone management

### 2.2 API Documentation
- Initial API documentation has been drafted for the main system modules.
- The current API design mainly covers:
  - user-side functions
  - dispatcher / operator-side functions
- The team agreed that the API structure is suitable for supporting future frontend-backend integration.

### 2.3 UML and System Analysis Artifacts
- The first version of the main design diagrams has been prepared, including:
  - Use Case Diagram
  - Activity Diagram
  - Deployment Diagram
  - Class Diagram
  - ER Diagram
- These diagrams helped the team better understand role interactions, backend structure, and database relationships.

### 2.4 Wireframes
- Initial wireframes for the user-side mobile interface were completed.
- The wireframes currently illustrate the basic UI flow and page structure for key features such as:
  - login/register
  - scooter map display
  - rental process
  - payment-related pages
  - fault reporting / personal usage views

---

## 3. Discussion Highlights

### 3.1 Consistency Between Requirements and Design
The team reviewed whether the design artifacts align with the original project scope.  
It was agreed that the current wireframes, UML diagrams, and API drafts are generally consistent with the requirements defined in the first conference.

### 3.2 Priority of Sprint 1 Deliverables
The team confirmed that Sprint 1 should mainly focus on **analysis and design**, rather than large-scale implementation.  
The deliverables of this sprint are therefore centered on documentation and initial system modeling.

### 3.3 Preparation for Next Sprint
The team discussed using the current outputs as the foundation for Sprint 2 implementation.  
In the next sprint, the project should gradually move from documentation to actual module development and frontend-backend integration.

---

## 4. Individual Contributions Reviewed

| Member | Role | Progress / Contribution |
| :--- | :--- | :--- |
| **Jingkun** | Scrum Master | Organized wiki content, maintained documentation structure, coordinated Sprint 1 progress, and reviewed backlog items. |
| **Liheng** | Product Owner | Helped refine user requirements and participated in wireframe design and UI flow discussion. |
| **Zhicheng** | Frontend Lead | Contributed to user-side wireframes and prepared for UniApp-based frontend implementation. |
| **Chenhao** | Backend Lead | Designed the class diagram and ER diagram, and helped define backend module structure. |
| **Kecen** | Backend / QA | Worked on use case, activity, and deployment diagrams, and contributed to system-level analysis. |

---

## 5. Decisions Made

- Sprint 1 is considered mainly a **planning and initial design sprint**.
- The current API drafts, UML diagrams, and wireframes will be retained as baseline design documents.
- The team will begin Sprint 2 with implementation-oriented tasks based on the current analysis results.
- Any unclear details in requirements or APIs should be refined continuously during development.

---

## 6. Action Items

- **All members:** Review the current Sprint 1 deliverables and ensure they are uploaded to the wiki in an organized format.
- **Frontend team:** Prepare to implement the core user flows in UniApp.
- **Backend team:** Refine API definitions and confirm data model details before coding.
- **Scrum Master:** Update sprint records and ensure the documentation remains synchronized with development progress.