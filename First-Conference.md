# Meeting Notes: Sprint 1 Kick-off & Planning

**Date:** Jan 23, 2025
**Scope:** Sprint 1 (Jan 23 - Jan 28)
**Type:** Sprint Planning Meeting
**Attendance:** Full Attendance (5/5)
* **Liheng** (Product Owner)
* **Jingkun** (Scrum Master)
* **Kecen** (Backend / Test)
* **Chenhao** (Backend)
* **Zhicheng** (Frontend)

---

## 1. Project Scope & Requirements Analysis (需求分析)

Based on the team discussion, we have defined the core functionality for the Electric Scooter Sharing System.

### 1.1 Core Mode
* **Dockless Mode (随时随地停):** Scooters can be parked anywhere within the allowed zone.

### 1.2 User Roles & Features

#### 🛴 User (Client App)
* **Account:** Login / Register.
* **Map & Location:** View available scooters on the map (`Map Display`).
* **Rental Process:**
    * Rent a scooter (Pay Deposit).
    * Return the scooter.
    * Payment processing.
* **Support:** Report faults/issues (`Fault Reporting`).
* **Statistics:** View personal usage stats (Duration, Distance, Cost, Route).
* **Subscription:** Purchase monthly pass/packages (`Monthly Subscription`).

#### 🔧 Operational Manager (Maintenance App)
* **Access:** Login.
* **Maintenance:** View faulty vehicles.
* **Control:** Remote unlock.
* **Data:** View operational statistics.

#### 🖥️ Admin / Backstage (Web Dashboard)
* **Pricing:** Manage rental prices (`Manage Pricing`).
* **Analytics:** View global statistics.
* **Packages:** Manage subscription packages.
* **Zones:** Define operating areas/zones (`Define Zones`).
* **Staff:** Assign and manage Operational Managers.

---

## 2. Tech Stack & Tools (技术栈)
* **Frontend / Mobile:** UniApp (Cross-platform for User & Manager App).
* **Diagramming:** BoardMix (博思白板).
* **Project Management:** GitHub Wiki & Issues.

---

## 3. Task Allocation (Sprint 1: Jan 23 - Jan 28)

We have assigned the following tasks to be completed by the next review:

| Member | Role | Assigned Tasks |
| :--- | :--- | :--- |
| **Kecen** | Test / Backend | 1. Design **Use Case Diagram**.<br>2. Design **Activity Diagram**.<br>3. Design **Deployment Diagram**.<br>*(Tool: BoardMix)* |
| **Chenhao** | Backend | 1. Design **Class Diagram**.<br>2. Design **ER Diagram** (Database Schema).<br>3. Present backend implementation plan. |
| **Jingkun** | Scrum Master | 1. Setup GitHub **Wiki** structure.<br>2. Manage **Issues** & Backlog.<br>3. Assist with **UniApp** setup. |
| **Zhicheng** | Frontend | 1. **UniApp** Development (Focus: Map integration, Payment flow).<br>2. Design **Wireframes** (User Mobile Interface). |
| **Liheng** | Product Owner | 1. **UniApp** Development.<br>2. Design **Wireframes** (General UI/UX). |

---

## 4. Action Items (后续行动)
* **All:** Confirm the diagrams and UI flow before starting coding.
* **Dev Team:** Initialize the project repository and UniApp framework.