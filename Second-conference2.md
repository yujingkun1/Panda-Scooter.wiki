# Sprint 2 Conference 2 Record

Date: 14 March 2025  
Time: 19:00–20:15  
Location: Online / Team discussion group  
Attendees: All team members  

## Meeting Objective

To review the implementation progress of Sprint 2, identify integration issues between frontend, backend, and database, and adjust the development plan for the next stage.

## Main Discussion Points

### 1. Reviewing current implementation progress

Each member reported the development work completed since the first Sprint 2 meeting.

The team reviewed progress in:

* frontend page implementation
* backend API development
* database connection work
* user-related function completion
* early integration attempts

The team agreed that Sprint 2 had made practical progress compared with Sprint 1, especially in turning design outputs into working modules.

### 2. Checking frontend-backend integration

The team then focused on whether the implemented pages and APIs could work together correctly.

The discussion covered:

* whether the frontend requests matched backend API definitions
* whether returned data formats were consistent
* whether parameter names and field structures needed adjustment
* whether error handling was sufficient for invalid requests or missing data

Some mismatches were found between the frontend assumptions and backend implementation details, so these parts needed to be unified.

### 3. Reviewing database-related issues

The team also discussed how the database was supporting the implemented functions.

The main concerns were:

* whether user and scooter data tables were sufficient for current functions
* whether booking records could be stored and updated correctly
* whether test data needed to be added to support debugging
* whether some fields should be simplified or expanded

The team agreed that database design was generally usable, but some details still needed refinement during implementation.

### 4. Identifying major technical problems

During the review, the team identified several practical issues that affected progress:

* incomplete API connections on some pages
* logic mismatches in booking-related flow
* unstable handling of some database operations
* missing validation in a few user actions
* interface-level bugs affecting page interaction

These issues were treated as normal integration-stage problems and would be fixed before the final Sprint 2 review.

### 5. Adjusting the short-term plan

After discussing the current problems, the team refined the remaining Sprint 2 priorities.

The updated focus became:

* finish core function integration
* improve workflow stability
* test major user scenarios
* fix the most visible bugs before sprint review

## Decisions Made

* The current implementation direction was kept unchanged.
* Frontend-backend field definitions should be standardised.
* The booking workflow should be treated as a key integration priority.
* Basic functional stability was more important than adding too many new features.

## Action Items

* Fix API mismatches between frontend and backend.
* Refine database operations for booking-related data.
* Add or improve validation and exception handling.
* Test the main user process from login to booking.
* Record unresolved issues for the final Sprint 2 meeting.

## Outcome

This meeting helped the team move from separate development work to more coordinated integration work. It also made the key technical problems of Sprint 2 clearer and more manageable.