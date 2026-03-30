# Sample Work — AMS School Counseling System
**Type:** Systems Design + Program Development
**Context:** AMS — American Montessori School, Mumbai
**Designer:** Mohamad Ali Chehade

---

## What This Sample Demonstrates

This document provides a public-facing overview of the AMS School Counseling System — a comprehensive, Notion-based counseling intelligence hub built from scratch to manage caseloads, track student progress, document sessions, and deliver evidence-based interventions across ES, MS, and HS.

This system represents my approach to school counseling practice: data-informed, ethically grounded, and student-centered.

---

## System Overview

The AMS School Counseling System is organized around three core databases and one program library:

**Core Databases:**
- Intervention Cases — Full case lifecycle from intake to closure. Student ID format only (STU-YYYY-NNN). No names stored anywhere.
- Session Log — Individual session documentation linked to each case. Includes interventions used, student response, progress notes, and safeguarding flags.
- Daily Planner — Counselor task management, scheduling, and follow-up tracking.

**Program Library:**
- 300 ES sessions (5 interventions × 5 grade bands × 12 sessions)
- 240 MS sessions (5 interventions × 5 grade bands × 12 sessions)
- 300 HS sessions (5 interventions × 5 grade bands × 12 sessions)
- 8 Mindfulink adult and educator programs

---

## Design Decisions

**Why Notion?**
Notion allows real-time case management, relational database linking (sessions to cases), and access from any device. It can be shared with supervisors without exposing student data beyond what is needed.

**Why Student IDs and not names?**
FERPA compliance and privacy protection. Every student is STU-YYYY-NNN. This protects students if a device is lost or a screen is seen by an unintended person.

**Why a 5-intervention library?**
Different students respond to different approaches. CBT works well for cognitive patterns. DBT skills work well for emotional intensity. MBSEL works well for regulation and awareness. ACT works well for values and acceptance. Psychoeducation works well as a foundation for any of the above. Having all five available means the right tool is always accessible.

---

## Safeguarding Integration

Safeguarding is built into the system architecture, not added as an afterthought:
- Safeguarding Concern checkbox in every Session Log entry
- Automatic status update to SAFEGUARDING ALERT when flagged
- Tier 3 trigger after 3 consecutive HIGH priority sessions
- Closure checklist requiring safeguarding documentation review before any case is closed

---

## What This Shows About My Practice

- I build systems before I need them, so the system does not get built in a crisis
- I think about privacy by design, not as compliance
- I believe good documentation protects students and counselors equally
- I understand that sustainable practice requires organized infrastructure

---

> Mohamad Ali Chehade | AMS School Counseling
> Available for international school counseling roles
> Contact: mindfulink.co
