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

**س:** اعرض حزم العمل المخصصة لي
**ج:** لديك 5 حزم عمل نشطة مخصصة:

[OP-201](https://openproject.company.com/work_packages/201): ترحيل البيانات إلى EBS — قيد التنفيذ (55% مكتمل)

OP-205: اختبار تكامل البيانات — جديد (0% مكتمل)

OP-209: إعداد بيئة Azure — قيد التنفيذ (30% مكتمل)

OP-212: مراجعة خطة الترحيل — مغلق (100% مكتمل)

OP-215: تحديث وثائق المشروع — جديد (0% مكتمل)

---
**Q (English translation):** Show work packages assigned to me
**A:** You have 5 active work packages assigned:

[OP-201](https://openproject.company.com/work_packages/201): Data migration to EBS — In Progress (55% done)

OP-205: Data integration testing — New (0% done)

OP-209: Azure environment setup — In Progress (30% done)

OP-212: Migration plan review — Closed (100% done)

OP-215: Project documentation update — New (0% done)


**Q \-** Summarize ticket OP-201  
**R \-**  
Ticket OP-201 — “Data migration to EBS”

Project: “Data Migration to EBS”

Assignee: Irfan Khalid

Status: In Progress (55%)

Description: Migrate legacy data to Oracle EBS, ensure data integrity and mapping. Coordinate with EBS team for validation.

Recent update: Initial migration scripts completed. Validation in progress.

Due date: Nov 10, 2025


**Q \-** Which projects are currently on track?  
**R** \- Based on schedule and completion rate, these projects are on track:

* **Data Migration to EBS** — 70% complete, due Dec 15, 2025 

* **Internal Tools Upgrade** — 50% complete, due Dec 5, 2025 

Projects showing minor risk:

* **Azure Migration** — 48% complete, slightly behind schedule 

**Q \-** Which OpenProject projects are delayed?  
**R** \-

The following projects are behind schedule:

* **Client Dashboard Redesign** — 40% complete, due Oct 30, 2025 (5 days overdue)

* **Data Pipeline Revamp** — 65% complete, due Oct 28, 2025 (7 days overdue)

**Q \-** What are the upcoming deadlines this week for the Data Migration to EBS project?

**R** \-

Upcoming work package deadlines (within next 7 days):

* **OP-222:** Data mapping validation — due Nov 5
* **OP-229:** EBS integration testing — due Nov 7
* **OP-230:** User acceptance checklist — due Nov 9

**Q \-** List all active projects in OpenProject

**R-**

You have 6 active projects:

1. Data Migration to EBS
2. Azure Migration
3. Client Dashboard Redesign
4. Data Pipeline Revamp
5. Internal Tools Upgrade
6. Cloud Migration

**Q \-**  Summarize project ‘Azure Migration’ on OpenProject

**R**\-

**Project:** Azure Migration

* **Progress:** 48% complete

* **Work packages:** 12 total (5 completed, 4 in progress, 3 pending)

* **Lead:** Ahmad Saeed  
* **Start date:** Sep 1, 2025

* **Due date:** Dec 1, 2025

* **Status:** Slightly behind schedule due to resource constraints.

**Q \-** Show blocked or high-priority tasks

**R-**

Here are 3 critical or blocked tasks:

* **OP-265:** Database migration script (Azure) — *Blocked (dependency on cloud credentials)*

* **OP-269:** Integrate email notifications — *High Priority, not started*

* **OP-272:** QA pipeline setup — *Blocked (missing test config)*

**Q \-** Show overdue work packages in the Cloud Migration project

**R-**

There are 4 overdue work packages:

* **OP-312**: Update migration scripts — due Oct 30  
* **OP-319**: Add logging support — due Oct 28  
* **OP-321**: Add streaming support for responses — due Oct 31



**Q \-** Show time tracking summary for "Data Migration to EBS" project

**R-**

**Data Migration to EBS – Time Summary**

* **Estimated hours:** 120h

* **Logged hours:** 98h

* **Remaining:** 22h

* **Efficiency:** 81.7% complete

Breakdown by assignee:

* Irfan: 45h
* Ahmad: 32h
* Samira: 21h

---
**س:** ما هو ملخص الوقت لمشروع "ترحيل البيانات إلى EBS"؟
**ج:**

ملخص الوقت لمشروع "ترحيل البيانات إلى EBS":

* الساعات المقدرة: 120 ساعة
* الساعات المسجلة: 98 ساعة
* المتبقي: 22 ساعة
* الكفاءة: 81.7% مكتمل

تفصيل حسب المكلفين:
* عرفان: 45 ساعة
* أحمد: 32 ساعة
* سميرة: 21 ساعة

