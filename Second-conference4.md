# Sprint 4 Conference 2 Record

## Meeting Information

| Item | Details |
|------|---------|
| Meeting Title | Sprint 4 Conference 2 |
| Sprint | Sprint 4 |
| Date | 3 May 2026 |
| Time | 20:00–21:00 |
| Location | Online Meeting |
| Chair | Jingkun Yu |
| Recorder | Jingkun Yu |

## Attendance

| Name | Role | Attendance |
|------|------|------------|
| Liheng Jin | Product Owner | Present |
| Jingkun Yu | Scrum Master / Documentation | Present |
| Chenhao Liu | Backend Developer | Present |
| Kecen Li | Backend / Testing | Present |
| Zhicheng Zhang | Frontend Developer | Present |

---

## Meeting Objectives

The main purpose of this meeting was to review the progress of Sprint 4 tasks, identify remaining bugs, and confirm the work needed before the final review.

## Progress Update

### 1. Frontend Progress

Zhicheng Zhang reported that the main frontend pages had been connected with backend APIs. The user-side pages, including wallet, subscription, fault reporting, and transaction history, were checked for layout consistency.

Remaining frontend work included:

- Fixing minor UI spacing and button style issues
- Improving page navigation between user functions
- Checking mobile display compatibility
- Ensuring status badges and error messages are clear
- Preparing screenshots for the final Wiki review evidence

### 2. Backend Progress

Chenhao Liu reported that most backend APIs were available for integration testing. The team discussed the need to improve error handling and ensure that invalid requests return clear responses.

Remaining backend work included:

- Validating required fields in request bodies
- Checking user authentication-related data
- Ensuring wallet and transaction records update correctly
- Testing dispatcher-side scooter status updates
- Fixing API bugs found during frontend integration

### 3. Testing Progress

Kecen Li prepared an initial testing checklist and started testing the main user and dispatcher workflows. Some bugs and unclear behaviours were identified during testing.

Main testing focus:

- Fault report submission
- Subscription purchase
- Wallet recharge and balance update
- Transaction history accuracy
- Dispatcher scooter unlock and lock operation
- Dispatch history display

### 4. Documentation Progress

Jingkun Yu reported that Sprint 4 meeting records and issue tracking pages were being prepared. The team agreed that the final Wiki should clearly show:

- Sprint 4 planning and meeting records
- GitHub issues and task allocation
- Testing evidence
- Final review summary
- Known limitations and future improvements

### 5. Demo Preparation Progress

Liheng Jin prepared the first version of the final demonstration flow. The team agreed that the demo should present the system as a complete product rather than showing separate pages only.

The proposed demonstration flow includes:

1. Product introduction
2. User login and map page
3. User wallet and subscription functions
4. Fault reporting function
5. Dispatcher-side scooter management
6. Dispatch history and system summary

## Problems Identified

| Problem | Impact | Responsible Member | Status |
|---------|--------|--------------------|--------|
| Some frontend pages still need UI polish | Medium | Zhicheng Zhang | In Progress |
| Some APIs need clearer error messages | Medium | Chenhao Liu | In Progress |
| Testing screenshots are not complete | Medium | Kecen Li | In Progress |
| Final review materials need to be organised | Medium | Jingkun Yu | In Progress |
| Demo flow needs to be rehearsed | Low | Liheng Jin | To Do |

## Decisions Made

- All core features should be frozen after 5 May 2026.
- New requirements should not be added unless they are necessary for final demonstration.
- Testing evidence should be collected while fixing bugs.
- The final demo should use stable data and avoid risky untested operations.
- Each member should update their GitHub issue status before the next meeting.

## Action Items

| Task | Owner | Deadline | Status |
|------|-------|----------|--------|
| Fix frontend layout and navigation issues | Zhicheng Zhang | 5 May 2026 | In Progress |
| Improve backend validation and error handling | Chenhao Liu | 5 May 2026 | In Progress |
| Complete main workflow testing | Kecen Li | 6 May 2026 | In Progress |
| Update Sprint 4 Wiki documentation | Jingkun Yu | 6 May 2026 | In Progress |
| Prepare final demonstration script | Liheng Jin | 6 May 2026 | In Progress |

## Next Meeting Plan

The next meeting will be the final Sprint 4 review preparation meeting. The team will check whether all Sprint 4 issues are completed, review test evidence, and confirm the final demo plan.