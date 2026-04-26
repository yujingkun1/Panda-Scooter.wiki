# Sprint 3 Conference 2 Record

Date: 28 April 2025  
Time: 19:00–20:15  
Location: Online / Team discussion group  
Attendees: All team members  

## Meeting Objective

To review the implementation progress of Sprint 3, check the integration status of user-side and dispatcher-side modules, identify technical problems, and adjust the remaining development plan before the final Sprint 3 review.

## Main Discussion Points

### 1. Reviewing current Sprint 3 implementation progress

Each member reported the work completed since the first Sprint 3 meeting.

The team reviewed progress in the following areas:

  * user fault reporting backend API
  * fault reporting frontend page with image upload
  * wallet balance display and recharge function
  * transaction history data display
  * subscription plan purchase flow
  * dispatcher map view and scooter markers
  * QR scan and dispatch operation workflow
  * dispatch history page and status filtering

The team agreed that Sprint 3 had made progress in expanding the system from basic user booking into more complete service and operation functions.

### 2. Checking user-side feature integration

The team first focused on user-side functions.

The main integration points discussed were:

  * whether the fault reporting page could submit scooter ID, description, and photo information correctly
  * whether fault report status could be displayed as processing or completed
  * whether wallet balance could be updated after recharge
  * whether subscription purchase correctly deducted wallet balance
  * whether transaction history showed recharge, ride costs, and package purchase records
  * whether frontend pages displayed returned backend data in a clear format

Some problems were found in field naming, image upload handling, and transaction type display. The team agreed that these issues should be fixed before the final review.

### 3. Checking dispatcher-side feature integration

The dispatcher-side functions were then reviewed.

The discussion covered:

  * whether scooters could be displayed correctly on the dispatcher map
  * whether no-parking zone violation markers were visible
  * whether scooter detail popups showed scooter ID, battery level, and status
  * whether QR scan could unlock one scooter for relocation
  * whether dispatch history correctly displayed ongoing and completed tasks
  * whether manual lock completion could update the scooter and dispatch task status

The team agreed that the dispatcher map and dispatch history were the most important dispatcher-side outputs for Sprint 3 demonstration.

### 4. Identifying current technical problems

During the progress review, the team identified several technical issues.

The main problems included:

  * some frontend pages still used mock data while backend APIs were being completed
  * image upload required clearer file path handling
  * transaction history needed a more consistent record type format
  * subscription purchase needed better validation for insufficient wallet balance
  * dispatcher map markers needed clearer visual distinction for violation scooters
  * dispatch task status update logic needed further testing
  * some pages required better error messages and loading states

The team agreed that these were integration-stage problems and should be handled through focused debugging and testing.

### 5. Adjusting the remaining Sprint 3 plan

Based on the progress and problems, the team adjusted the remaining plan for Sprint 3.

The updated focus was:

  * complete all priority 1 user-side and dispatcher-side functions
  * fix API field mismatches between frontend and backend
  * replace mock data with real backend responses where possible
  * improve validation and error handling
  * test the main user wallet/subscription/fault workflow
  * test the main dispatcher map/QR/dispatch history workflow
  * prepare evidence for the Sprint 3 review page

The team agreed not to add unnecessary new features before the planned backlog items were stable.

## Decisions Made

  * The current Sprint 3 implementation direction was kept unchanged.
  * Priority 1 backlog items remained the main focus before the final review.
  * Fault reporting, wallet recharge, subscription purchase, transaction history, dispatcher map, QR unlock, and dispatch history should be integrated first.
  * API response format and frontend field names should be standardised.
  * Testing should focus on complete user and dispatcher workflows rather than isolated pages only.

## Action Items

  * Fix field mismatches in user-side APIs and frontend pages.
  * Improve image upload handling for fault reports.
  * Complete wallet balance update and transaction history display.
  * Add validation for subscription purchase using wallet balance.
  * Improve dispatcher map marker display and scooter detail popup.
  * Test QR unlock and manual lock completion workflows.
  * Record remaining problems for the final Sprint 3 meeting and review page.

## Outcome

This meeting helped the team move from separate Sprint 3 feature development to more integrated system testing. The team identified the main technical problems and clarified the work that needed to be completed before the final Sprint 3 review.