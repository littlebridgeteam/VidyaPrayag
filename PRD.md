<div align="center">

# Enroll+

**The OS for your campus.**

### Product Requirements Document - v1.0

![Version](https://img.shields.io/badge/version-1.0.0-26234D?style=flat-square)
![Status](https://img.shields.io/badge/status-approved%20for%20build-6C5CE0?style=flat-square)
![Owner](https://img.shields.io/badge/owner-Abuzar-E6E6FA?style=flat-square&labelColor=26234D)
![Reviewer](https://img.shields.io/badge/reviewer-Abuzar-E6E6FA?style=flat-square&labelColor=26234D)
![Date](https://img.shields.io/badge/date-01%20May%202026-1E8E5A?style=flat-square)

*The relationship engine connecting school office, teachers and every parent around one child.*

</div>

---

| Document control | |
|---|---|
| **Product** | Enroll+ (Vidya Prayag), a K-12 school management and family engagement platform |
| **Repository** | `littlebridgeteam/VidyaPrayag` |
| **Product owner** | Abuzar (MD ABUZAR SALIM) |
| **Author** | Abuzar (MD ABUZAR SALIM) |
| **Reviewer and approver** | Abuzar (MD ABUZAR SALIM) |
| **Document type** | Inception PRD, pre-development baseline |
| **Status** | Approved for build |
| **Version / date** | 1.0 / 1 May 2026 |
| **Kickoff** | 4 May 2026 |
| **Planning horizon** | May 2026 to November 2026 |
| **Product package** | `com.littlebridge.enrollplus` |
| **Target platforms** | Android, iOS, Desktop (JVM), Web (Wasm and JS), Ktor server, Next.js admin web and marketing site |
| **Change control** | Requirements are frozen at v1.0 for the first release train. Any change to scope, priority or acceptance criteria is recorded in the decision log in §16. |

| Document | Role |
|---|---|
| This PRD | Owns the problem, product scope, priorities, acceptance criteria and release gates |
| `docs/ECOSYSTEM_MAP.md` | Planned feature verticals, routes, events, deep links and integration surfaces |
| `PRODUCT_DESIGN_SPEC_V2.md` | Design foundation, brand, motion, components and screen specifications |
| `docs/AGENTIC_OS_FEATURE_PLAN.md` | Agent Orchestrator, feature catalogue F1 to F25 and control-plane design |
| `docs/NOTIFICATION_SYSTEM_SPEC.md` | Notification categories, preferences, delivery rules and deep-link contract |
| `GAMIFICATION_SYSTEM_SPEC.md`, `OFFLINE_MODE_PLAN.md`, `EXAM_ECOSYSTEM_PLAN.md`, `EXPORT_SYSTEM_PLAN.md` | Supporting specifications for planned modules |

**Priority legend:** `P0` is required for v1.0 and blocks general availability. `P1` is planned for v1.0 where capacity allows, otherwise the first minor release. `P2` is explicitly deferred beyond the first release.

**Reading note:** This document was written and approved on 1 May 2026, before kickoff and before any production code existed. Every capability described here is planned scope, phrased as a requirement rather than an as-built report. Module names, tables, agents and screens describe the target system; they are not evidence of prior implementation.

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem and Opportunity](#2-problem-and-opportunity)
3. [Vision and Principles](#3-vision-and-principles)
4. [Goals and Success Metrics](#4-goals-and-success-metrics)
5. [Users and Jobs to Be Done](#5-users-and-jobs-to-be-done)
6. [Scope, Assumptions and Release Boundaries](#6-scope-assumptions-and-release-boundaries)
7. [Product Architecture](#7-product-architecture)
8. [Core User Journeys](#8-core-user-journeys)
9. [Functional Requirements](#9-functional-requirements)
10. [Non-Functional Requirements](#10-non-functional-requirements)
11. [Conceptual Data Model](#11-conceptual-data-model)
12. [Experience and Design Standards](#12-experience-and-design-standards)
13. [Packaging and Go-to-Market](#13-packaging-and-go-to-market)
14. [Release Plan and Milestones](#14-release-plan-and-milestones)
15. [Risks and Mitigations](#15-risks-and-mitigations)
16. [Open Questions and Decision Log](#16-open-questions-and-decision-log)
17. [Appendices](#17-appendices)

---

## 1. Executive Summary

Enroll+ is the operating system for a K-12 school. It connects the three people who share responsibility for a child, the parent, the teacher and the school administrator, in one real-time system. It is not an ERP with a parent app bolted on. It is a relationship engine: every attendance mark, fee due, homework assignment, result and risk signal becomes a clear, timely action for the person who can act on it.

The first release builds one coherent product across three surfaces: a Kotlin Multiplatform client for parent, teacher and school administrator; a Ktor modular-monolith server that owns school truth; and a Next.js marketing and admin web portal. The client is planned for Android, iOS, desktop and web from one codebase, with an offline read cache and write outbox so the classroom does not stop when the network does. The server starts with 41 feature modules, 22 core modules, a PostgreSQL data model of roughly 150 tables and a single notification spine called `Notify`.

The product covers the whole school day and the whole student lifecycle. The core loops are morning attendance, teaching and assessment, fee collection, family communication and admissions. Around those loops sit timetable change management, lesson plans, homework, exams, report cards, PEWS early warning, AI Tutor, Parent Pulse, transport, library, health records, ID cards, scholarships, alumni, gamification and school discovery. Above them sits a governed intelligence layer: an AI Gateway, evidence-linked AI report comments, explainable risk scoring and an event-driven Agentic OS that observes domain events, evaluates conditions, dispatches actions and records every decision.

> [!IMPORTANT]
> **The release thesis is connected loops, not module count.** Breadth is a design requirement for v1.0 only where a loop requires it. Every P0 capability must make one of four things true: a teacher saves time, a parent is informed in time to act, an administrator can see and resolve exceptions, or a school's data is safer and easier to operate. Anything that does not serve a loop is deferred.

**What v1.0 must prove**

- **Trusted:** tenant isolation, consent, audit trails and child-data safeguards are structural properties, not add-ons.
- **Fast:** attendance takes seconds, parent acknowledgement is one tap, and notifications land on the exact record they describe.
- **Complete across roles:** parent, teacher and administrator each get a deliberate daily home, not a dump of menus.
- **Operable at scale:** a school can import its roster and timetable in a day, and an organisation can roll up many branches without breaking isolation.
- **Honest about AI:** models draft and explain; humans approve; every agent action is attributable to an actor and a policy version.

**Release shape at a glance**

| Layer | Planned v1.0 scope |
|---|---|
| **Client** | Compose Multiplatform apps for Android, iOS, desktop JVM and web Wasm/JS; 24 shared feature modules; 153 screens; offline cache and outbox |
| **Role portals** | School Administrator, Teacher and Parent portals with five tabs each; additional alumni, organisation admin and platform super admin surfaces |
| **Admin web** | Next.js public site and `/admin` console for people, academics, fees, communications, PEWS, tutor, report cards, branding, operations and dev tools |
| **Server** | Ktor/Netty modular monolith; REST API; JWT with rotating refresh; Flyway migrations; background job runners; graceful shutdown |
| **Core domains** | Admissions, students, classes, timetable, attendance, leave, exams, gradebook, report cards, fees, announcements, messaging, events, PTM, transport, library, health, ID cards, scholarships, alumni, gamification and discovery |
| **Intelligence** | AI Gateway, PEWS 2.0, AI Report Card 2.0, AI Tutor 2.0, Parent Pulse, school analytics |
| **Agentic OS** | Event bus, condition engine, autonomy policy, action dispatcher, audit log and Phase 1 agents for attendance reconciliation, admissions conversion, fee recovery and UPI collection |
| **Platform** | Branding kits, multi-branch organisation model, Hindi and English localisation, exports, DevTools, health endpoints, DPDP-aligned privacy controls |

---

## 2. Problem and Opportunity

A school day is a stream of small events that need coordination. Today most schools run that coordination on a patchwork of paper registers, spreadsheets, WhatsApp groups, notice boards, phone calls and legacy ERP software that parents and teachers avoid using. The problem is not that schools lack data. It is that the data arrives late, in the wrong place, in the wrong language, and without a clear owner for the next action.

| Stakeholder | What they live with | Cost of the status quo |
|---|---|---|
| **Principal / Administrator** | No live view of attendance, fees, syllabus coverage, risk or staff follow-up | Reactive management, leaky admissions funnel, revenue left on the table, repeated manual reporting |
| **Teacher** | Registers, paper marksheets, parent calls, repeated data entry and fragmented homework tracking | Lost teaching time, after-hours administration, inconsistent parent communication |
| **Parent** | Stale updates, unanswered questions, last-minute circulars, cash or queue-based fee payment | Anxiety, mistrust, missed deadlines and low participation |
| **Student** | Feedback arrives weeks late and rarely connects attendance, effort and outcomes | Little chance to correct course while it still matters |
| **School group** | Each branch runs its own spreadsheet and brand variant | No comparable rollup, slow onboarding, weak governance |
| **Platform operator** | Every support issue needs database access | Slow incident response and impossible tenant-level assurance |

**Why now**

1. **Smartphone-first parents.** Most urban and semi-urban parents already live in messaging apps. A school communication product that does not meet them on a phone is a notice board.
2. **UPI and digital payments are normal.** Fee collection can be a one-tap action with an instant receipt, not a monthly queue.
3. **Teachers are reachable and tired of admin.** A well-designed offline app with sub-minute attendance can win adoption where a desktop ERP cannot.
4. **School groups need comparability.** Trusts and chains are consolidating; they need branch-level isolation with organisation-level visibility.
5. **AI costs have crossed a useful threshold.** Draft report comments, explainable risk signals and reply classification are now affordable at school scale, provided they are governed.
6. **Privacy expectations are tightening.** India's Digital Personal Data Protection Act, 2023 raises the bar for child data, consent and breach readiness. A new platform can design for it from the first line of code.

**The wedge and expansion**

The entry wedge is the daily loop: attendance, parent notification and the teacher's home. It is high-frequency, visible and measurable in a single term. Once the loop is trusted, expansion follows naturally into fees, exams and report cards, admissions, transport, and finally governed automation. The buying centre moves from principal to trust, and the product becomes harder to replace with every term of history it holds.

**Market focus**

The initial market is private and affordable private K-12 schools in India, including single schools and multi-branch groups across state, CBSE and ICSE boards. Pricing is quoted per school rather than published as a flat list, because onboarding, messaging volume and branch count vary. The architecture is portable to other regions that use similar grade structures, but v1.0 optimises for Indian school calendars, INR, UPI, Hindi and English, and DPDP.

---

## 3. Vision and Principles

> **Vision:** Every school day is visible, every parent is informed in time to act, and every teacher gets their time back.

Enroll+ should feel less like enterprise software and more like a calm, dependable operating rhythm. The parent opens one screen and knows how today went. The teacher marks a class in thirty seconds and gets home earlier. The principal opens a command desk and sees what needs attention, who owns it and how long it has waited.

### Product principles

1. **The child is the primary key.** Every screen, notification and agent action is ultimately about one child's safety, learning or wellbeing. Features that only serve institutional convenience come second.
2. **Reassurance is a product feature.** Parent-facing copy is warm, specific and jargon-free. "Riya reached school at 8:04" is better than "Attendance record updated successfully".
3. **Teacher time is the adoption budget.** Every teacher flow is measured in seconds and taps. If a feature makes the daily loop slower, it does not ship.
4. **Control without noise.** Administrators get command desks, exception queues and drill-downs, not a wall of charts.
5. **One write path per concern.** All notifications go through `Notify`. All tenant scope comes from the token. All AI calls go through the AI Gateway. All automated actions go through the orchestrator. No feature re-implements the spine.
6. **Offline is a normal state, not an error.** The classroom cannot depend on signal. Reads cache locally, writes queue in an outbox and sync idempotently.
7. **Humans own consequential decisions.** AI drafts and explains. It does not publish a report card, flag a child to a parent or change a fee ledger without an authorised human and a recorded policy.
8. **Evidence over eloquence.** Risk scores, report card comments and agent replies must point to the records that produced them.
9. **Privacy and least privilege by default.** Staff see what their role requires. Every sensitive access and every data export is audited. Student data is never used for advertising or model training.
10. **Build for the real school.** Works on a low-end Android phone, on flaky 4G, in a noisy staff room, during a power cut and on a timetable that changes every week.

### Non-goals for v1.0

- **Not a full LMS or content marketplace.** Enroll+ supports homework, lesson plans and curriculum-grounded tutoring, not video courses or paid content sales.
- **Not a bank or a stored-value wallet.** Payments run through a tokenised gateway; Enroll+ keeps ledgers and receipts, not card data or customer funds.
- **Not a public social network.** Messaging and communities are scoped to verified school relationships and moderated.
- **Not a substitute for statutory filings.** The platform stores evidence and exports compliance reports, but it does not act as a legal filing agent.
- **Not a surveillance product.** No continuous location tracking of students beyond explicit transport boarding and route operations, no biometric monitoring and no automated discipline decisions.
- **Not cross-school benchmarking at launch.** Schools do not see each other's data, and no shared risk or performance model is trained on student records.
- **No autonomous AI publishing to parents.** Every externally visible AI-authored message or report card comment requires human review or an explicit school policy bound.

---

## 4. Goals and Success Metrics

**North Star metric:** **Weekly Active Families (WAF)**. A family is active in a week when a parent or guardian completes at least one meaningful action: views their child's day, acknowledges an update, pays a fee, replies to a message, books a PTM or reads a published result.

| ID | Goal | Metric | Pre-build baseline | v1.0 target |
|---|---|---|---|---|
| G1 | Fast school activation | Time from signed pilot to first attendance marked | No product | **90% of pilots live within 1 school day** |
| G2 | Attendance loop adoption | Classes marked by school start time; unverified absence acknowledged without a staff call | Manual register | **≥ 90% of classes marked by 9:15; ≥ 60% of exceptions acknowledged by parent action** |
| G3 | Teacher adoption | Weekly active teachers among provisioned staff; median attendance marking time | Zero | **≥ 80% weekly active; ≤ 30 seconds for 40 students** |
| G4 | Fee collection improvement | Term-end outstanding reduction at pilot schools; online share | Baseline captured in pilot onboarding | **≥ 15% outstanding reduction; ≥ 70% of online payments succeeding first attempt** |
| G5 | Parent engagement | WAF as a share of invited families; notification action rate | Zero | **≥ 60% WAF; ≥ 35% notification action rate** |
| G6 | Learning visibility | Report cards published before term deadline; parent read-through | Paper or spreadsheet | **≥ 95% on-time publication; ≥ 70% read within 7 days** |
| G7 | Risk intervention | PEWS top-decile precision; flagged students with a logged intervention | None | **≥ 70% precision; ≥ 60% of flagged students have an owner, due date and outcome record** |
| G8 | Agent effectiveness | Wave 1 agent acceptance rate; manual tasks removed | Manual operations | **≥ 70% accepted or auto-completed within guardrails; measurable reduction in manual follow-up** |
| G9 | Trust and reliability | Cross-tenant leaks; notification destination success; crash-free sessions | Not applicable | **Zero P0 security defects; 100% of notification types land on a working destination; ≥ 99.5% crash-free sessions** |
| G10 | Commercial proof | Active pilot schools at general availability | Zero | **20 active schools, including at least 2 multi-branch groups** |

**Guardrail metrics**

- Notification opt-out rate stays below 5% per category.
- No parent receives more than 50 notifications per day, and no category exceeds its configured hourly limit.
- Unsupported quantitative claims in AI-assisted parent-facing content: zero at publication.
- P95 API latency stays within the NFR budget at 2x pilot peak load.
- Blended infrastructure cost per active school stays within the unit-economics ceiling agreed before pilot pricing.
- Every export respects tenant and role scope; no export event is missing from the audit log.

---

## 5. Users and Jobs to Be Done

| Persona | Role and context | Primary job | Core need | Product answer | Success signal |
|---|---|---|---|---|---|
| **Parent / Guardian** | Working parent, often phone-first, low time, may be on metered data | "Tell me my child is safe and progressing; let me act now" | Real-time, plain-language updates; one-tap acknowledgement, payment or reply; calm design | Child Today view, action cards, notification deep links, offline cache | Knows at a glance how the day is going; does not chase the office for basics |
| **Teacher** | Handles 40 to 60 students across sections, teaches, marks, communicates | "Let me finish attendance, marks and parent follow-up before I leave" | Fast offline entry, clear pending list, minimal typing | Teacher Home, Update tab, Classes, Timetable, Profile and batch actions | Marks, homework and replies done in one short flow |
| **Principal / School Admin** | Accountable for everything; moves between office and floor | "Show me what needs attention now and who owns it" | Live command desk, exception queues, drill-downs, exports | School Home, People, Records, Comms, Settings; overlays for all workflows | Runs the morning huddle from one screen |
| **Trust / Organisation Admin** | Oversees multiple branches; needs comparability without micromanagement | "Let branches run, but let me see the truth across them" | Aggregated rollups, branch isolation, inherited branding, student transfers | Org dashboards, branch portfolio, org branding inheritance, transfer workflow | Branch comparisons are consistent and audit-safe |
| **Platform Super Admin** | Onboards schools, supports incidents, manages plan configuration | "Configure, observe and recover without touching the database" | Safe impersonation, feature flags, job and notification diagnostics, audit | `/admin` console and DevTools with read-only defaults and audit trails | Resolves support tickets without engineering escalation |
| **Student (secondary)** | Recipient of homework, results and tutor help | "Show me what is due and where I need help" | Clear upcoming work, published results, safe tutor | Student views inside teacher-approved scope, gamification, skill tests | Knows the next step without asking a teacher |
| **Alumni** | Former student, may donate, mentor or attend events | "Keep me connected on my terms" | Consent-based directory, campaigns, events, mentorship | Alumni portal and campaigns module | Engages without seeing current student data |

**Jobs to be done**

| # | When... | I want to... | So that... |
|---|---|---|---|
| J1 | A child does not arrive by the expected time | Know within minutes and give the reason | I am not left anxious and the school can account for the child |
| J2 | I stand in front of a noisy class | Mark attendance and start teaching in seconds | I do not lose lesson time to administration |
| J3 | The school needs fees collected before a deadline | See who owes what, pay in one tap and get a receipt | I do not stand in a queue or miss a discount window |
| J4 | A term ends | See understandable results, attendance and report comments | I know what my child improved and what needs attention |
| J5 | I run a school morning | See attendance, exceptions, pending fees and risk in one place | I can assign follow-up before the day runs away |
| J6 | A deadline is missed or a child is struggling | Get a specific, evidence-backed next step | The child gets help early, not at year end |
| J7 | A group of schools needs a board view | Compare branches without breaking each school's privacy | I can intervene where it matters and not re-key data |

---

## 6. Scope, Assumptions and Release Boundaries

### 6.1 Planned release layers

| Layer | In scope for v1.0 | Priority |
|---|---|---|
| **Identity and access** | School onboarding, OTP parent login, staff password login, JWT access and rotating refresh tokens, role and scope model, parent-child consent linking, audit trail, multi-branch org scope | P0 |
| **School setup** | Academic year, classes and sections, subjects, staff provisioning, student CSV import, timetable import, branding kit, school discovery listing | P0 |
| **Daily school loop** | Class and period attendance, offline marking, absence event, leave-aware cross-check, parent notification with deep link, admin exception queue, staff attendance and leave, timetable change requests and substitutions | P0 |
| **Teaching and learning** | Lesson plans, syllabus coverage, homework, gradebook, exams, results, report cards, AI Report Card 2.0, AI Tutor 2.0, skill tests, positive gamification | P0 core; P1 for AI and gamification |
| **Family engagement** | Unified parent home, announcements, messaging, PTM, events and RSVP, calendar, Parent Pulse, fees and online payment, library, transport, health, ID cards, scholarships | P0 core; P1 for online payment, Parent Pulse and extensions |
| **School operations** | Admissions CRM and auto-onboarding, fee ledger and recovery, transport routes and GPS, library, health records, ID cards, scholarships, alumni, compliance calendar, inventory roadmap | P0 core; P1 for automation and extended operations |
| **Engagement** | XP, badges, levels and streaks for effort and improvement; opt-in and never public ranking by marks | P2 |
| **Intelligence** | AI Gateway with provider routing, safety and cost controls; PEWS 2.0 with explainability and intervention tracking; analytics and exports | P0 |
| **Agentic OS** | Agent Orchestrator, event bus, condition and action engine, autonomy policy, audit log, Phase 1 agents F1, F2, F7 and F10; remaining F3 to F25 captured in the feature catalogue | P0 Wave 1; P1 and P2 later waves |
| **Platform and operations** | Offline sync, localisation, branding, exports, DevTools, health endpoints, observability, backups, DPDP workflows, accessibility | P0; P1 for advanced ops and languages |

### 6.2 Explicit deferrals

- **Payments beyond the gateway abstraction:** v1.0 defines the payment port and the parent fee display. Gateway integration can be enabled per school when commercial terms are ready; the ledger and receipt model must be correct from day one.
- **WhatsApp messaging:** the channel is designed into `Notify` from day one. Phase 1 agents use approved WhatsApp templates; if BSP approval slips, push and SMS fallback carry the loop and the agent backlog is re-sequenced.
- **Alumni, scholarships and full inventory:** data model and light surfaces are scoped, but rich campaigns, donation reconciliation and procurement automation are P2.
- **Predictive CCTV, transport optimisation and advanced payroll:** catalogued as later agentic features, not v1.0 commitments.
- **Live multi-user collaboration on admin web:** not required for launch; admin web is a command console, not a document editor.

### 6.3 Assumptions

| # | Assumption | Consequence if false |
|---|---|---|
| A1 | Pilot schools can provide student, staff and timetable data in CSV or spreadsheet form | Onboarding needs a manual concierge path and a longer one-day target |
| A2 | Android is the primary teacher and parent device, with iOS secondary | iOS parity work is pulled forward or Android-only pilot is accepted |
| A3 | Connectivity is intermittent but not absent for whole days | Offline cache and outbox must cover the full teacher day, including marks and messages |
| A4 | Schools accept one-day onboarding with a named local champion | Adoption risk rises and field support must be funded |
| A5 | Parents will use an app or web link for the core loop | SMS-first fallback and lower WAF target apply |
| A6 | A payment provider can be abstracted behind a single port | Gateway choice becomes a release blocker for online fee collection |
| A7 | An LLM provider abstraction can serve multiple providers with fallback | AI features degrade to deterministic drafts and templates |
| A8 | Per-school data stays within roughly 5,000 students and 5 years of history at launch | Sharding, archival and read-model work moves into the first release |
| A9 | Pilot schools accept DPDP-aligned consent and retention terms | Legal review must precede onboarding and could delay the pilot |
| A10 | A small cross-functional team can protect P0 depth | P1 items slip; the P0 loop remains the non-negotiable release |

### 6.4 Definition of done

A requirement is done only when: its acceptance criteria pass in automated or recorded manual tests; it respects tenant and role scope; its loading, empty, error, offline and reduced-motion states are designed; it emits the events and audit entries it promises; its parent-facing copy has been reviewed; and its telemetry appears on the relevant dashboard. No P0 flow may ship with a dead end, an orphan notification destination or an untested migration.

---

## 7. Product Architecture

### 7.1 System context

Enroll+ is a multi-tenant modular monolith with one server and several first-party clients. Clients never talk directly to the database. Every privileged or automated capability, including agent actions, enters through the same API and service layer that a human uses.

```mermaid
flowchart LR
    subgraph C["Clients"]
        APP["Compose Multiplatform apps<br/>School, Teacher, Parent, Alumni, Student"]
        CACHE[("Room / SQLite<br/>read cache + write outbox")]
        WEB["Next.js admin web<br/>/admin, onboarding, marketing"]
    end

    subgraph S["Ktor server - modular monolith"]
        API["REST API<br/>/api/v1, /api/admin<br/>JWT, SchoolAccess, RBAC"]
        NOTIFY["Notify spine<br/>in-app, FCM, email, SMS, WhatsApp"]
        JOBS["Background jobs<br/>PEWS, pulse, report cards, exams, transport sync"]
        AIGW["AI Gateway<br/>provider routing, budgets, guardrails"]
        ORCH["Agent Orchestrator<br/>events to conditions to actions to audit"]
        BRAND["Branding service<br/>org inheritance, subdomain, assets"]
        EXPORT["Export service<br/>PDF, CSV, board briefs"]
    end

    subgraph D["Data plane"]
        PG[("PostgreSQL<br/>150+ planned tables")]
        SUP[("Supabase Storage<br/>brand assets, media, exports")]
    end

    subgraph X["External services"]
        FCM["FCM push"]
        LLM["LLM providers"]
        WHATS["WhatsApp Business API"]
        PAY["Razorpay / Cashfree"]
        MAPS["Google Maps / OR-Tools"]
        VISION["Google Vision"]
    end

    APP <--> CACHE
    APP --> API
    WEB --> API
    API --> PG
    API --> NOTIFY
    API --> AIGW
    API --> BRAND
    API --> EXPORT
    BRAND --> SUP
    BRAND --> PG
    NOTIFY --> FCM
    NOTIFY -.-> WHATS
    JOBS --> PG
    JOBS --> NOTIFY
    AIGW --> LLM
    AIGW --> PG
    ORCH --> PG
    ORCH --> NOTIFY
    ORCH --> AIGW
    ORCH -.-> PAY
    ORCH -.-> MAPS
    APP -.-> PAY
    APP -.-> MAPS
    API -.-> VISION
```

Dashed edges are phase-gated integrations. The API and data contracts exist from the first server milestone so a later integration does not become an architectural rewrite.

### 7.2 Architecture invariants

1. **Tenant identity comes from the token, never from the request body.** Every request runs through school, organisation or platform scope guards. A forged `school_id` in a payload or query string is ignored.
2. **One write path for communication.** All notifications go through `Notify`; preferences, quiet hours, rate limits, deep links and delivery logging live there and are never re-implemented inside a feature.
3. **Server owns truth; clients cache it.** Offline writes enter an outbox with an idempotency key. The server resolves conflicts and returns canonical state.
4. **One identity for humans and agents.** Agents call the same application services and APIs as staff, with an actor identity, scoped permissions and an audit record. No agent gets a private database shortcut.
5. **The event bus is the integration seam.** Features emit domain events; the orchestrator subscribes, evaluates conditions, dispatches actions and records outcomes.
6. **AI is always mediated.** Model calls go through the AI Gateway for redaction, routing, budgets, prompt versioning and fallback. No feature embeds a provider key or calls a model directly.
7. **Every important transition is auditable.** Attendance overrides, role changes, child linking, fee edits, result publication, report card approval, exports and agent actions produce before-and-after records.
8. **Migrations are forward-only and rehearsed.** Flyway owns schema evolution; every migration is tested against a production-sized snapshot before release.

### 7.3 Client architecture

The client is a single Kotlin Multiplatform codebase with shared domain, data and presentation modules. Compose Multiplatform renders Android, iOS, desktop and web; platform-specific integrations are narrow expect/actual adapters for storage, push, files and device capabilities.

| Concern | Planned choice |
|---|---|
| Language and UI | Kotlin 2.2.10; Compose Multiplatform 1.10.3 |
| Networking | Ktor client 3.4.3, JSON serialisation, auth token interceptor |
| Dependency injection | Koin 4.0.0, module per feature and per platform |
| Architecture | MVVM with Clean Architecture boundaries; use cases own business rules; repositories own cache and network |
| Navigation | Hand-rolled typed `NavGraphV2` with role-aware roots, deep-link resolver, back-stack persistence and cold-start restore |
| Session state | Session-scoped `ViewModelStore`, cleared on logout or school switch |
| Design system | `VTheme` tokens, reusable V2 components, `VStateHost` for loading, empty, error and offline states |
| Local persistence | Room/SQLite cache and outbox, encrypted at rest where the platform provides a keystore |
| Platform targets | Android minSdk 24, compileSdk and targetSdk 36; iOS; Desktop JVM; Web Wasm primary with JS fallback |
| Quality | Kotlin detekt/static checks, Compose UI tests, unit tests for use cases and sync, screenshot checks for core screens |

**Planned screen inventory:** 153 Compose screens in total. This includes 42 parent screens, 55 school administrator screens, 35 teacher screens, and the remainder for authentication, onboarding, school discovery, library, notifications, student views and tutor flows. Screen count is a sizing and coverage tool; the design system, not the count, is the contract.

| Portal | Bottom navigation | Overlay and detail surface |
|---|---|---|
| **School** | Home, People, Records, Comms, Settings | Approximately 40 overlays: admissions, classes, timetable, attendance exceptions, exams, fees, transport, library, health, ID cards, scholarships, alumni, PEWS, report cards, branding, analytics, audit and DevTools |
| **Teacher** | Home, Update, Classes, Timetable, Profile | Approximately 25 overlays: class roster, attendance, marks, homework, lesson plan, leave, messages, PTM notes, student profile, PEWS intervention and substitutions |
| **Parent** | Home, Academics, Fees, Conversations, Profile | Approximately 30 overlays: child switcher, attendance history, homework, results, report card, fee invoice and receipt, leave request, PTM booking, transport, library, health, events, announcements and notification preferences |
| **Admin web** | Marketing site plus `/admin` console | Dashboard, people, academics, admissions, attendance, fees, communications, announcements, scheduled messages, events, leave, PEWS, tutor, report card, transport, library, health records, ID cards, scholarships, alumni, gamification, branding, language, records, settings, dev tools and logs |

### 7.4 Server and data plane

The backend is a Ktor 3.4.3 service on Netty, using Exposed 0.50.0 for database access and Flyway 11.1.0 for schema migrations. Production runs PostgreSQL; development and automated tests can run SQLite where SQL compatibility allows. The planned baseline comprises 41 feature directories, 22 core modules, roughly 199 `Table` objects in `Tables.kt` and about 150 logical tables. Fifteen SQL migrations establish the first schema.

| Server area | Responsibility |
|---|---|
| **API and routing** | Versioned REST under `/api/v1` and `/api/admin`; request authentication, school and organisation context, role guards, idempotency keys, pagination, validation and error envelopes |
| **Identity and access** | OTP and password login, JWT access and rotating refresh tokens, session revocation, parent-child linking, staff provisioning, role and scope assignments, audit |
| **Feature modules** | Auth, admissions, students, staff, classes, timetable, attendance, leave, exams, marks and gradebook, report cards, fees, announcements, messaging, events, PTM, PEWS, tutor, transport, library, health, ID cards, scholarships, alumni, gamification, discovery, branding, analytics, exports, notifications, AI Gateway and the Agentic OS |
| **Core modules** | Configuration, database, migrations, auth and security, tenancy, validation, serialization, storage, notifications, search, jobs, observability, feature flags, rate limiting, HTTP client, email and gateway adapters |
| **Background jobs** | PEWS recompute, Parent Pulse dispatch, scheduled messages, report card batching, exam result publication, transport sync, fee reminders, attendance reconciliation, outbox cleanup, retention and export generation |
| **Storage** | PostgreSQL for transactional truth; Supabase Storage for brand assets, media, attachments and generated exports, with signed URLs and tenant-scoped paths |

### 7.5 Domain modules

| Domain | Planned capabilities |
|---|---|
| **Identity and school setup** | School onboarding wizard, academic year, class and section structure, subject master, staff roles, student import, timetable import, school discovery profile, branding kit |
| **Admissions** | Lead capture from walk-in, website, phone and campaigns; stage pipeline from enquiry to enrolment; lead scoring; nurture templates; visit and application tracking; offer acceptance triggers student onboarding |
| **Students and staff** | Student profile with guardians and enrolment history; staff profile, assignments and leave; non-teaching staff; promotions and transfers; documents and notes with access control |
| **Attendance** | Class and period attendance, mark-all-present, present/absent/late/excused, offline marking, sync and conflict handling, absence events, leave cross-check, admin exception queue, staff attendance |
| **Timetable** | Day and period configuration, class and teacher timetables, room allocation, import, change requests with conflict detection, substitution suggestions, publish notifications |
| **Teaching** | Lesson plans, syllabus coverage heatmap, homework assignment and submissions, skill tests, curriculum-grounded AI Tutor, teacher usage dashboard |
| **Assessment** | Assessment schemes, marks entry and moderation, exams, results, mark sheets, report card templates, publication gates, revaluation workflow, AI Report Card 2.0 |
| **Fees** | Fee structures and terms, invoices with discounts and scholarships, instalments, collection ledger, receipts, defaulters, reminders, reconciliation, day-close report, gateway port and UPI links |
| **Communication** | Announcements with rich detail and read receipts, parent-teacher and admin threads, attachments, moderation, scheduled messages, events and RSVP, PTM booking and notes, Parent Pulse |
| **Operations** | Transport routes, stops, vehicles, drivers, student mapping, boarding and GPS; library catalogue and lending; health records; ID cards; scholarships; alumni directory and campaigns; compliance calendar |
| **Engagement** | XP, badges, levels and streaks for effort, consistency and improvement; opt-in, privacy-safe and never used to publicly rank children by marks |
| **Analytics** | Command desk metrics, attendance trends and anomalies, fee collection, syllabus coverage, PEWS cohort views, staff and notification performance, scheduled board briefs, CSV and PDF exports |
| **Platform** | Multi-branch organisation model, branding inheritance and overrides, localisation, feature flags, DevTools, health endpoints, background job monitor, audit search |

### 7.6 Notification spine

`Notify` is the only server write path for communication. A feature emits a logical notification with a category, recipient, template data, priority and destination contract. `Notify` resolves preferences, quiet hours, locale and channel eligibility; applies rate limits; writes the in-app record; dispatches to push or an approved fallback channel; and records delivery status.

- **Categories and preferences:** attendance, fees, exams and results, homework, announcements, messages, PTM and events, transport, health, school operations and agent outcomes. Parents and staff can opt into or out of categories, subject to a small set of safety-critical categories that are mandatory for child safety.
- **Rate limits:** no more than 50 outbound notifications per user per day, no more than 10 per category per hour, and digesting for low-priority bulk items.
- **Deep-link contract:** every notification carries `deep_link`, `ref_type` and `ref_id`. A central resolver maps the destination to the right role home and entity, works from cold start, warm start and logged-out state, and falls back safely if the record is no longer accessible.
- **Event registry:** planned domain events include `attendance.marked`, `attendance.absent`, `attendance.corrected`, `marks.published`, `result.published`, `homework.assigned`, `homework.submitted`, `leave.applied`, `leave.decided`, `fee.status_changed`, `payment.succeeded`, `announcement.published`, `message.received`, `ptm.booked`, `event.published`, `transport.boarded`, `pews.updated` and `report_card.published`.
- **Delivery log:** per-channel attempt, provider reference, status, error class and retry count. Support can see why a notification did not arrive without opening the database.

### 7.7 Intelligence layer

The AI layer is a governed capability, not a collection of embedded prompts.

| Capability | Planned behaviour |
|---|---|
| **AI Gateway** | Single entry for model calls. Provider registry with fallback, per-school token and cost budgets, prompt and template versioning, response schema validation, PII redaction, retry and circuit breaker, offline fallback templates, audit of model, version, latency and cost |
| **PEWS 2.0** | Explainable early warning score combining attendance, marks trend, homework completion, behaviour and engagement signals, fee stress where appropriate and staff observations. Returns contributing factors, a recommended intervention and a confidence note. Staff can accept, dismiss or correct the flag; every intervention has an owner, due date and outcome. No automatic parent-facing risk label |
| **AI Report Card 2.0** | Drafts term comments from the actual evidence set: marks, attendance, homework, assessments and teacher notes. Shows citations for each evidence point, tone and fairness checks, teacher edit and approval, version history and publication gate. Parent-facing content only after teacher approval |
| **AI Tutor 2.0** | Curriculum-grounded help for students within teacher-approved scope and school policy. Cites class material, refuses unsafe or out-of-scope requests, logs usage, lets teachers disable it for a class and never crosses child or tenant scope |
| **Parent Pulse** | Short, timed, low-friction pulse surveys. Supports anonymity where promised, tracks response rate and trends by class or grade, and surfaces results to administrators without exposing individual parent identity when the survey is anonymous |
| **Analytics** | Deterministic dashboards and exports computed from source records. AI narratives never introduce a number that is not in the underlying result set |
| **Agentic OS** | See §7.8 |

### 7.8 Agentic OS

The Agentic OS is the event-driven control plane that turns school data into governed action. It is designed as a first-class subsystem of the server, with its own schema, policy and audit.

```mermaid
flowchart LR
    EV["Domain events"] --> BUS["Event bus and ingestion"]
    SCHED["Schedules and timers"] --> BUS
    BUS --> ORCH["Agent Orchestrator"]
    ORCH --> COND["Condition engine<br/>rule, threshold, AI-classified, composite"]
    COND --> POLICY["Autonomy policy<br/>suggest, draft and approve, auto within guardrails"]
    POLICY --> ACTION["Action dispatcher"]
    ACTION --> NOTIFY["Notify"]
    ACTION --> PAY["Payment links"]
    ACTION --> DOC["PDF and documents"]
    ACTION --> FLAG["PEWS and tasks"]
    ACTION --> WEB["Webhooks"]
    ACTION --> HUMAN["Human approval queue"]
    ORCH --> AUDIT[("agent_events<br/>agent_audit_log")]
    ACTION --> AUDIT
```

- **Condition types:** deterministic rule, numeric threshold, AI-classified reply or document, composite boolean and time-window conditions. Every condition result is stored with the inputs that produced it.
- **Action catalog:** `WHATSAPP_SEND`, `SMS_SEND`, `EMAIL_SEND`, `PUSH`, `UPI_LINK`, `PDF_GEN`, `CALENDAR_EVENT`, `WEBHOOK`, `PEWS_FLAG`, `CREATE_TASK`, `ESCALATE_HUMAN`.
- **Autonomy levels:** *Suggest* puts a recommendation in a queue; *Draft and approve* prepares an action for a human owner; *Auto within guardrails* executes only an allow-listed template, bounded rate and reversible action. The default is draft and approve. Consequential irreversible actions always require a human.
- **Control plane:** per-agent enable and disable, school-level kill switch, allow-listed templates, rate caps, quiet hours, approval console, replay-safe event handling and outcome metrics.
- **Audit:** `agent_events` records the triggering event, condition evaluation and inputs. `agent_audit_log` records the action, actor, policy version, approval, result and downstream reference. Approximately 35 new tables are planned for events, conditions, actions, approvals, agent configuration, templates, conversation state and outcome tracking.

**Agent feature catalogue (F1 to F25)**

| ID | Feature | Release intent |
|---|---|---|
| F1 | Auto-Attendance Reconciliation | Phase 1, P0 |
| F2 | Admission Lead-to-Enrollment | Phase 1, P0 |
| F3 | Compliance and Audit | Later wave |
| F4 | AI Exam Paper Generator | Later wave |
| F5 | Parent Engagement Scorer | Later wave |
| F6 | Transport Route Optimizer | Later wave |
| F7 | Smart Fee Recovery | Phase 1, P0 |
| F8 | Homework Auto-Checker | Later wave |
| F9 | Auto-Timetable Generator | Later wave |
| F10 | UPI Auto-Fee Collection | Phase 1, P0 |
| F11 | Auto-Report Card Comments | Later wave |
| F12 | PTM Auto-Scheduler | Later wave |
| F13 | Auto-Staff Payroll | Later wave |
| F14 | Smart Inventory and Procurement | Later wave |
| F15 | Auto-Circular and Consent Tracker | Later wave |
| F16 | Auto-Birthday and Event Wisher | Later wave |
| F17 | Auto-Syllabus Pace Catch-Up | Later wave |
| F18 | Auto-School Reputation Monitor | Later wave |
| F19 | Auto-Withdrawal and TC Workflow | Later wave |
| F20 | Auto-CCTV Incident Detector | Later wave |
| F21 | Auto-Parent Query Router | Later wave |
| F22 | Auto-Grant and Scholarship Finder | Later wave |
| F23 | Auto-Staff Performance Reviewer | Later wave |
| F24 | Auto-Emergency Broadcast | Later wave |
| F25 | Auto-Competitive Exam Tracker | Later wave |

Phase 1 also includes the orchestrator, WhatsApp Business API integration and the approval console. Later waves are sequenced only after Phase 1 agents meet their outcome and safety thresholds.

### 7.9 Security, identity and privacy

- **Authentication:** parents sign in by phone OTP; staff by verified email and password; organisation and platform admins use the same identity service with stronger session policy. Access tokens are short-lived, refresh tokens rotate and are revoked on logout, password change or role change.
- **Authorisation:** role and scope matrix across parent, teacher, school admin, org admin, platform super admin, student and alumni. Teachers are limited to assigned classes and students, org admins to their organisation, platform staff to explicit support scope.
- **Tenant isolation:** `school_id` is derived from the token; every repository query is scoped; automated cross-tenant tests are mandatory for every route module.
- **Child data:** consent registry, guardian linking verification, minimum-necessary staff access, audit of sensitive reads, no ad-tech use, data localisation and retention policy aligned to DPDP.
- **Storage and transport:** TLS 1.2 or above in transit, AES-256 at rest, secrets in a managed store, signed URLs for assets, malware scanning on uploads and backups with restore drills.
- **Payments:** tokenised hosted gateway; no card data stored; idempotent callbacks and reconciliation.

### 7.10 Integrations and deployment

| Integration | Purpose | Release gate |
|---|---|---|
| FCM | Push delivery | P0 |
| LLM provider pool | AI features through the AI Gateway | P0 with deterministic fallback |
| Supabase Storage | Brand and media assets | P0 |
| Razorpay or Cashfree | Online fee collection and UPI | Gateway port in P0; live integration phase-gated |
| WhatsApp Business API | Agent and school messaging | Phase 1 agent gate, push and SMS fallback |
| Google Maps and OR-Tools | Transport tracking and route optimisation | P1 for tracking; later for optimisation |
| Google Vision | ID card and document OCR | P1 |
| Next.js web | Public site, onboarding and `/admin` console | P0 |

Environments are local, staging and production. CI runs static analysis, server tests, client unit tests, migration checks and a cross-tenant test suite. Releases are staged with feature flags; the API remains backward compatible within a major version; the Android app ships through the release workflow and the server through a controlled deployment with health checks and graceful shutdown.

---

## 8. Core User Journeys

### J1 - The morning attendance loop

```mermaid
sequenceDiagram
    actor T as Teacher
    actor P as Parent
    participant APP as Teacher app
    participant API as Ktor API
    participant N as Notify spine
    participant AG as Reconciliation agent
    participant AD as Admin console

    T->>APP: Opens class, marks all present, marks 2 absent
    APP->>API: Sync attendance (idempotent, offline-safe)
    API->>API: Cross-check approved leave, transport, sibling, calendar
    API->>N: attendance.absent events
    N-->>P: Push + deep link "Riya is marked absent - reply with reason"
    P-->>API: One-tap reason (sick / travel / no reason)
    API->>AG: Reply classified, status updated
    alt Unresolved after 2 hours
        AG->>N: Escalate to teacher, then admin queue
        N-->>AD: Exception card with SLA and owner
    end
    AD-->>API: Resolve or assign follow-up
```

**Success:** parent informed in under 5 minutes; ≥ 80% of exceptions closed in under 2 hours; admin sees the remainder with owner and SLA.

### J2 - Fee collection without the queue

1. Fee structure is published for a class/term; invoices generate for all enrolled students with sibling or scholarship adjustments.
2. Parent receives one calm reminder with invoice summary, due date and a deep link.
3. Parent opens the invoice, pays by UPI/card (or records offline payment), and receives a receipt instantly.
4. Admin ledger reconciles; overdue list narrows to genuine defaulters; the fee-recovery agent drafts a personalised, approved outreach sequence.
5. Admin exports a collection report for the trust/board meeting.

### J3 - The teacher's day

1. Home shows today's timetable, classes, pending attendance, homework to review and unread parent messages.
2. Teacher marks attendance offline; the outbox syncs when signal returns.
3. In class, teacher opens the lesson plan, assigns homework, and later records marks from a seating/student list.
4. AI Report Card 2.0 drafts term comments from real evidence (marks, attendance, homework, PEWS). Teacher edits and approves; nothing publishes without approval.
5. Teacher sees PEWS alerts for their students with a suggested intervention and logs the outcome.

### J4 - The principal's Monday pulse

1. Command Desk opens on the home tab: greeting, search, Today card, hero KPIs (students, teachers, presence, fees), Attention list (PEWS, unresolved absences), fee collection and upcoming events.
2. Principal taps the attendance KPI → analytics with daily trend, anomalies and class comparison.
3. Principal filters to a branch (org admin), opens the PEWS cohort, assigns an intervention owner and a due date.
4. Friday: a one-click board brief exports attendance, fee collection, syllabus coverage, risk and staff attendance.

### J5 - From admission lead to enrolled student

1. Enquiry arrives from walk-in, website form, phone or campaign → captured as a lead.
2. Lead is scored (fit, source, intent); nurture sequence sends fee structure, virtual tour and open-day invite.
3. Visit is scheduled; application collected; interview/assessment recorded; offer issued.
4. Acceptance triggers **auto-onboarding**: student record, class/section, guardian accounts, fee plan, transport stop, ID card, welcome message.
5. Principal sees funnel conversion by source and stage; no spreadsheet, no re-typing.

### J6 - The parent's evening check-in

1. Parent opens Enroll+ → child's Today: attendance, homework due, new results, notices.
2. Switches between children with one tap.
3. Replies to teacher message, acknowledges a PTM slot, pays a due fee, or reads the report card.
4. Everything works offline for read; actions queue and confirm when online.

---

## 9. Functional Requirements

### Epic A - Identity, tenancy and access

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| ENR-AUTH-01 | **Strict multi-tenant isolation.** `school_id` is derived exclusively from the JWT; every school-scoped query is guarded by `SchoolAccess`. | P0 | Automated tenant-isolation test suite covers every route module; a forged school ID in body/query is ignored; any leak is a release blocker. |
| ENR-AUTH-02 | **Role and scope model.** Parent, Teacher, School Admin, Org Admin, Platform Super Admin, Alumni; teacher access limited to assigned classes; org admins scoped to their branches. | P0 | Permission matrix documented and tested; unauthorised role/scope access returns 403 with no data leakage. |
| ENR-AUTH-03 | **Authentication.** Parent OTP login; staff email/password; JWT access + rotating refresh; logout revokes refresh; optional device list. | P0 | Refresh rotation tested; replayed refresh rejected; session expiry behaves per role; logout clears local cache and ViewModels. |
| ENR-AUTH-04 | **Parent–child linking with consent.** Parent requests link via code or admin invite; school verifies; multiple children supported; unlink audited. | P0 | Only approved links expose child data; link status visible to both sides; revoking access takes effect immediately. |
| ENR-AUTH-05 | **One-day onboarding.** Guided wizard for school profile, branding, academic year, classes/sections, staff provisioning, student CSV import and timetable import. | P0 | A new school can import 500 students, 40 teachers, timetable and brand kit and mark first attendance in ≤ 1 school day with no engineering help. |
| ENR-AUTH-06 | **Multi-branch and org context.** Organisation admins see consolidated rollups, branch details and student transfers; branch admins see only their school. | P1 | Transfers preserve academic history; org admin cannot see a branch outside their org; JWT org claims tested. |
| ENR-AUTH-07 | **Audit trail.** Login, role change, child link, fee edit, mark override, report publish, agent action and data export are logged with actor, time and before/after. | P0 | Admin can query audit log for a student/staff member; logs immutable and retained per policy. |

### Epic B - Daily attendance loop

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| ENR-ATT-01 | **Sub-minute attendance.** Class/period attendance with mark-all-present, per-student status (present, absent, late, excused), offline-first and idempotent sync. | P0 | Median marking time ≤ 30 s for 40 students; works with no network and syncs on reconnect without duplicates. |
| ENR-ATT-02 | **Absence event with deep link.** Marking absent emits `attendance.absent`; parent receives push (or SMS fallback) within 5 minutes with child, class, time and a reason action. | P0 | p95 delivery ≤ 30 s; notification tap opens the exact child/day detail; SMS fallback configurable per school. |
| ENR-ATT-03 | **Leave-aware cross-check.** Before alerting, check approved leave, transport boarding, sibling attendance, calendar and earlier parent note; classify authorised vs unverified. | P0 | Authorised absences do not trigger escalation; classification reason visible to admin and logged. |
| ENR-ATT-04 | **Auto-Attendance Reconciliation Agent (F1).** On unverified absence, run escalation ladder: WhatsApp T+5 min → SMS T+25 → teacher T+45 → PEWS flag T+60 → admin T+2 h; auto-resolve when parent replies; configurable per school. | P0 | Pilot schools see ≥ 60% of unverified absences acknowledged without staff call; every step audited; human can pause or override. |
| ENR-ATT-05 | **Admin exception queue.** All unresolved attendance exceptions with child, class, elapsed time, owner, channel attempts and next action; assign/escalate/resolve. | P0 | Queue reflects server truth in real time; SLA breach highlighted; resolving updates parent-visible status. |
| ENR-ATT-06 | **Attendance intelligence.** Daily trend, class/teacher comparison, chronic absence, anomaly and exam correlation; export for compliance/board reporting. | P1 | Admin can drill from KPI to student list; exports reconcile with source records; anomalies explain their factors. |
| ENR-ATT-07 | **Teacher attendance & leave.** Staff check-in/check-out, leave requests and approvals; non-teaching staff included. | P0 | Staff attendance visible in admin dashboard; approved leave updates substitution/availability view. |

### Epic C - Teaching and learning

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| ENR-ACAD-01 | **Timetable management.** Day configuration, period structure, class/teacher timetable, import, change requests with conflict detection and approval. | P0 | Clash of teacher/room is blocked; changes notify affected teachers/parents; teacher sees day/week view. |
| ENR-ACAD-02 | **Lesson plans and syllabus coverage.** Weekly plans per class/subject, coverage marking, admin heatmap with lagging alerts. | P0 | Coverage rolls up to class and department; behind-schedule cells turn amber/red; export available. |
| ENR-ACAD-03 | **Homework.** Assign to class/section/individual, due dates, submissions/attachments, completion tracking, parent visibility. | P0 | Missing homework appears on teacher/student/parent views; due dates appear on calendar; offline cache works. |
| ENR-ACAD-04 | **Gradebook and assessments.** Configurable assessment schemes, marks entry offline, moderation, publication gate (draft → review → publish), parent view after publish. | P0 | Marks cannot be seen by parents before publication; audit shows who edited/published; averages match exports. |
| ENR-ACAD-05 | **Exams and results.** Exam calendar, assessment records, results compilation, report card generation, marksheet export. | P0 | Results reconcile with gradebook; report cards show attendance and comments; revaluation path exists. |
| ENR-ACAD-06 | **AI Report Card 2.0.** Draft evidence-based comments from marks, attendance, homework and PEWS; teacher edits and approves; version history; tone and fairness guardrails. | P1 | Zero comments publish without teacher approval; draft citations show which evidence was used; teacher acceptance ≥ 60%; complaints traceable. |
| ENR-ACAD-07 | **AI Tutor 2.0.** Curriculum-grounded help for students within teacher-approved scope; teacher heatmap of topics and efficacy; safety filters; no cross-child data. | P1 | Tutor answers cite the class material; unsafe/inappropriate prompts blocked; teacher sees usage and can disable for a class. |
| ENR-ACAD-08 | **Positive gamification.** XP, badges, levels and streaks for effort and improvement; opt-in; never shames or publicly ranks children by marks. | P2 | School can disable; no PII visible across students; parent view explains the points. |

### Epic D - Family engagement

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| ENR-FAM-01 | **Unified parent home.** Today view per child, child switcher, outstanding actions, recent updates; consistent loading/empty/error states. | P0 | Parent reaches any child's attendance, homework, results and fees in ≤ 2 taps; works offline with cached state. |
| ENR-FAM-02 | **Actionable notification spine.** Expose `deep_link`, `ref_type`, `ref_id` in notification DTOs; every notification carries a destination; central notification centre; category preferences, quiet hours and rate limits. | P0 | Tapping every notification type lands on the correct screen/entity (automated deep-link matrix test); preferences honoured server-side; no orphan destinations remain. |
| ENR-FAM-03 | **Announcements with detail.** Targeted announcements (school/class/role), rich detail screen, read receipts, attachments, scheduling. | P0 | Parents can open announcement detail from notification; admins see read/unread counts; no duplicate broadcast on retry. |
| ENR-FAM-04 | **Messaging.** Parent–teacher and admin threads, attachments, read receipts, search, report/abuse path, translation indicator (P1). | P0 | Thread opens from notification; unread counts accurate across devices; teachers have response-time visibility. |
| ENR-FAM-05 | **PTM scheduling.** Slot creation, parent booking, reminders, reschedule, meeting notes; priority queue for flagged students. | P0 | Double-booking prevented; reminder delivered 24 h and 1 h before; notes visible to parent post-meeting. |
| ENR-FAM-06 | **Events and calendar.** Event creation/registration/RSVP, academic calendar, holidays, add-to-device-calendar, reminders. | P0 | RSVP counts accurate; calendar entries respect timezone/holiday config; notification deep-links to event detail. |
| ENR-FAM-07 | **Parent Pulse.** Short, well-timed, low-friction surveys with response analytics and trend by grade/class. | P1 | Response rate tracked; anonymity preserved where promised; results appear in admin insights. |
| ENR-FAM-08 | **Leave requests.** Parent applies, admin/teacher approves with reason; status visible; attendance cross-checked automatically. | P0 | Approved leave suppresses absence alerts; decisions notify parent with deep link; history retained. |
| ENR-FAM-09 | **Fees in the parent portal.** Invoice list, break-up, due dates, payment port, online payment (UPI/cards via gateway), receipts, partial/installment status. | P0 (display and payment port; provider enablement phase-gated) | Parent sees live status matching admin ledger; payment confirmation idempotent; receipt downloadable; failed payment leaves no false paid state. |

### Epic E - School operations

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| ENR-OPS-01 | **Admissions CRM.** Multi-channel lead capture, scoring, stage pipeline (enquiry → visit → application → offer → enrolled), nurture templates, source analytics, bulk import. | P0 (core) / P1 (scoring and automation) | Principal sees conversion by stage/source; duplicate leads merge; an accepted offer can create an enrolled student without retyping. |
| ENR-OPS-02 | **Admission auto-onboarding (F2).** On acceptance, create student, class placement, guardian accounts, fee plan, transport stop, ID card and welcome message. | P0 | One approval triggers all records; failures surface as actionable admin tasks; audit trail per step. |
| ENR-OPS-03 | **Fee management.** Structures, invoices, discounts/scholarships, collection ledger, defaulters, reminders, receipts, reconciliation, day-close report. | P0 | Ledger balances to zero; no duplicate invoice on retry; reminders respect preferences; export matches dashboard totals. |
| ENR-OPS-04 | **Fee recovery agent (F7).** Drafts tailored reminder cadence per defaulter with school approval; detects broken promises; escalates to admin; never harasses. | P0 | Pilot reduces term-end outstanding by ≥ 15%; every message approved or policy-bounded; opt-out honoured. |
| ENR-OPS-05 | **Transport.** Routes, stops, vehicles, drivers, student mapping, live GPS tracking, bus boarding attendance, ETA/delay notifications to parents. | P0 (core) / P1 (live map polish) | Parent sees live bus location and boarding event; unauthorised stop changes blocked; breakdown raises admin alert. |
| ENR-OPS-06 | **Health records.** Allergies, conditions, incidents, medication log, emergency contacts with strict role-based access. | P0 | Only authorised staff see medical detail; parent can view/update; access audited. |
| ENR-OPS-07 | **Library.** Catalogue, copies, issue/return, due dates, fines, reservations, audit log. | P1 | Stock count reconciles; overdue reminders sent; no issue beyond availability. |
| ENR-OPS-08 | **ID cards.** Branded student/staff ID generation in batches, photo handling, export PDF. | P1 | 500 cards generate ≤ 5 min; branding matches school kit; reprint audit. |
| ENR-OPS-09 | **Scholarships and alumni.** Scholarship workflow; alumni directory, campaigns, donations and mentorship. | P2 | Records link to fee discounts; donations reconciled; alumni consent respected. |
| ENR-OPS-10 | **Compliance calendar.** Track statutory circulars, inspection dates, licence renewals and document expiries with reminders and owners. | P1 | Every item has owner/due date; overdue escalates; completion stored with evidence. |

### Epic F - Agentic OS and intelligence

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| ENR-AI-01 | **Agent Orchestrator and event bus.** Central engine: event ingest → condition evaluation (rule, threshold, AI-classified, composite) → action dispatch → outcome/audit log; per-agent enable/disable and school kill switch. | P0 | Every agent action has an `agent_events` record and an `agent_audit_log` entry; replay is idempotent; school can kill any agent instantly. |
| ENR-AI-02 | **Autonomy policy engine.** Three levels per action: *Suggest*, *Draft & Approve*, *Auto within guardrails*. Default is Draft & Approve; irreversible/consequential actions always require a human owner. | P0 | Policy shown in admin UI; auto actions limited to allow-listed templates and rate limits; override/escalation path tested. |
| ENR-AI-03 | **Phase 1 agents.** F1 auto-attendance reconciliation, F2 admission lead-to-enrollment, F7 smart fee recovery and F10 UPI auto-fee collection. | P0 | Each agent has a success metric, an eval set and an approval console; every automated action is bounded by autonomy policy and rate limits; a pilot school validates the attendance and fee loops end-to-end. |
| ENR-AI-04 | **PEWS 2.0.** Explainable risk score with contributing factors (attendance, marks trend, homework, behaviour/engagement, fees), intervention recommendation and outcome tracking; precision/recall dashboard. | P0 (explainability and intervention tracking) | Teacher/admin see why a student is flagged; every flag can be converted to an intervention with owner/due date; no flag auto-sent to parents without staff approval. |
| ENR-AI-05 | **Multi-channel delivery.** FCM push, email, SMS and WhatsApp Business API (approved templates, opt-in, consent, cost tracking) under one delivery log with fallback ladder. | P0 for push and Phase 1 WhatsApp templates; P1 for remaining channels | School chooses channels per category; WhatsApp templates approved; delivery status visible; quiet hours respected. |
| ENR-AI-06 | **Reply understanding.** Classify free-text parent replies (reason for absence, intent, sentiment, language) with confidence; route high-confidence updates automatically and low-confidence to a human. | P0 for attendance replies; P1 for general intent routing | ≥ 90% classification accuracy on eval set; low-confidence never auto-resolves an exception; all classifications logged. |
| ENR-AI-07 | **AI Gateway governance.** Model registry, provider fallback, per-school token/cost budgets, PII redaction, prompt/version logs, offline/fallback behaviour, no training on school data. | P0 | No student PII in third-party prompts unless contractually permitted and redacted; cost per school visible; provider outage degrades gracefully. |
| ENR-AI-08 | **Learning loop.** Monthly review of agent outcomes (channel reply rates, intervention success, template accept rate) produces proposed threshold/template changes requiring human approval. | P2 | Before/after metrics available; changes versioned; no silent self-modification. |

### Epic G - Platform and administration

| ID | Requirement | Priority | Acceptance criteria |
|---|---|---|---|
| ENR-PLT-01 | **School Branding Kit.** Per-school logo, colours, login/splash background, subdomain, app icon and favicon; pre-auth cache; org-level inheritance with per-branch override. | P0 (single school) / P1 (org inheritance) | Branding loads before login; fallback default if missing; changing colours passes contrast check; org override behaves per spec. |
| ENR-PLT-02 | **Offline mode and sync.** Read cache for home, announcements, timetable, teacher day; write outbox for attendance, marks, homework, messages, leave; conflict resolution and stale-data indicators. | P0 | Airplane-mode test passes for all outbox actions; no duplicate records after reconnect; pending age visible to support. |
| ENR-PLT-03 | **Unified event taxonomy and analytics.** Define and instrument the events in `ANALYTICS_INVENTORY.md` / `FIREBASE_ANALYTICS_EVENT_TRACKING_PLAN.md`; privacy-respecting dashboards for WAF, attendance loop, fees, notification CTR, AI acceptance. | P0 | North Star and G1–G10 computed automatically; events validated; no child PII in analytics payloads. |
| ENR-PLT-04 | **Deep-link registry.** Every registered deep link is implemented, role-aware and tested on cold start, warm start and logged-out states. | P0 | Automated matrix covers parent/teacher/admin × notification type; unknown links fall back safely to home. |
| ENR-PLT-05 | **Exports and board briefs.** Student/attendance/fee/result CSV and PDF exports; scheduled weekly/monthly board brief with key metrics and trends. | P1 | Export respects tenant and role; totals reconcile with dashboards; scheduled brief delivered reliably. |
| ENR-PLT-06 | **Localisation.** Externalised strings across apps and web; English and Hindi at launch, additional languages via config; locale-aware dates, numbers and currency. | P1 | No hardcoded user-facing strings in primary flows; language switch without logout; layouts hold at +30% text length. |
| ENR-PLT-07 | **Super-admin operations.** Dev tools for notifications/trigger jobs/OTP providers, feature flags, school health, background job monitor, delivery/error logs, impersonation with audit (read-only where possible). | P1 | Support can diagnose a stuck notification/job without DB access; every privileged action audited. |
| ENR-PLT-08 | **Privacy and data lifecycle.** Consent registry, retention schedule, parent data export, correction and deletion workflows; DPDP-compliant notice; sub-processor register. | P0 | Data-principal request completed within statutory window; deletions cascade; audit proves compliance; DPA templates ready. |
| ENR-PLT-09 | **Accessibility.** WCAG 2.2 AA across mobile apps and admin web; 44 pt touch targets; dynamic type; reduced motion; screen-reader labels; no color-only status. | P0 | Automated + manual audit passes on core journeys; accessibility statement published. |
| ENR-PLT-10 | **Reliability operations.** Health checks, graceful shutdown, job locks, backup/restore rehearsal, incident runbook, status page. | P0 | Restore drill passes; RPO ≤ 15 min / RTO ≤ 2 h documented; on-call route defined. |

---

## 10. Non-Functional Requirements

| Category | Requirement | Target |
|---|---|---|
| **Performance** | API p95 (read / write) | ≤ 500 ms / ≤ 1,000 ms at 20k WAU |
| | App cold start (mid-range Android) | ≤ 2.5 s to interactive |
| | Attendance mark → local UI feedback | ≤ 50 ms |
| | Dashboard load (admin web) | ≤ 2 s on 4G |
| | Notification delivery p95 (push) | ≤ 30 s from event |
| | PEWS batch recompute | Completes overnight window ≤ 30 min for 20k students |
| **Availability** | Core services during school hours (06:00–20:00 IST) | 99.9% monthly |
| | Offline tolerance (mobile reads and queued writes) | Full core flows; no data loss |
| | Backup / recovery | Daily full + point-in-time; RPO ≤ 15 min; RTO ≤ 2 h |
| **Scale** | Target active users | 20,000 WAU (baseline capacity plan); architecture to 100,000 WAU |
| | Peak concurrency | 10,000 simultaneous requests |
| | Multi-branch org | 100 branches / org; 100k students / org |
| | Per-school dataset | 5,000 students, 200 teachers, 5 years of history |
| **Security** | Standards | OWASP ASVS L2 (server), MASVS (mobile); annual penetration test |
| | Encryption | TLS 1.2+ in transit; AES-256 at rest; secrets in managed store |
| | Tenant isolation | Automated cross-tenant tests on every API module; zero tolerance |
| | Child data | Guardian consent, minimum necessary access, staff access audited, no ad-tech use of student data |
| | Access control | RBAC + school/org scope; least privilege; session revocation |
| **Privacy & compliance** | India DPDP Act 2023 | Consent notice, purpose limitation, retention schedule, breach notification, data-principal rights |
| | Payments | PCI scope minimised via tokenised hosted gateway; no card data stored |
| | Messaging | DND/consent respected; WhatsApp template and opt-out rules |
| **Accessibility** | WCAG 2.2 AA; dynamic type; reduced motion; 44 pt targets; screen reader labels | Verified on core parent/teacher/admin flows |
| **Localisation** | English + Hindi at launch; extensible locale packs | No hardcoded UI strings on primary flows |
| **Quality** | Crash-free sessions ≥ 99.5%; sync success ≥ 99%; P0 test coverage on auth, tenancy, fees, attendance; migrations rehearsed on prod-sized data | CI gates enforced before release |

---

## 11. Conceptual Data Model

| Entity | Purpose | Key fields |
|---|---|---|
| **Organisation / School / Branch** | Multi-tenant hierarchy | `organization_id`, `school_id`, `branch_name`, `timezone`, `board`, `academic_year` |
| **User / RoleAssignment** | Staff, parents, alumni, super admin | `user_id`, `phone`, `email`, `role`, `school_id`, `org_role`, `status` |
| **Student / GuardianLink** | Child and consent-bound guardians | `student_id`, `school_id`, `class_id`, `guardian_id`, `relation`, `status`, `consent_at` |
| **Enrollment** | Student's enrolment history | `student_id`, `school_id`, `academic_year`, `class_section`, `status` (active/transferred/graduated) |
| **ClassSection / TimetablePeriod** | Academic structure | `class_id`, `section`, `teacher_id`, `subject`, `day`, `period`, `room` |
| **AttendanceRecord** | Daily/period attendance | `student_id`, `date`, `period`, `status`, `marked_by`, `source` (teacher/device/import), `sync_id` |
| **LeaveRequest** | Parent/staff leave | `requester_id`, `student_id`, `from`, `to`, `reason`, `status`, `decided_by` |
| **LessonPlan / Homework** | Teaching workflow | `class_id`, `subject`, `unit`, `due_at`, `assigned_by`, `attachments` |
| **Assessment / Mark** | Exams and grades | `assessment_id`, `student_id`, `score`, `max`, `published_at`, `entered_by` |
| **ReportCardDraft** | AI-assisted report card | `student_id`, `term`, `draft_body`, `evidence_refs[]`, `teacher_edits`, `approved_by`, `published_at` |
| **FeeStructure / Invoice / Payment** | Billing | `student_id`, `term`, `amount_due`, `discounts`, `paid`, `gateway_ref`, `receipt_id`, `status` |
| **MessageThread / Message** | Conversations | `thread_id`, `participants[]`, `school_id`, `read_by[]`, `attachments`, `moderation_flag` |
| **Notification / Preference / DeviceToken** | Communication spine | `user_id`, `category`, `title`, `deep_link`, `ref_type`, `ref_id`, `read_at`, `delivery_status`, `quiet_hours` |
| **Event / RSVP** | School events | `event_id`, `audience`, `start_at`, `rsvp`, `reminder_at` |
| **TransportRoute / BoardingEvent** | Transport | `route_id`, `stop_id`, `vehicle_id`, `student_id`, `boarded_at`, `lat/lng` |
| **PEWSRecord / Intervention** | Early warning | `student_id`, `risk_score`, `factors[]`, `intervention`, `owner`, `outcome`, `evaluated_at` |
| **AgentEvent / AgentAction / AuditLog** | Agentic OS control plane | `event_type`, `payload`, `condition_result`, `action`, `autonomy_level`, `approved_by`, `outcome`, `created_at` |

**Core relationships:** Organisation 1→N Schools; School 1→N Users, Students, Classes; Student N↔M Guardians through GuardianLink; Student 1→N Enrollments, AttendanceRecords, Invoices, PEWSRecords; every AgentAction references an AgentEvent and an AuditLog entry; every Notification references an optional destination through `deep_link` + `ref_type` + `ref_id`.

---

## 12. Experience and Design Standards

### 12.1 Emotional contract

| Role | Must feel | Design implication |
|---|---|---|
| **Parent** | Reassured, proud, connected | Warm tones, child-centric cards, gentle celebratory moments, plain language, no admin jargon |
| **Teacher** | Competent, clear, fast | Dense-but-calm layouts, one-thumb actions, offline states, minimal decoration, data-forward |
| **Administrator** | In control, informed, authoritative | Structured grids, strong hierarchy, command desk, drill-downs, exportable views |

### 12.2 The seven design principles

1. **Timeless elegance** - restraint over trends; generous whitespace; limited colour vocabulary.
2. **Confident restraint** - one dominant accent per portal; colour carries meaning, not decoration.
3. **Tactile precision** - press states, spring motion, haptics where appropriate; the UI has weight.
4. **Layered depth** - navy-tinted shadows, three elevation tiers; dark mode is its own atmosphere.
5. **Data as design** - tabular figures, clear metrics, animated chart reveals; a percentage is a visual artifact.
6. **Motion with purpose** - 200–400 ms springs; motion confirms, guides and celebrates; reduced-motion always respected.
7. **Accessible by default** - WCAG 2.2 AA, 44 pt targets, dynamic type, contrast-safe school branding.

### 12.3 Brand and system

- **Mark:** the *Setu* bridge - two pillars, an arc, three cables, a navy dot for the child at the centre.
- **Palette:** lavender plate `#E6E6FA`, violet accent `#6C5CE0` (gradient `#544AB8 → #6C5CE0 → #544AB8`), navy ink `#26234D`, wordmark ink `#1A1838`. School branding may theme accents, always contrast-checked.
- **Type:** Plus Jakarta Sans (ExtraBold display, regular UI).
- **System:** VTheme tokens only - never hardcode colours; 30 reusable V2 components; every screen has skeleton, error and empty states via `VStateHost`.
- **Rejected anti-patterns:** the ERP aesthetic, Material defaults, dashboard dumps, form mazes, toast floods, empty voids.
- **Voice:** warm, specific, human. "Riya reached school at 8:04." Not "Attendance record updated successfully."

### 12.4 Quality gates before release

- Design review against the emotional contract on every P0 journey.
- Accessibility pass on parent, teacher and admin core flows.
- Empty/error/offline states verified on real low-end Android hardware.
- Copy review: no jargon in parent-facing strings; Hindi parity spot-check.
- Notification audit: every message is actionable, respects preferences and lands on a working destination.

---

---

## 13. Packaging and Go-to-Market

> [!NOTE]
> Enroll+ is sold to schools through a quoted annual agreement, not a public per-seat checkout. The packaging below defines the planned offer shape and entitlement boundaries. Price bands, per-student minimums and messaging pass-through rates will be validated with design partners during the pilot and frozen before general availability. No school pays for access to its own exported data.

| Plan | Who it is for | Planned inclusions | Commercial shape |
|---|---|---|---|
| **Essentials** | A single school moving off registers and WhatsApp groups | Core student information, attendance, parent portal, notification spine, messaging, announcements, timetable, basic fee ledger and displays, admin web and all apps | Annual per-student licence, quoted per school |
| **Growth** | A school ready to run operations and insight | Everything in Essentials plus admissions CRM, exams and report cards, AI Report Card, AI Tutor, transport, library, health, ID cards, PEWS, Parent Pulse, branding kit and advanced analytics | Annual licence plus per-student band |
| **Autonomous** | Multi-branch groups and ambitious schools | Everything in Growth plus Agentic OS Phase 1, WhatsApp channel, organisation rollups and inherited branding, priority support and a named success manager | Annual group contract plus usage-based messaging credits |

**Go-to-market sequence**

1. **Pilot for one term:** 5 to 10 schools across three boards and at least two cities. Success is measured on WAF, attendance loop, fee collection, teacher time saved and support load.
2. **Reference motion:** publish two or three school stories with real, consented numbers. Principal-to-principal referral is the primary sales channel.
3. **Channel:** onboard through school groups, trusts and education consultants. A branch can start independently on Essentials and roll up to an organisation later without migration.
4. **Expansion:** land with Essentials, prove the daily loop for a term, upsell Growth, then Autonomous only when agents show measurable return.

**Packaging rules**

- No setup fee that blocks a pilot. Import and basic training are included in onboarding.
- Messaging pass-through costs are transparent and shown per school; AI usage is included in fair-use bands with a published ceiling.
- A school can export its data at any time. Export is never a paid feature.
- Plan entitlements are enforced by the server from a single entitlement catalogue. Marketing pages must not promise an entitlement that is not in that catalogue.
- Annual contracts respect the school's fee cycle; invoicing and renewal dates align with the academic year.

**Positioning**

Enroll+ is not the cheapest register app and not a heavy ERP. It is the only school platform where the parent, teacher and principal share one live record, one notification spine and one governed automation layer. The proof is a school running its morning from one screen and a parent acting on an update without calling the office.

---

## 14. Release Plan and Milestones

The first release train runs for 28 weeks from kickoff on 4 May 2026 to general availability in November 2026. Milestones are vertical slices across client, server and admin web, not a server-only build followed by a UI. Every iteration ends with a runnable loop in a pilot-like environment.

```mermaid
gantt
    title Enroll+ v1.0 delivery plan
    dateFormat  YYYY-MM-DD
    axisFormat  %d %b
    section Foundation
    M0 Kickoff and foundations                  :active, m0, 2026-05-04, 21d
    section Core daily loop
    M1 Identity, setup and attendance loop      :m1, after m0, 35d
    section Teaching and family
    M2 Teaching, assessment and parent actions  :m2, after m1, 35d
    section Operations
    M3 Fees, admissions and operations          :m3, after m2, 35d
    section Automation
    M4 Intelligence and Agentic OS Phase 1      :m4, after m3, 35d
    section Scale and launch
    M5 Multi-branch, localisation and hardening :m5, after m4, 28d
    M6 Pilot readout and GA                     :m6, after m5, 28d
```

| Milestone | Window | Scope focus | Exit criteria |
|---|---|---|---|
| **M0 - Foundations** | Weeks 1 to 3, 4 to 22 May 2026 | Repository, CI, server skeleton, database migration harness, auth and tenancy guards, Ktor client and Compose shell, design tokens, base navigation, telemetry contract | A seeded test school can sign in on Android and web; tenant-isolation test suite runs in CI; health and error envelopes defined |
| **M1 - Core school loop** | Weeks 4 to 8, 25 May to 26 June 2026 | School onboarding, people and class import, timetable import, attendance with offline outbox, leave, absence event and deep link, parent home, admin exception queue, branding basics | First full loop: teacher marks attendance offline, parent receives push and opens exact child/day, admin resolves exception; pilot rehearsal on one device fleet |
| **M2 - Teaching and family** | Weeks 9 to 13, 29 June to 31 July 2026 | Lesson plans, homework, gradebook, exams, report cards, announcements, messaging, PTM, events, calendar, AI Report Card and PEWS explainability, Parent Pulse | Two-week pilot with one partner school; teacher can run a week of classes and publish a report card through approval; PEWS intervention flow tested |
| **M3 - Operations and fees** | Weeks 14 to 18, 3 to 28 August 2026 | Fees ledger, gateway port and online payment, admissions CRM and auto-onboarding, transport core, library, health, ID cards, scholarships, alumni, exports | Fee ledger balances against receipts; admissions acceptance creates a student record; transport boarding event reaches parent; export reconciliation passes |
| **M4 - Intelligence and Agentic OS** | Weeks 19 to 23, 31 August to 25 September 2026 | AI Gateway hardening, AI Tutor, Agentic OS orchestrator, condition and action engine, autonomy policy, approval console, Phase 1 agents F1, F2, F7 and F10, WhatsApp integration | Phase 1 agents run in staging with seeded events; every action has audit records; approval console works; failure and kill-switch tests pass |
| **M5 - Scale and hardening** | Weeks 24 to 27, 28 September to 23 October 2026 | Multi-branch organisation, org branding inheritance, Hindi parity, accessibility, performance, DPDP workflows, DevTools, backup and restore drill, security review | Multi-branch pilot rollup works; core journeys pass accessibility audit; p95 targets met at 2x pilot load; restore drill and incident runbook signed off |
| **M6 - Pilot readout and GA** | Weeks 28 to 31, 26 October to 20 November 2026 | Pilot measurement, defect burn-down, pricing validation, case studies, support playbooks, release candidate | 20 active schools; target metrics in §4 met or explicitly waived in the decision log; zero open P0 security defects; GA sign-off by owner |

**Team assumption**

A small cross-functional team: two to three engineers across server and Compose, one product and design lead, one QA and automation engineer, with part-time data and AI support. If capacity is tighter, protect M0 to M2 and slip P1 scope to v1.1 rather than eroding the daily loop. If capacity is larger, do not add module count ahead of pilot depth; accelerate pilot recruitment and automation evaluation instead.

**Release gates**

- **Alpha:** M1 exit. Internal only. One seeded school, core attendance loop on real devices.
- **Private beta:** M2 exit. One to three partner schools. Daily use for at least two weeks.
- **Pilot:** M3 exit. 5 to 10 schools. Billing and support processes exercised.
- **Release candidate:** M5 exit. Feature freeze, security and accessibility sign-off, migration rehearsal on production-sized data.
- **General availability:** M6 exit. 20 active schools and all P0 requirements accepted.

---

## 15. Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Tenant data leak** across schools | Low | Critical | JWT-derived tenant, guard rail tests per module, code review checklist, automated cross-tenant integration suite, audit logs, pen test. |
| **WhatsApp template rejection or cost overrun** | High | Medium | Start with push + SMS fallback; pre-approve templates; per-school budget caps; channel analytics; never make WhatsApp the only path. |
| **Teacher adoption stalls** | Medium | High | Sub-minute attendance, offline mode, import existing data, on-site/short video training, teacher champions, measure time saved and publish it. |
| **Notification fatigue / parent muting** | Medium | High | Actionable-only defaults, categories, quiet hours, digesting, per-school limits; measure tap-through and opt-out; never use push for marketing. |
| **AI error erodes trust** (wrong report-card comment, wrong risk flag, bad agent reply) | Medium | High | Human approval by default, evidence-linked drafts, eval sets, confidence thresholds, easy correction loop, transparent audit trail. |
| **DPDP / child-data compliance gap** | Medium | High | Privacy-by-design review before any new data use; consent registry; data minimisation; retention; legal counsel; breach playbook; vendor DPAs. |
| **Offline sync conflicts or duplicate records** | Medium | Medium | Idempotency keys, server-authoritative merge, conflict UI for marks, outbox telemetry, chaos tests on flaky networks. |
| **Feature sprawl dilutes quality** | High | Medium | This PRD's P0 gates; "one loop at a time" delivery; every feature needs an owner metric and a working empty/error/offline state. |
| **Low-end devices and poor networks** | High | Medium | Performance budgets on mid-range Android; image/media discipline; offline-first; test matrix with real budget devices; Wasm/Web fallback. |
| **Multi-branch complexity breaks isolation** | Medium | High | Org-scope guards and tests, branch-scoped roles, phased rollout (backend-ready → org surfaces → pilot). |
| **Free-tier infrastructure limits at scale** | Medium | Medium | Usage alerts, cost model per school, cache/CDN, query tuning, scale plan with paid tier triggers and budgets. |
| **Long school sales cycles** | High | High | One-day onboarding, one-term pilot, reference stories, transparent pricing, low switching cost via data import/export. |

---

## 16. Open Questions and Decision Log

### Open questions

| # | Question | Owner | Needed by |
|---|---|---|---|
| Q1 | Which payment provider launches first, Razorpay or Cashfree, or both behind one payment port? | Abuzar with Finance | M3 |
| Q2 | Which WhatsApp business service provider is selected, and what is the per-school messaging credit model? | Abuzar with Finance | M4 |
| Q3 | What is the default autonomy level for attendance reconciliation at launch: draft and approve, or auto within a school-defined policy? | Abuzar with Security | M4 |
| Q4 | Which retention periods apply to student records, messages and AI drafts, and how is deletion handled after graduation? | Abuzar with Legal | M0 |
| Q5 | Is Hindi the only launch locale beyond English, or is one regional language added per pilot cluster? | Abuzar | M5 |
| Q6 | Do state-board compliance exports ship in v1.0 or after general availability? | Abuzar with Sales | M3 |
| Q7 | When two teachers edit marks offline, does the server win, last write win, or does the teacher get a conflict screen? | Abuzar with Engineering | M2 |
| Q8 | What are the final per-student price bands for Essentials, Growth and Autonomous, and who signs on behalf of a trust? | Abuzar | M6 |
| Q9 | Should the first release support one payment currency only, or enable multi-currency for international schools? | Abuzar | M3 |
| Q10 | Which pilot school becomes the design partner for the accessibility and low-end device test matrix? | Abuzar | M2 |

### Decision log

| Date | Decision | Rationale |
|---|---|---|
| 2026-04-06 | Define Enroll+ as a relationship engine and school operating system, not a register app or ERP skin | Differentiation is the connected loop between school and home |
| 2026-04-08 | Build one Kotlin Multiplatform client for parent, teacher and school admin, with Next.js for admin web and marketing | One design system and one domain model across roles; web admin where keyboard and large tables matter |
| 2026-04-10 | Derive `school_id` only from the JWT and enforce it at the repository boundary | Cross-tenant leakage is the highest severity product failure |
| 2026-04-14 | Route every notification through `Notify` with a mandatory deep-link contract | Parents should never land on a generic inbox when they tap an update |
| 2026-04-17 | Use a Ktor modular monolith with Exposed and Flyway on PostgreSQL | Small team, strong transaction boundaries, one deploy unit and a clear path to extract modules later |
| 2026-04-20 | Offline attendance, marks and messages are P0, not a later enhancement | The classroom cannot wait for a network connection |
| 2026-04-22 | Human approval is the default for consequential AI and agent actions | Trust is the adoption bottleneck; reversible automation can expand once outcomes prove safe |
| 2026-04-24 | Phase 1 Agentic OS scope is the orchestrator, WhatsApp, attendance reconciliation, admission onboarding, fee recovery and UPI collection | These four agents remove the most visible manual follow-up and share one event and approval spine |
| 2026-04-27 | Ship English and Hindi at launch and design locale packs from the start | Parent comprehension is part of the core loop, not a nice-to-have |
| 2026-04-29 | Price per school by quote and validate bands in pilot before publishing a price list | Onboarding and messaging costs vary widely across school types and regions |
| 2026-04-30 | Freeze this PRD as the v1.0 baseline | The team needs a stable product contract before kickoff on 4 May 2026 |

---

## 17. Appendices

### Appendix A - Glossary

| Term | Definition |
|---|---|
| **WAF** | Weekly Active Families: families with at least one meaningful parent action in a week |
| **Notify spine** | The single server write path for notifications, preferences, delivery and push bridging |
| **PEWS** | Predictive Early Warning System: explainable early risk detection with intervention tracking |
| **PTM** | Parent-Teacher Meeting |
| **SIS** | Student Information System |
| **Agentic OS** | Event-driven agent layer that observes school events, evaluates conditions, proposes or performs actions, and audits outcomes |
| **Autonomy level** | Policy defining whether an agent suggests, drafts for approval, or acts automatically within guardrails |
| **VTheme** | The Enroll+ design token system for colour, typography, spacing and motion |
| **Setu** | The bridge mark of Enroll+, connecting school and home around the child |
| **DPDP** | India's Digital Personal Data Protection Act, 2023 |
| **Outbox** | A durable local queue of offline writes that syncs idempotently when connectivity returns |
| **Deep link** | A role-aware destination contract carried by every notification, made of `deep_link`, `ref_type` and `ref_id` |

### Appendix B - Reference documents

All companion documents are planned to live in the repository from kickoff and evolve with this PRD.

- `AGENTS.md` - application architecture, modules, technology stack and navigation map.
- `docs/ECOSYSTEM_MAP.md` - feature verticals, route inventory, events, surfaces, deep links and integration map.
- `PRODUCT_DESIGN_SPEC_V2.md` - design foundation, components and screen specifications.
- `docs/AGENTIC_OS_FEATURE_PLAN.md` - Agentic OS orchestrator, 25-feature catalogue and data flow.
- `ENROLLPLUS_SCREEN_ARCHITECTURE_FINAL.md` - portal navigation and overlay map.
- `GAMIFICATION_SYSTEM_SPEC.md` - XP, badges, levels and streak rules.
- `OFFLINE_MODE_PLAN.md` - cache, outbox, conflict and sync design.
- `EXAM_ECOSYSTEM_PLAN.md` - exams, gradebook, results and report cards.
- `EXPORT_SYSTEM_PLAN.md` - PDF, CSV and board brief specifications.
- `docs/NOTIFICATION_SYSTEM_SPEC.md` - notification categories, preferences and delivery rules.
- `docs/ANALYTICS_INVENTORY.md` - event taxonomy and analytics instrumentation plan.

### Appendix C - Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Product owner and author | Abuzar (MD ABUZAR SALIM) | Approved | 1 May 2026 |
| Reviewer and approver | Abuzar (MD ABUZAR SALIM) | Approved | 1 May 2026 |

This baseline is approved for build on 1 May 2026. It supersedes all prior product notes and establishes the scope contract for the v1.0 release train.

---

<div align="center">
<sub>Enroll+ (Vidya Prayag) PRD v1.0 - Approved for build - 1 May 2026 - littlebridge</sub>
</div>
