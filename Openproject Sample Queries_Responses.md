**OpenProject terminology:**

* **Work packages** \= tasks, issues, bugs, tickets

* **Projects** \= top-level containers for work packages

* **Status** \= e.g., “New”, “In Progress”, “Closed”, “Resolved”

* **Assignee** \= user assigned to a work package

* **Percentage done** \= progress on a work package or project

**Sample queries/responses:-**

**Q** \- Show work packages assigned to me  
**Response-** 

You have 5 active work packages assigned:

[OP-125](https://openproject.company.com/work_packages/125): Implement authentication module — In Progress (60% done)

OP-139: Review API specs — New (0% done)

OP-142: Fix UI alignment on dashboard — In Progress (40% done)

OP-147: Finalize deployment script — Closed (100% done)

OP-150: Prepare release notes — New (0% done)

**Q \-** Summarize ticket OP-125  
**R \-**  
Ticket OP-125 — “Implement authentication module”

Project: “Auriga Backend Refactor”

Assignee: Himanshu Punetha

Status: In Progress (60%)

Description: Implement OAuth 2.0-based login and session management. Integrate with front-end token flow.

Recent update: Code committed for token refresh logic. Pending testing.

Due date: Nov 10, 2025

**Q \-** Which projects are currently on track?  
**R** \- Based on schedule and completion rate, these projects are on track:

* **Auriga Backend Refactor** — 70% complete, due Dec 15, 2025 

* **Internal Tools Upgrade** — 50% complete, due Dec 5, 2025 

Projects showing minor risk:

* **GCP Migration** — 48% complete, slightly behind schedule 

**Q \-** Which OpenProject projects are delayed?  
**R** \-

The following projects are behind schedule:

* **Client Dashboard Redesign** — 40% complete, due Oct 30, 2025 (5 days overdue)

* **Data Pipeline Revamp** — 65% complete, due Oct 28, 2025 (7 days overdue)

**Q \-** What are the upcoming deadlines this week for the Auriga Backend Refactor project?

**R** \-

Upcoming work package deadlines (within next 7 days):

* **OP-152:** API documentation update — due Nov 5

* **OP-159:** Frontend performance testing — due Nov 7

* **OP-160:** Client onboarding checklist — due Nov 9

**Q \-** List all active projects in OpenProject

**R-**

You have 6 active projects:

1. Auriga Backend Refactor

2. GCP Migration

3. Client Dashboard Redesign

4. Data Pipeline Revamp

5. Internal Tools Upgrade

6. QA Automation Setup

**Q \-**  Summarize project ‘GCP Migration’ on OpenProject

**R**\-

**Project:** GCP Migration

* **Progress:** 48% complete

* **Work packages:** 12 total (5 completed, 4 in progress, 3 pending)

* **Lead:** Abc Xyz  
* **Start date:** Sep 1, 2025

* **Due date:** Dec 1, 2025

* **Status:** Slightly behind schedule due to resource constraints.

**Q \-** Show blocked or high-priority tasks

**R-**

Here are 3 critical or blocked tasks:

* **OP-165:** Database migration script — *Blocked (dependency on cloud credentials)*

* **OP-169:** Integrate email notifications — *High Priority, not started*

* **OP-172:** QA pipeline setup — *Blocked (missing test config)*

**Q \-** Show overdue work packages in the Auriga Backend Revamp project

**R-**

There are 4 overdue work packages:

* **OP-212**: Update data models — due Oct 30  
* **OP-219**: Add logging support — due Oct 28  
* **OP-221**: Add streaming support for responses — due Oct 31


**Q \-** Show time tracking summary for "Auriga Backend Refactor" project

**R-**

**Auriga Backend Refactor – Time Summary**

* **Estimated hours:** 120h

* **Logged hours:** 98h

* **Remaining:** 22h

* **Efficiency:** 81.7% complete

Breakdown by assignee:

* Himanshu: 45h

* Sujan: 32h

* Dinesh: 21h

