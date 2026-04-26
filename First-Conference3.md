# Sprint 3 Conference 1 Record

Date: 21 April 2025  
Time: 19:00–20:00  
Location: Online / Team discussion group  
Attendees: All team members  

## Meeting Objective

To start Sprint 3 by confirming the Sprint 3 backlog, identifying the highest-priority user-side and dispatcher-side functions, assigning implementation responsibilities, and agreeing on the development plan for the next stage.

## Main Discussion Points

### 1. Confirming the overall focus of Sprint 3

The team agreed that Sprint 3 should continue from the initial implementation work completed in Sprint 2 and focus on improving the completeness of the system.

The main direction of Sprint 3 was confirmed as:

  * extending user-side functions beyond basic booking
  * improving wallet, transaction, and subscription-related functions
  * adding scooter fault reporting and fault history
  * improving dispatcher-side map and relocation workflows
  * strengthening frontend-backend integration and testing

The team agreed that Sprint 3 should focus on delivering more complete functional modules rather than only demonstrating a basic workflow.

### 2. Reviewing user-side Sprint 3 backlog

The team reviewed the user-end backlog items and discussed their priorities and dependencies.

The high-priority user-side functions included:

  * user fault reporting with scooter ID, description, and photo upload
  * subscription plan purchase using wallet balance
  * wallet balance display and recharge
  * transaction history for recharge, ride costs, and package purchases

The team also discussed the supporting frontend work, including:

  * fault reporting UI
  * fault history page with status badges
  * subscription store page
  * wallet page with recharge and transaction list

The team agreed that backend data flow should be confirmed first so that the frontend pages could call the correct APIs.

### 3. Reviewing dispatcher-side Sprint 3 backlog

The dispatcher-side backlog was then reviewed.

The key dispatcher functions for Sprint 3 included:

  * map view showing scooters with no-parking zone violation markers
  * scooter detail popup showing scooter ID, battery level, and status
  * QR code scan to unlock a scooter for relocation
  * dispatch history page for ongoing and completed tasks
  * manual lock completion for scooters that were not properly locked

The team agreed that the dispatcher functions were important for demonstrating the operation and maintenance side of the system.

### 4. Technical coordination between frontend, backend, and database

The team discussed the data and interface requirements for Sprint 3 features.

The main technical coordination points included:

  * fault report records should store scooter ID, user ID, description, photo path, and status
  * wallet and transaction functions should share a consistent transaction record format
  * subscription purchase should check wallet balance before confirming payment
  * dispatcher map data should include scooter location, battery level, status, and violation information
  * dispatch history should clearly distinguish ongoing and completed tasks
  * frontend status labels should match backend status values

The team agreed that consistent field naming and status definitions would be important for avoiding integration problems.

### 5. Task allocation and working plan

The team divided the work according to frontend, backend, database, and testing responsibilities.

The working plan was:

  * frontend members would prepare user wallet, subscription, fault reporting, and dispatcher dashboard pages
  * backend members would implement fault, wallet, subscription, transaction, and dispatch-related APIs
  * database-related work would support the new records required by Sprint 3
  * testing members would prepare test scenarios for user-side and dispatcher-side workflows
  * documentation work would continue through GitHub Wiki updates

The team agreed to first complete the priority 1 backlog items before moving to lower-priority interface improvements.

## Decisions Made

  * Sprint 3 would focus on user-side service completion and dispatcher-side operation support.
  * Priority 1 backlog items would be implemented first.
  * Fault reporting, wallet, subscription, transaction history, dispatcher map, QR unlock, and dispatch history were treated as the core Sprint 3 modules.
  * Frontend and backend field definitions should be aligned before integration.
  * Wiki records should be updated throughout the sprint to reflect development progress.

## Action Items

  * Confirm database fields for fault reports, wallet transactions, subscriptions, and dispatch history.
  * Start implementing the backend APIs for fault reporting, wallet recharge, subscription purchase, transaction history, and dispatcher operations.
  * Build the first version of user-side wallet, subscription, and fault reporting pages.
  * Build the first version of dispatcher map and dispatch history pages.
  * Prepare basic test cases for the new Sprint 3 workflows.
  * Continue updating GitHub Wiki pages for Sprint 3.

## Outcome

This meeting officially started Sprint 3. The team confirmed the Sprint 3 backlog, clarified the main development direction, and assigned responsibilities for both user-side and dispatcher-side functions.