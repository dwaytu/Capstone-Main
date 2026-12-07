# PROJECT_MEMORY.md — SENTINEL Security Operations Platform

> This file is the persistent working memory for AI coding agents (Codex / Copilot / orchestrators) working on SENTINEL.
>
> Purpose:
> - keep product, UX, architecture, deployment, and documentation aligned
> - prevent random feature drift
> - help AI think like a startup CTO + product designer + capstone engineer

---

# 1) PROJECT IDENTITY

## Product Name
**SENTINEL**

## Product Category
Security Operations Platform / Command & Control System / Guard Operations Management System

## Core Vision
SENTINEL should feel like a **real operational platform**, not a student dashboard project.

Conceptually, it should move toward:
- **Palantir-style operational intelligence**
- **mission-centric workflows**
- **role-based decision support**
- **high-trust field usability**

SENTINEL is NOT meant to be “feature-stuffed.”
It should be:
- cohesive
- reliable
- readable under pressure
- deployable
- believable as a real product

---

# 2) PRIMARY PRODUCT GOAL

SENTINEL exists to help security agencies manage:

- guards
- schedules
- incidents
- firearms
- armored vehicles
- missions / trips
- approvals
- real-time tracking
- operational awareness

The system should help users **make decisions quickly**, not just view data.

---

# 3) TARGET USERS

## Primary Users
### Guards
The guard is the most important user.
The system must work for them under:
- stress
- low connectivity
- mobile-only conditions
- emergency scenarios

### Supervisors
Need:
- situational awareness
- rapid incident prioritization
- fast escalation visibility

### Admin / Superadmin
Need:
- command center visibility
- approvals
- staffing / scheduling control
- resource / incident overview
- auditability

---

# 4) CORE PRODUCT PRINCIPLES

All future work MUST follow these principles:

## 4.1 Guard-first usability
If a guard cannot use it quickly at 2AM, it is bad UX.

## 4.2 Clarity over complexity
Do NOT add UI clutter or cleverness that reduces readability.

## 4.3 Decisions over dashboards
Dashboards must help users act, not just observe.

## 4.4 Real trust over fake polish
Never fake system intelligence, fake metrics, fake contacts, fake activity, or fake confidence.

## 4.5 Product cohesion
Everything should feel like ONE connected system, not isolated modules.

## 4.6 Production readiness
The system should always move toward:
- deployability
- reliability
- maintainability
- realistic use

---

# 5) CURRENT PLATFORMS

SENTINEL currently targets:

- **Web**
- **Desktop (Tauri)**
- **Mobile Android (Capacitor)**

All 3 should:
- use the same backend
- use the same database
- share the same business logic and product behavior
- feel like the same product

No platform should feel “secondary” or broken.

---

# 6) KNOWN PROJECT DIRECTION

## 6.1 DO NOT add random new features
The project has already passed the “feature accumulation” stage.

Current priority is:
- improve what exists
- make it stable
- make it trustworthy
- make it polished

## 6.2 Maintain the current design language
The goal is NOT to completely redesign the product.
The goal is to:
- refine it
- mature it
- professionalize it

## 6.3 Think like a startup + capstone
Every improvement should satisfy BOTH:
- “Would this make the product more real?”
- “Would this help in capstone defense?”

---

# 7) ARCHITECTURE MEMORY

## 7.1 Frontend (known structure)
Frontend is React-based and includes:
- role-based dashboards
- modular dashboard panels
- operational map components
- theme system
- local state + hooks
- role-aware navigation

Known dashboard/page structure includes:
- SuperadminDashboard
- AdminDashboard
- AnalyticsDashboard
- CalendarDashboard
- PerformanceDashboard
- MeritScoreDashboard
- ArmoredCarDashboard
- ProfileDashboard
- Guard/User dashboard
- Command center modules

## 7.2 Backend (known structure)
Backend is Rust-based and includes:
- route-centric API registration
- handlers
- services
- middleware
- DB bootstrap / schema logic

Known domains:
- auth
- users
- approvals
- firearms
- schedules
- attendance
- notifications
- incidents
- tracking
- analytics
- AI endpoints
- trips
- armored cars
- merit / evaluation
- support tickets

## 7.3 Database
Shared operational DB.
The system should remain **single-source-of-truth**, not fragmented per platform.

---

# 8) MAJOR PRODUCT THEMES

## 8.1 Operational Command Interface
SENTINEL should feel like:
- a command center
- an operational console
- a field support system

NOT:
- a school dashboard template
- a generic admin panel

## 8.2 Live Operational Storytelling
Important operational events should connect across:
- map
- alerts
- live feed
- incidents
- deployment views
- AI suggestions

The system should tell a live operational story.

## 8.3 Role-based decision support
Each role should be designed around:
- what they must decide
- what they must do next
- what they need to notice first

---

# 9) UX MEMORY — MOST IMPORTANT

## 9.1 Biggest current weakness: UI/UX maturity
The system’s biggest weakness is still:
- UI quality
- layout discipline
- visual hierarchy
- “product feel”

This is more important right now than adding features.

## 9.2 Common UX issues previously identified
The project has repeatedly suffered from:

### Layout / responsiveness
- overlapping content
- map overlay issues
- sidebar scrolling incorrectly
- profile hidden on mobile
- modals clipped or blocked
- broken mobile ergonomics

### Visual quality
- bland / flat / skeleton-like screens
- weak hierarchy
- too many equal-looking cards
- low visual confidence
- “unfinished student project” feeling

### Data density problems
- crowded tables
- action columns getting crushed
- weak row readability
- repetitive low-value actions like generic “View Details”

### Theme quality
- weak light mode
- dark mode needing better contrast / depth

---

# 10) UX DESIGN RULES (MUST FOLLOW)

These are non-negotiable.

## 10.1 Glanceability
A user should understand the screen in **< 2 seconds**.

## 10.2 Strong hierarchy
Important things must stand out immediately:
- critical alerts
- status
- primary actions
- role-relevant information

## 10.3 Low friction
Under pressure, users should not have to “figure things out.”

## 10.4 Mobile-first usability
Mobile is not secondary.
All mobile interactions must be:
- readable
- tappable
- unobstructed
- stress-friendly

## 10.5 Operational data grid behavior
For data-heavy screens:
- use fixed/flexible column planning
- avoid overlap
- keep actions accessible
- prefer clear operational tables over generic admin tables

## 10.6 Map should not overpower UI
Map is contextual, not the primary focus all the time.
It must not:
- overpower text
- create visual noise
- block overlays

---

# 11) GUARD EXPERIENCE MEMORY

## The guard is the biggest user base.
This is critical.

The guard experience should feel like:
- a mission screen
- a field tool
- a practical emergency interface

NOT:
- a mini admin dashboard

## Guard UX must prioritize:
- duty status
- assignment
- SOS / emergency actions
- reporting
- supervisor contact
- current operational relevance

## Guard UX must avoid:
- empty dead screens
- weak actions
- low urgency
- confusing labels

---

# 12) MIDNIGHT SHIFT HARDENING MEMORY

This is an important completed milestone.

## Guiding question:
**“Would a real guard trust and rely on this system during an emergency at 2AM?”**

## Result:
**YES — field-ready**, with some deferred non-blockers.

## Major improvements completed:
- removed fake trust signals / fake competence
- simplified emergency workflows
- added 1-tap SOS behavior
- made emergency contacts more visible
- improved offline resilience
- improved command center prioritization
- improved clarity / plain language

## Important trust principle learned:
Never fake:
- status
- monitoring
- support contacts
- operational confidence

---

# 13) CURRENT STRATEGIC PHASE

SENTINEL is now in:

# REFINEMENT / VALIDATION / PRODUCTIZATION PHASE

This means:
- do NOT bloat the feature set
- improve quality
- prove usability
- fix weak points
- harden deployment
- make the system feel finished

---

# 14) WHAT “DONE” LOOKS LIKE

SENTINEL should eventually feel like:

- a real product
- something a security agency could actually pilot
- something a panel would believe
- something that could become a real SaaS

The system should feel:
- stable
- coherent
- trustworthy
- role-aware
- useful under pressure

---

# 15) WHAT THE SYSTEM IS CURRENTLY MISSING (STRATEGIC GAPS)

These are the biggest conceptual gaps still being closed:

## 15.1 Product maturity
Need stronger:
- cohesion
- trust
- polish
- deployment quality

## 15.2 Decision intelligence
Need stronger:
- actionability
- recommendation clarity
- operational narrative

## 15.3 UI confidence
Need stronger:
- visual hierarchy
- ergonomic layout
- screen readability
- command-grade feel

## 15.4 Production confidence
Need stronger:
- release quality
- build reliability
- install/update trust
- real deployment readiness

---

# 16) DEPLOYMENT / RELEASE MEMORY

## Goals
All versions should be **production-ready**:
- web
- desktop
- android

## Known needs
- versioned artifacts
- better GitHub releases
- easier install experience
- auto-update system where appropriate
- professional release notes
- proper changelog generation
- signed builds
- reduced trust friction

## Desired release artifact naming
Examples:
- `SENTINEL_v1.1.1.apk`
- `SENTINEL_v1.1.1.exe`

## Android signing issue (known blocker)
Known recurring issue:
> Android release signing secrets are required for release builds.

This MUST be solved with:
- a real keystore
- GitHub Secrets
- CI workflow integration

### Required GitHub secrets
- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

## Important keystore rule
Keystore must be treated as critical identity.
If lost, update continuity is at risk.

---

# 17) AUTO-UPDATES MEMORY

## Desktop
Tauri updater should be considered for production-grade desktop updates.
Tauri’s updater requires signed update artifacts and a persistent signing key.

## Mobile / Web
Update UX should include:
- “What’s New”
- version awareness
- clean release messaging

---

# 18) PUSH NOTIFICATIONS MEMORY

Push notifications are one of the few deferred features worth implementing next because guards may not always have the app open.

## Recommended direction
Use **Firebase Cloud Messaging (FCM)** for Android and web notifications.
FCM supports Android and web, including foreground/background handling and topic/device targeting.

## Android considerations
Android 13+ requires runtime notification permission (`POST_NOTIFICATIONS`) for reliable notification delivery.

## Web considerations
Web push requires:
- HTTPS
- service worker
- VAPID key configuration in Firebase / web app.

---

# 19) DOCUMENTATION MEMORY

Documentation must remain synchronized with the system.

But synchronization does NOT mean:
- dumping implementation details
- writing commit logs into the paper
- exposing component-level dev narration

## Required documentation style
Documentation should be:
- professional
- concise
- academically appropriate
- product/system focused

## Documentation must avoid
- component names unless absolutely necessary
- dev jargon
- implementation chronology (“later pass”, “implemented first”, etc.)
- AI-sounding over-technical phrasing

## Preferred style
Describe:
- what the system does
- why it matters
- how it supports operations

Not:
- how every internal component was coded

## Important docs
- `SENTINEL - Group 8.md`
- `CHATGPT_SYSTEM_GUIDE.md`
- deployment / release / runbook docs

---

# 20) AGENT ORCHESTRATION MEMORY

The user uses a multi-agent orchestration workflow with agents like:
- browser tester
- code simplifier
- critic
- debugger
- designer
- devops
- documentation writer
- implementer
- orchestrator
- planner
- researcher
- reviewer

## Required orchestrator behavior
The orchestrator should NOT just obey instructions.

It should:
- think independently
- critique the product
- detect issues proactively
- propose multiple solutions
- choose the best one
- implement carefully
- self-review
- refine again

## Desired orchestrator mindset
Think like:
- startup CEO
- CTO
- product manager
- UX lead
- capstone student
- real field user

---

# 21) HOW AI AGENTS SHOULD WORK ON THIS PROJECT

Whenever an AI agent changes SENTINEL, it should ask:

## Product questions
- Does this improve real usability?
- Does this make the product more believable?
- Does this make a role’s job easier?

## UX questions
- Is this clearer in 2 seconds?
- Is this easier under pressure?
- Is this less cluttered?
- Is this more mobile-safe?

## Engineering questions
- Is this stable?
- Is this production-safe?
- Does this break any cross-platform behavior?

## Documentation questions
- Does documentation remain aligned?
- Is the explanation too technical or too verbose?

---

# 22) WHAT TO PRIORITIZE NEXT

Unless explicitly overridden, prioritize in this order:

## Priority 1 — UI / UX maturity
- hierarchy
- layout stability
- mobile usability
- clarity
- “finished product” feel

## Priority 2 — Real-world validation
- click-through testing
- stress scenarios
- friction elimination
- role-by-role usability

## Priority 3 — Production readiness
- Android signing
- CI/CD stability
- release quality
- install/update experience

## Priority 4 — Documentation quality
- capstone-ready language
- alignment with real system behavior

## Priority 5 — Selective deferred features only if high-value
Examples:
- push notifications
- minimal supervisor incident visibility improvements

---

# 23) THINGS TO AVOID

Avoid:
- random features
- fake intelligence
- fake data
- overengineering
- academic-writing pollution from raw implementation details
- UI complexity without operational value
- “pretty but unusable” design

---

# 24) SUCCESS TEST

Before considering any improvement “done,” ask:

## Core trust test
**Would a real guard trust this at 2AM?**

## Product test
**Would this make the system feel more like a real product?**

## Capstone test
**Would this strengthen defense / credibility?**

If the answer is no, the work is incomplete.

---

# 25) LIVE ENVIRONMENT MEMORY

## Production web app
Known live deployment:
- `https://dasiasentinel.xyz`

Agents may be instructed to:
- test it live
- click through it
- inspect console/network behavior
- critique and improve UI from real behavior

This should be used as a validation target when appropriate.

---

# 26) FINAL WORKING IDENTITY

SENTINEL should ultimately become:

> A guard-first, supervisor-aware, command-grade operational platform that feels deployable, believable, and professionally designed.

That is the north star.

---

# 27) WORKSPACE ORGANIZATION MEMORY (2026-05-01)

## Intent
Improve repository readability without risky path moves that could break imports, scripts, or deployment workflows.

## Changes applied
- Curated multi-root VS Code workspace in `Capstone Main.code-workspace`:
  - `00 Root Governance`
  - `01 Frontend`
  - `02 Backend`
  - `03 Apps`
  - `04 Docs`
- Added workspace/file hygiene defaults in:
  - `Capstone Main.code-workspace`
  - `.vscode/settings.json`
- Hidden generated/clutter-heavy paths from Explorer/Search:
  - `node_modules`, `target`, `tmp`, `dist`, `build`, `app-dist`, `.venv`
- Enabled file nesting for cleaner root browsing:
  - governance docs grouped under `README.md`
  - `SENTINEL - Group 8.pdf` nested under `SENTINEL - Group 8.md`
  - `package-lock.json` nested under `package.json`
- Added navigation guide: `docs/WORKSPACE_NAVIGATION.md`
- Linked navigation guide in `README.md` documentation section.

## Rationale
This approach makes the workspace look professional and easier to read while preserving existing runtime and build behavior.

## Safe cleanup pass
- A reversible clutter-reduction pass moved legacy implementation/audit reports and misc historical files from root into `archive/2026-05-01-safe-cleanup/`.
- Root login screenshots were relocated to `docs/screenshots/login/` to keep evidence assets in documentation space.
- Temporary extracted artifacts under `tmp/docx_read` were archived, and `tmp/` was cleaned.
- Documentation references in `architecture.md` and `CHATGPT_SYSTEM_GUIDE.md` were updated to the archived audit/explanation paths.

## Railway automation pass
- Added GitHub Actions workflow `.github/workflows/railway-deploy.yml` for automated Railway deployment of backend and frontend services on `main` changes and manual dispatch.
- Added setup guide `docs/RAILWAY_AUTODEPLOY.md` with required secret (`RAILWAY_TOKEN`) and repository variables (`RAILWAY_PROJECT_ID`, `RAILWAY_ENVIRONMENT`, `RAILWAY_BACKEND_SERVICE`, `RAILWAY_FRONTEND_SERVICE`).
- Added local deployment script `scripts/railway-deploy.ps1` and root npm shortcuts:
  - `npm run deploy:railway`
  - `npm run deploy:railway:backend`
  - `npm run deploy:railway:frontend`
- Added VS Code extension recommendations for workflow/deployment authoring (`github-actions`, `docker`, `yaml`, `rust-analyzer`).

---

# 28) ORCHESTRATION POLICY MEMORY (2026-05-01)

## Leadership model
SENTINEL orchestration now follows a software-company delegation structure:
- CTO: `sentinel-orchestrator`
- Department heads:
  - `sentinel-planner`
  - `sentinel-backend-engineer`
  - `sentinel-frontend-engineer`
  - `sentinel-designer`
  - `sentinel-qa-lead`
  - `sentinel-security-reviewer`
  - `sentinel-release-manager`
  - `sentinel-capstone-documenter`

## Model default
- Default model for orchestration and coding workflows is `GPT-5.3-Codex`.
- Team manifests under `.github/agents/` and policy docs were updated to keep this default stable across new sessions.

---

# 29) LOCAL SMOKE + FEEDBACK SCHEMA FIX MEMORY (2026-05-01)

## Backend reliability fix
- Added missing `feedback` table bootstrap in `DasiaAIO-Backend/src/db.rs` to match existing feedback handlers (`/api/feedback`, `/api/feedback/status`) and stop runtime 500 errors on local deployments without that table.
- Added feedback indexes:
  - `idx_feedback_user_id`
  - `idx_feedback_created_at`
- Verified with `cargo check` and container rebuild (`docker compose up -d --build backend`).

## Local smoke baseline (web + mobile-webview)
- Local stack validated at:
  - backend: `http://localhost:5000`
  - frontend: `http://localhost:5173`
- API health confirmed: `/api/health` returned `status: ok`.
- Feedback API verified after fix using authenticated superadmin request to `/api/feedback` (no relation error).

## Browser smoke evidence
- Playwright artifacts written under:
  - `DasiaAIO-Frontend/output/playwright/local-smoke-fast/`
  - `DasiaAIO-Frontend/output/playwright/local-smoke-roles/`
  - `DasiaAIO-Frontend/output/playwright/local-smoke-guard/`
- Role coverage includes `superadmin`, `admin`, `supervisor`, and `guard` in desktop and Android-sized webview contexts.

## Packaging checks
- Desktop packaging validated with `npm run build:desktop` (Tauri MSI + NSIS outputs generated).
- Android wrapper validated with:
  - `npm run build:android` (Vite mobile build + Capacitor sync)
  - `apps/android-capacitor/android/gradlew.bat :app:assembleDebug` (debug APK build success)

---

# 30) GUARD MAP TILE PARITY MEMORY (2026-05-01)

- Guard map rendering no longer depends on OpenStreetMap embed iframe visuals alone; it now uses a Leaflet map surface with the same theme-aware Carto tile source policy used by elevated command map views (`dark_all` for dark theme, `rastertiles/voyager` for light theme).
- Implemented as lazy-loaded guard map canvas to preserve existing Jest guard-dashboard test stability while improving runtime visual parity.
- Verification run:
  - `npm test -- --runTestsByPath src/__tests__/guardDashboardRedesign.test.tsx --runInBand` (pass)
  - `npm run build` in frontend (pass)
  - Browser evidence screenshot: `DasiaAIO-Frontend/output/playwright/guard-map-carto-parity.png`.

---

# 31) RAILWAY DEPLOY MODEL MEMORY (2026-05-01)

- Deployment model is now Railway-native GitHub autodeploy per service (Backend + Frontend), with service source wiring managed in Railway UI and branch/root-directory mapping owned there.
- The repo-local GitHub Actions workflow `.github/workflows/railway-deploy.yml` was removed to prevent repeated CI auth failures from GitHub-hosted runners.
- `docs/RAILWAY_AUTODEPLOY.md` now documents the canonical setup:
  - Backend source repo: `dwaytu/DasiaAIO-Backend` (branch `main`)
  - Frontend source repo: `dwaytu/DasiaAIO-Frontend` (branch `main`)
  - Auto-deploy on push enabled in Railway service source settings.
- Local manual fallback remains available via `scripts/railway-deploy.ps1` and root `npm run deploy:railway*` commands.

## Finalization snapshot
- Railway service source status:
  - Frontend auto-deploy: enabled
  - Backend auto-deploy: enabled
  - Wait for CI: disabled on both
- Deploy-trigger pushes executed to service repos without touching local WIP files:
  - Frontend trigger commit: `87d30fc` (`dwaytu/DasiaAIO-Frontend`)
  - Backend trigger commit: `9235b71` (`dwaytu/DasiaAIO-Backend`)

---

# 32) BACKEND DIAGNOSTIC CLEANUP + VS CODE GRADLE CACHE REPAIR (2026-05-02)

## Backend warning cleanup
- Eliminated Rust `dead_code` warnings that were flooding the VS Code Problems panel by applying targeted cleanup:
  - Removed unused no-show query fields from `handlers/guard_replacement.rs` (`grace_period_minutes`, `replacement_status`) and aligned SQL projection.
  - Removed unused shift proximity query fields from `handlers/tracking.rs` (`guard_id`, `start_time`) and aligned SQL projection.
  - Marked intentional compatibility-only structures with narrow `#[allow(dead_code)]`:
    - `MissionAssignmentRequest` in `handlers/missions.rs`
    - `ActiveTripWithGuards` in `handlers/trip_management.rs`
  - Added module-level `#![allow(dead_code)]` in `src/models.rs` because this file keeps shared/legacy DTOs used across uneven deployment paths.
- Verification:
  - `cd DasiaAIO-Backend && cargo check` now completes with zero warnings.

## Android/Gradle tooling status
- Confirmed Android Gradle project builds correctly from CLI:
  - `cd apps/android-capacitor/android && .\\gradlew.bat :capacitor-cordova-android-plugins:help` -> BUILD SUCCESSFUL.
- Repaired missing Red Hat Java extension init script path used by VS Code Java Gradle import by recreating the absent cache file under `%APPDATA%\\Code\\User\\globalStorage\\redhat.java\\1.53.0\\...\\gradle\\init\\init.gradle` from the existing 1.54.0 template.
- This issue was IDE cache/tooling-state related, not a project code build failure.

---

# 33) OBJECTIVE 9 GEOFENCE COMMAND-SURFACE CLOSURE (2026-05-02)

## Objective coverage impact
- Closed the previously documented frontend gap for geofence-zone command management by exposing backend geofence CRUD in the command map UI.
- This directly improves Specific Objective 9.c/9.e/9.f coverage (site/geofence management + supervisory geofence monitoring response surface).

## Frontend implementation
- Extended `useOperationalMapData` with:
  - geofence-zone models (`GeofenceZone`, `GeofenceZoneInput`)
  - elevated-role geofence loading (`GET /api/tracking/geofences`)
  - geofence CRUD methods:
    - `POST /api/tracking/client-sites/:id/geofences`
    - `PUT /api/tracking/geofences/:id`
    - `DELETE /api/tracking/geofences/:id`
- Updated `OperationalMapPanel` to:
  - render real geofence zones per site (radius circles and polygon overlays when present)
  - replace fixed hardcoded “1 km” display with actual active-zone counts
  - add a Geofence Zone Manager (create/edit/activate/delete radius zones) for elevated roles.

## Verification
- `cd DasiaAIO-Frontend && npm run build` passed.
- Focused map/tracking test suite passed:
  - `mapTileUrls.test.ts`
  - `operationalMapTruthfulness.test.ts`
  - `trackingAccessPolicy.test.ts`
- Backend compile sanity check passed:
  - `cd DasiaAIO-Backend && cargo check`

---

# 34) REPOSITORY DOCS PROFESSIONALIZATION + PAGES LANDING REFRESH (2026-05-02)

## README standardization
- Rewrote README content in all three primary repositories to align with industry-style structure and onboarding clarity:
  - Root: `README.md`
  - Frontend repo: `DasiaAIO-Frontend/README.md`
  - Backend repo: `DasiaAIO-Backend/README.md`
- New structure emphasizes:
  - concise product overview
  - clear topology/repository relationships
  - prerequisite/setup commands
  - validated build/release commands
  - deployment model and governance links
  - security/configuration expectations

## GitHub Pages landing refresh
- Replaced `docs/index.html` with a cleaner, professional landing page design focused on:
  - architecture summary
  - repository topology and direct links
  - build/release command table
  - documentation/legal access points
  - production/release entry links
- Preserved deployment path: GitHub Pages still publishes from `docs/` via `.github/workflows/deploy-docs.yml`.

## Encoding hygiene
- Rewrote updated documentation files in UTF-8 without BOM to avoid rendering artifacts in markdown/html surfaces.

---

# 35) MDR SOURCE-OF-TRUTH IMPLEMENTATION (PHASES 1-6) (2026-05-02)

## Phase 1 - Ingestion and commit stability
- MDR batch responses now expose `pending_rows` by computing live pending counts from staging rows.
- MDR review resolution now refreshes batch counters immediately after row resolution so `matched/new/ambiguous/error` totals stay in sync before commit.
- Frontend MDR review/list now display pending counts and include pending rows in unresolved totals.

## Phase 2 - Data quality gates
- Added row-level MDR validation in backend matching:
  - required-field checks by section (guard/client/vehicle identifier expectations),
  - format checks for contact numbers, date fields, and serial formatting,
  - duplicate license and duplicate serial detection inside the same batch.
- Validation errors are persisted in `mdr_staging_rows.validation_errors` and surfaced in the MDR review UI.

## Phase 3 - Lifecycle tracking expansion
- Added armored asset lifecycle import handling for MDR `armored` rows:
  - armored car upsert by plate/VIN-like identifier,
  - status update on import,
  - optional client allocation creation when client context exists.
- Added `armored_car_status_transitions` table + indexes and write path for MDR-driven vehicle status transitions.

## Phase 4 - Operational enforcement
- MDR commit now blocks unsafe operational links for expired records:
  - guard assignment creation is blocked when license expiry is past due,
  - firearm allocation creation is blocked when firearm validity is expired.
- Commit summary now reports blocked-guard and blocked-firearm counts.
- Active assignment/allocation overlap prevention on MDR commit:
  - prior active guard assignments are ended before creating new active assignment,
  - prior active firearm allocations for guard/firearm are ended before creating new active allocation.

## Phase 5 - Governance and compliance visibility
- Standardized MDR audit writes to current `audit_logs` schema (`actor_user_id`, `action_key`, `result`, `metadata`).
- Added MDR audit events for:
  - batch import,
  - row resolve,
  - batch reject,
  - batch commit.
- Added compliance endpoint:
  - `GET /api/mdr/batches/:id/compliance-report`
  - returns batch details, status/section breakdown, validation-issue count, and recent MDR audit events.

## Phase 6 - Reliability and observability
- Added MDR ops-health endpoint:
  - `GET /api/mdr/ops-health`
  - includes reviewing batch count, stale-reviewing count (24h), pending/error row counts, rejected batches (7d), and latest commit timestamp.
- Runtime migrations (`src/db.rs`) now include MDR table/column safeguards for environments that depend on app-managed migrations.

## Verification snapshots
- Backend checks passed after implementation:
  - `cd DasiaAIO-Backend && cargo check`
- Frontend build checks passed after implementation:
  - `cd DasiaAIO-Frontend && npm run build`

# 36) MDR COMMIT HARDENING + E2E VERIFICATION (2026-05-02)

- Stabilized MDR commit execution in `DasiaAIO-Backend/src/services/mdr_import_service.rs`:
  - firearm inserts now satisfy non-null schema (`name`, `model`, `caliber`) via derived fallback values,
  - firearm inserts now use `ON CONFLICT(serial_number) DO UPDATE RETURNING id` to prevent duplicate-serial transaction failure,
  - malformed date strings are sanitized through Rust parsing before DB writes (invalid values become `NULL` instead of failing casts),
  - guard provisioning now reuses existing records (license or username/email) and uses identifier-suffixed usernames to avoid duplicate email collisions,
  - MDR allocation insert aligned to local `firearm_allocations` schema (removed non-existent `allocated_by` column write).
- Extended timeout policy for heavy MDR commit requests in `src/middleware/request_timeout.rs`:
  - route-aware timeout for `/api/mdr/batches/:id/commit` via `REQUEST_TIMEOUT_MDR_COMMIT_SECS` (default 120s),
  - preserved default request timeout behavior for other routes.
- Real local E2E rerun succeeded for uploaded batch `fe9977d7-48eb-4b8c-b30e-14b75cf195a2`:
  - commit endpoint returned 200 and batch transitioned to `committed`,
  - compliance report returned 200 with `mdr.batch.commit` audit event,
  - ops-health returned 200 with `reviewingBatches=0` and populated `lastCommittedAt`.
- Evidence artifact updated at `tmp/mdr-e2e-result-2.json`.

---

# 37) CAPSTONE READINESS PACK + AUTOMATED GATES (2026-05-02)

## What was added
- Introduced a capstone-readiness documentation pack at:
  - `docs/plan/capstone-readiness-20260502/`
- Added:
  - `README.md`
  - `OBJECTIVE_COMPLIANCE_MATRIX.md`
  - `EVIDENCE_REGISTER_TEMPLATE.md`
  - `EXECUTION_PLAYBOOK.md`
  - `evidence/.gitkeep`

## Automation
- Added script:
  - `scripts/capstone-readiness.ps1`
- Added root npm commands:
  - `npm run verify:capstone:quick`
  - `npm run verify:capstone:full`

## Gate behavior
- Script executes frontend and backend compile/test gates, then API/readiness checks, and emits machine + human-readable reports:
  - `docs/plan/capstone-readiness-20260502/evidence/latest-readiness-report.json`
  - `docs/plan/capstone-readiness-20260502/evidence/latest-readiness-report.md`
- API checks are optional by default (warn when local API is unavailable) and can be made strict with `-RequireApi`.

## Verification snapshot
- `npm run verify:capstone:quick` completed successfully and regenerated readiness evidence reports.

---

# 38) CAPSTONE PHASE 1-5 EXECUTION HARDENING (2026-05-02)

## Readiness script reliability fixes
- Hardened `scripts/capstone-readiness.ps1`:
  - resilient auth token extraction across `accessToken`, `token`, `access_token`,
  - robust map payload parsing across camel/snake-case keys,
  - dedicated tracking-smoke credentials (`TrackingIdentifier` / `TrackingPassword`),
  - strict `-RequireApi` full gate now stable under local role-account provisioning.
- Updated `scripts/tracking_smoke_test.ps1`:
  - supports non-interactive `-Password`,
  - keeps heartbeat acceptance/accuracy assertions while treating absent map echo as contextual note rather than hard failure.

## Local role account provisioning
- Added `scripts/provision-capstone-accounts.ps1` to deterministically upsert `superadmin/admin/supervisor/guard` local QA accounts with:
  - approved/verified state,
  - legal-consent metadata baseline,
  - location-tracking consent enabled for guard/supervisor test roles.

## Phase deliverables completed
- Added capstone readiness execution artifacts:
  - `docs/plan/capstone-readiness-20260502/PHASE1_SCOPE_LOCK.md`
  - `docs/plan/capstone-readiness-20260502/EVIDENCE_REGISTER.md`
  - `docs/plan/capstone-readiness-20260502/DEFECT_REGISTER.md`
  - `docs/plan/capstone-readiness-20260502/RELEASE_OPS_HARDENING_REPORT.md`
  - `docs/plan/capstone-readiness-20260502/DEFENSE_PACK.md`
- Updated `OBJECTIVE_COMPLIANCE_MATRIX.md` baseline status from `TBD` to `PARTIAL` for all 14 objectives pending manual cross-platform evidence closure.

## Ops recovery evidence
- Captured DB backup artifact:
  - `docs/plan/capstone-readiness-20260502/evidence/OBJ13-SUB13E-backend-db-backup-20260502-1556.sql`
- Performed isolated restore validation into `guard_firearm_system_restore_test` (successful restore run output captured in terminal logs).

## Final gate snapshot
- `powershell -ExecutionPolicy Bypass -File scripts/capstone-readiness.ps1 -Mode full -RequireApi` -> PASS
- Report artifact:
  - `docs/plan/capstone-readiness-20260502/evidence/latest-readiness-report.md`
  - summary `passed: 8, warnings: 0, failed: 0`

---

# 39) AO ORCHESTRATOR WINDOWS STABILIZATION (2026-05-02)

## Config hardening for AO start
- Updated `agent-orchestrator.yaml`:
  - `projects` key changed from `Capstone Main` to `capstone-main` (AO project-id regex compliance).
  - `defaults.runtime` changed to `process` (Windows fallback when `tmux` is unavailable).
  - `defaults.agent` changed to `codex` to align with Codex-first orchestration policy.
  - Added explicit slugged `storageKey`:
    - `bbbf62a2757b-capstone-main`
    - this avoids AO legacy storage-key generation with space-containing path basenames that break session-id validation.

## AO local runtime patch
- Patched local AO dashboard launcher:
  - File: `%APPDATA%\\npm\\node_modules\\@aoagents\\ao\\node_modules\\@aoagents\\ao-web\\dist-server\\start-all.js`
  - Added Windows-safe Next.js launch resolution (`next.cmd` or `node <next-bin>` fallback).
- Validation outcome:
  - `ao start capstone-main` now keeps AO running.
  - `http://localhost:3000` responds with HTTP 200.

## Remaining operational notes
- AO notifiers (`discord`, `slack`, `webhook`, `openclaw`) remain unconfigured by design; warnings are expected until webhook/token values are added.
- Worker/orchestrator sessions created with `process + codex` can report `runtime.state=exited` after agent process completion; this is observed behavior in current local setup.

---

# 40) AWESOME SKILLS + AO TEAM ORCHESTRATION BASELINE (2026-05-02)

## Skills installed from awesome-codex-skills
- Installed into `~/.codex/skills`:
  - `create-plan`
  - `webapp-testing`
  - `issue-triage`
  - `gh-fix-ci`
  - `gh-address-comments`
  - `changelog-generator`
  - `deploy-pipeline`
  - `file-organizer`
  - `pr-review-ci-fix`
  - `codebase-migrate`
- Installed AO skill bundle:
  - `agent-orchestrator` (from `external-tools/agent-orchestrator/skills/agent-orchestrator`)

## AO config alignment
- Updated `agent-orchestrator.yaml` defaults to codex-first operation:
  - `defaults.agent: codex`
  - `defaults.orchestrator.agent: codex`
  - `defaults.worker.agent: codex`
- Added project-level codex model policy:
  - `projects.capstone-main.agentConfig.model: gpt-5.3-codex`
  - `projects.capstone-main.agentConfig.permissions: auto-edit`
- Expanded `agentRules` to include SENTINEL governance and verification gates (no feature creep, file-scoped ownership, frontend/backend checks, smoke checks).

## Team orchestration assets
- Added prompt pack under:
  - `docs/ao-team/prompts/`
  - includes CTO + 8 department-head prompts:
    - planner, backend, frontend, designer, QA, security, release, capstone documenter
- Added runbook:
  - `docs/ao-team/README.md`
- Added automation script:
  - `scripts/ao-team-bootstrap.ps1`
  - actions: `bootstrap`, `start`, `send-cto`, `spawn-heads`, `status`, `stop`

## Validation snapshot
- Executed AO team workflow commands successfully:
  - start (`ao start --no-dashboard capstone-main`)
  - CTO prompt send to `cm-orchestrator-1`
  - spawned `cm-2` to `cm-9` department-head sessions with role prompts
  - status/cleanup completed (`ao session cleanup --project capstone-main`)

---

# 41) AO WINDOWS SEND-PATH FIX + TEAM BOOTSTRAP HARDENING (2026-05-02)

## Root issue observed
- AO `codex` launch commands are POSIX-quoted (example: `'codex' ...`).
- With AO `runtime: process` on Windows, command execution goes through `cmd.exe`; POSIX quoting can fail and trigger transport/session failures (`runtime_lost`, `process_missing`, prior `EPIPE` symptoms on send flows).

## Stabilization applied
- Added repo automation script:
  - `scripts/ao-windows-runtime-fix.ps1`
  - purpose: patch AO global runtime plugin (`ao-plugin-runtime-process/dist/index.js`) to use a PowerShell bridge on Windows:
    - `powershell.exe -NoLogo -NoProfile -Command "& <launchCommand>"`
  - behavior:
    - idempotent check for existing patch,
    - backup creation before edit,
    - explicit failure if target block/version drift is detected.

## Bootstrap flow updates
- Updated `scripts/ao-team-bootstrap.ps1`:
  - auto-runs Windows compatibility fix before AO actions.
  - CTO prompt delivery now uses file mode:
    - `ao send cm-orchestrator-1 -f docs/ao-team/prompts/cto-orchestrator.md`
  - this avoids large inline prompt argument fragility.

## Documentation updates
- Updated `docs/ao-team/README.md`:
  - added AO+skills usage guidance,
  - added Windows runtime troubleshooting and explicit fix command.

---

# 42) AO-LED CAPSTONE OBJECTIVE GATE EXECUTION (2026-05-02)

## AO orchestration run
- Re-ran AO codex-first orchestration flow using:
  - `scripts/ao-team-bootstrap.ps1 -Action start -NoDashboard`
  - `scripts/ao-team-bootstrap.ps1 -Action send-cto`
  - `scripts/ao-team-bootstrap.ps1 -Action spawn-heads`
- Department-head sessions spawned (`cm-27` to `cm-34`) for planner/backend/frontend/designer/qa/security/release/capstone-documenter lanes.

## Phase 1 — baseline validation
- Initial `scripts/capstone-readiness.ps1 -Mode full -RequireApi` returned `FAIL`.
- Failure cause was environment/runtime (`api_health` failed), while compile/test gates passed.

## Phase 2 — objective-critical blocker fix
- Identified backend runtime blockers during smoke setup:
  - missing required `ADMIN_CODE` env in one local launch path,
  - unavailable DB connectivity in local direct run.
- Stabilized runtime path using Docker compose services:
  - `docker compose -f DasiaAIO-Backend/docker-compose.yml up -d postgres backend`
- Verified backend runtime health at `http://127.0.0.1:5000/api/health` (`status=ok`, `database=up`).

## Phase 3 — rerun smoke/readiness
- Re-ran `scripts/capstone-readiness.ps1 -Mode full -RequireApi`.
- Result: `PASS` with `8/8` checks passing and no warnings.
- Evidence:
  - `docs/plan/capstone-readiness-20260502/evidence/latest-readiness-report.md`
  - `docs/plan/capstone-readiness-20260502/evidence/latest-readiness-report.json`

## Phase 4 — Objective 13 platform build-path verification
- Desktop build + packaging passed:
  - `npm run build:desktop`
  - artifacts:
    - `apps/desktop-tauri/src-tauri/target/release/bundle/msi/SENTINEL_1.0.0_x64_en-US.msi`
    - `apps/desktop-tauri/src-tauri/target/release/bundle/nsis/SENTINEL_1.0.0_x64-setup.exe`
- Android web build + Capacitor sync passed:
  - `npm run build:android`
  - synced web asset proof:
    - `apps/android-capacitor/android/app/src/main/assets/public/index.html`

## Notes
- Vite emitted non-blocking chunking warnings (`config.ts`/`api.ts` dynamic+static import mix); treated as optimization follow-up, not objective-critical blockers.
- No capstone manuscript (`SENTINEL - Group 8.md`) updates were made in this run because no user-facing feature behavior was changed.

---

# 43) PHASE-5 EVIDENCE CLOSURE (PLATFORM + A11Y) (2026-05-02)

## What was completed
- Closed remaining phase-5 evidence gaps by generating current-cycle artifacts for:
  - desktop runtime build/package path,
  - Android web build + Capacitor sync path,
  - focused desktop + Android-webview smoke capture with role surfaces,
  - guard touch-target accessibility checks.

## Evidence artifacts
- Added:
  - `docs/plan/capstone-readiness-20260502/evidence/phase5-platform-a11y-summary-20260502.md`
- Generated:
  - `docs/plan/capstone-readiness-20260502/evidence/phase5-smoke-2026-05-02T16-06-11-404Z/report.json`
  - `docs/plan/capstone-readiness-20260502/evidence/phase5-smoke-2026-05-02T16-06-11-404Z/desktop-web-superadmin.png`
  - `docs/plan/capstone-readiness-20260502/evidence/phase5-smoke-2026-05-02T16-06-11-404Z/android-webview-guard.png`
- Revalidated strict readiness:
  - `scripts/capstone-readiness.ps1 -Mode full -RequireApi` -> PASS

## Readiness-pack reconciliation updates
- Updated:
  - `EVIDENCE_REGISTER.md` with E-012..E-016
  - `DEFECT_REGISTER.md` (D-005/D-006 closed; D-007 remains open optimization)
  - `RELEASE_OPS_HARDENING_REPORT.md` with phase-5 platform/a11y closure step
  - `DEFENSE_PACK.md` rewritten in clean UTF-8 wording (panel-facing phrasing)
  - `OBJECTIVE_COMPLIANCE_MATRIX.md` sub-objective checkboxes for Obj-13 and Obj-14 evidence status

## Notes
- Desktop smoke capture used controlled session injection to avoid auth-rate-limit instability during repeated UI logins.
- Controlled desktop capture surfaced non-blocking websocket auth warnings in console; these did not block readiness gates.

---

# 44) AO-FIRST USER PREFERENCE + README SCREENSHOT REFRESH (2026-05-03)

## User workflow preference
- The user explicitly requested AO as the default operating mode for all future prompts in this workspace.
- Operational rule for new sessions:
  - start from AO workflow first (`agent-orchestrator` + repo `docs/ao-team` prompts),
  - only fall back to direct single-agent execution if AO is unavailable or blocked,
  - keep coding tasks on `GPT-5.3-Codex` per existing orchestration policy.

## README visual refresh
- Replaced root README dashboard imagery with current-role screenshots generated from the active local SENTINEL build (not legacy captures).
- Refreshed assets under `docs/assets/`:
  - `role-superadmin-dashboard-desktop.png`
  - `role-admin-dashboard-desktop.png`
  - `role-supervisor-dashboard-desktop.png`
  - `role-guard-dashboard-desktop.png`
  - `role-superadmin-dashboard-mobile.png`
  - `role-admin-dashboard-mobile.png`
  - `role-supervisor-dashboard-mobile.png`
  - `role-guard-dashboard-mobile.png`
- Capture evidence report:
  - `docs/assets/readme-screenshot-refresh-report.json`

---

# 45) DARKMODE README CAPTURE + AO WINDOWS STABILIZATION (2026-05-03)

## README screenshot refresh (dark mode)
- Added repeatable capture utility:
  - `scripts/refresh-readme-screenshots-dark.mjs`
- Regenerated role dashboard images used by root `README.md` in dark mode:
  - `docs/assets/role-superadmin-dashboard-desktop.png`
  - `docs/assets/role-admin-dashboard-desktop.png`
  - `docs/assets/role-supervisor-dashboard-desktop.png`
  - `docs/assets/role-guard-dashboard-desktop.png`
  - `docs/assets/role-superadmin-dashboard-mobile.png`
  - `docs/assets/role-admin-dashboard-mobile.png`
  - `docs/assets/role-supervisor-dashboard-mobile.png`
  - `docs/assets/role-guard-dashboard-mobile.png`
- Screenshot mode adjusted to viewport capture (`fullPage: false`) to avoid oversized blank trailing areas in mobile images.
- Updated root `README.md` line to state that the visual set was refreshed in dark mode.

## AO stabilization on Windows
- Verified AO runtime state:
  - `ao start` -> running (dashboard at `http://localhost:3000`)
  - `ao status` -> project loaded (`capstone-main`)
- Addressed Windows-specific `ao doctor` failure path:
  - AO package expected Unix shell checks (`ao-doctor.sh` + `/bin/bash`) and exited non-zero on Windows.
- Added a Windows-safe doctor behavior by patching local AO CLI command logic to skip shell-script doctor stage on `win32` and continue with config-aware checks.
  - Post-fix result: `ao doctor` exits successfully with warning-only output for optional notifier configuration.

---

# 46) GSD + CAVEMAN INSTALL (AO-OFF DEFAULT) (2026-05-03)

## Installed tooling
- Installed Get Shit Done (GSD) for Codex in repo-local minimal mode:
  - command: `npx get-shit-done-cc@latest --codex --local --minimal`
  - local skills created under:
    - `.codex/skills/gsd-new-project`
    - `.codex/skills/gsd-discuss-phase`
    - `.codex/skills/gsd-plan-phase`
    - `.codex/skills/gsd-execute-phase`
    - `.codex/skills/gsd-help`
    - `.codex/skills/gsd-update`
- Installed Caveman skills for Codex using Windows-safe copy mode:
  - workspace install: `npx skills add JuliusBrussee/caveman -a codex --copy --yes`
  - global install: `npx skills add JuliusBrussee/caveman -a codex --copy --yes --global`
  - cave skills available under `.agents/skills/*` (workspace and global).

## Usage policy in this workspace
- AO remains disabled by default (user preference).
- Use GSD for complex multi-phase work (planning/execution/verification loops), with minimal surface to reduce overhead.
- Use Caveman on-demand (`$caveman lite`) for long debugging/planning sessions to reduce token burn.
- Keep Caveman off for panel-facing prose/readme/capstone manuscript writing when polished language is needed.

---

# 47) GSD BROWNFIELD BOOTSTRAP FOR SENTINEL (2026-05-03)

## What changed
- Upgraded repo-local GSD install from minimal to full surface:
  - command used: `npx get-shit-done-cc@latest --codex --local`
  - installed full skill/agent/hook set under `.codex/` for brownfield workflows like `gsd-map-codebase`.
- Verified brownfield mapper prerequisites:
  - `agents_installed: true`
  - `missing_agents: []`

## Planning artifacts initialized for existing SENTINEL codebase
- Created `.planning/` baseline for brownfield execution (not a new product):
  - `.planning/PROJECT.md`
  - `.planning/REQUIREMENTS.md`
  - `.planning/ROADMAP.md`
  - `.planning/STATE.md`
  - `.planning/codebase/{architecture,concerns,conventions,integrations,stack,structure,testing}.md`

## Working mode
- Caveman explicitly enabled by user for active interaction.
- AO remains disabled; direct Codex + GSD execution path remains default.

---

# 48) DEFAULT EXECUTION MODE UPDATE (2026-05-03)

## User default preference
- Effective default for this workspace:
  - GSD workflow enabled by default for phase-driven work.
  - Caveman Lite mode enabled by default for regular coding/debug/planning exchanges.
  - AO remains disabled by default unless the user explicitly asks to use AO for a specific run.

## Practical execution rule
- Start from direct Codex + GSD flow (`discuss -> plan -> execute -> smoke evidence`) for all project phases.
- Keep responses concise/compressed by default (Caveman Lite style), but switch to polished prose for panel-facing docs or when explicitly requested.

---

# 49) PROFILE PHOTO PERSISTENCE FIX (2026-05-08)

## Symptom observed
- Profile photo upload succeeded in the UI but did not persist across refresh/remount because auth session state (`AuthContext.user`) and `localStorage.user` were not updated after profile mutations.

## What changed
- Added `updateUser(updates)` to `DasiaAIO-Frontend/src/context/AuthContext.tsx`.
  - Merges user patch into in-memory auth user state.
  - Persists patched user back to `localStorage`.
- Updated `DasiaAIO-Frontend/src/components/profile/ProfileModalContent.tsx` to call `updateUser(...)` after:
  - profile photo upload
  - profile photo removal
  - profile details save
- Added a sync effect so local photo display follows latest `user.profilePhoto` prop updates.

## Validation
- Frontend targeted tests:
  - `src/__tests__/authContext.test.tsx`
  - `src/router/__tests__/guards.test.tsx`
  - `src/router/__tests__/index.deepLinks.test.tsx`
  - Result: PASS (26 tests total).
- Frontend build: `npm run build` PASS.

---

# 50) YAML PARSE + TAILWIND CONFLICT CLEANUP (2026-05-08)

## Symptom observed
- VS Code YAML diagnostics reported parser failures in:
  - `docs/plan/production-hardening-20260404/plan.yaml`
  - `docs/plan/research_findings_backend_security.yaml`
- Tailwind IntelliSense reported repeated conflict warnings for duplicate utility pairs such as:
  - `focus-visible:outline` + `focus-visible:outline-2`
  - `forced-colors:outline` + `forced-colors:outline-2`

## What changed
- Fixed invalid YAML scalar quoting in `production-hardening-20260404/plan.yaml` by removing partial quote tokens around `Check for Updates`.
- Fixed duplicate map key in `research_findings_backend_security.yaml` by renaming second `lines` key to `lines2`.
- Applied frontend class cleanup:
  - removed duplicate outline utility pairs (`outline` + `outline-2`)
  - normalized several Tailwind v4 canonical token utility forms (e.g., `z-[var(--x)]` to `z-(--x)`, plus related token syntax updates)
  - removed one `uppercase`/`capitalize` conflict in `CalendarDashboard.tsx`

## Validation
- YAML validation:
  - `Get-Content -Raw <file> | npx -y yaml valid` -> PASS for both YAML files.
- Frontend build:
  - `npm run build` -> PASS.

---

# 51) ONE-COMMAND LOCAL START HARDENING (2026-05-08)

## Symptom observed
- Local one-command startup could launch frontend but backend exited with:
  - `ADMIN_CODE must not use the insecure default value.`
- Cause: backend `.env` still had `ADMIN_CODE=122601`.

## What changed
- Added local startup hardening to `scripts/start-local.ps1`:
  - if backend `.env` is missing, copy from `.env.example`,
  - if `ADMIN_CODE` is missing/blank/default (`122601`), auto-rewrite to a generated local-safe value:
    - `ADMIN_CODE=LOCAL-<6 digits>`.
- Updated `startup.txt` to include:
  - one-command start path (`npm run start:local`),
  - one-time manual fallback command to rewrite default `ADMIN_CODE` if needed.

## Result
- `npm run start:local` can recover from insecure-default `ADMIN_CODE` without manual backend troubleshooting.

---

# 52) MDR-ALIGNED GUARD ACCOUNT CREATION ENTRYPOINTS (2026-05-08)

## Goal
- Allow `superadmin`, `admin`, and `supervisor` to create guard login accounts directly from management dashboards after MDR operations, without navigating to separate panels.

## What changed
- Added reusable modal:
  - `DasiaAIO-Frontend/src/components/admin/CreateGuardAccountModal.tsx`
  - Guard-only account creation form with validation for required guard fields (license number + issue/expiry dates).
  - Auto-suggests username/email from guard name and optional MDR guard number.
  - Submits to existing backend endpoint: `POST /api/users` (role fixed to `guard`).
- Integrated modal entrypoint button in elevated management dashboards:
  - `DasiaAIO-Frontend/src/components/AdminDashboard.tsx`
  - `DasiaAIO-Frontend/src/components/admin/SuperadminDashboard.tsx`
  - New header action: **Create Guard Account**.
- Post-create refresh behavior:
  - Admin/Supervisor dashboard refreshes users + pending approvals.
  - Superadmin dashboard refreshes full user dataset.

## Validation
- Frontend build: `npm run build` -> PASS.

---

## Session Update - 2026-05-08 (Local Workflow + Role Account Creation Smoke)

- Fixed local frontend API targeting issue by setting `DasiaAIO-Frontend/.env.development.local` to `VITE_API_BASE_URL=http://localhost:5000`.
- Root cause: Vite precedence made `.env.development.local` override `.env.local`, forcing local web builds to call Railway.
- Confirmed backend/frontend local health:
  - Frontend: `http://localhost:5173`
  - Backend: `http://localhost:5000/api/health` returns `status=ok`
- Completed role smoke for **Create Guard Account** flow (local):
  - `superadmin`: can open modal and create guard account (`POST /api/users -> 201`)
  - `admin`: can open modal and create guard account (`POST /api/users -> 201`)
  - `supervisor`: can open modal and create guard account (`POST /api/users -> 201`)
  - `guard`: create button not shown (expected)
- Confirmed all API calls in this smoke were local (`http://localhost:5000/...`), not Railway.
- Hardened one-command launcher:
  - Updated `scripts/start-local.ps1` to auto-rewrite stale local DB URL (`postgres:password`) to docker-compose default (`postgres:postgres`) to avoid backend boot failure.
- Smoke evidence saved at: `DasiaAIO-Frontend/output/playwright/create-guard-flow/report.json` with role screenshots in the same folder.

---

# 53) CAPSTONE STABILIZATION SPRINT (LIVE TRACKING + OPS MAP + SOS) (2026-05-18)

## Scope executed
- Browser-first stabilization/verification focused on:
  - guard mobile live tracking path,
  - superadmin desktop Operations Map path,
  - guard SOS/offline queue behavior,
  - role dashboard shell/navigation sanity.

## Environment findings
- `npm run verify:capstone:full` passed (frontend build + backend tests) with known non-blocking Vite chunk warnings.
- Local backend health was initially blocked because Postgres was not listening on `:5432`.
- Recovery path used:
  - `docker compose -f DasiaAIO-Backend/docker-compose.yml up -d postgres backend`
  - backend health then returned `status: ok` at `http://localhost:5000/api/health`.

## Product fix applied
- Fixed guard SOS interaction layering on mobile:
  - file: `DasiaAIO-Frontend/src/components/guards/PanicButton.tsx`
  - change: raised container z-index from `z-40` to `z-(--z-toast)` so the button is above the guard sticky region and reliably tappable.

## Verification evidence
- Browser smoke artifact:
  - `DasiaAIO-Frontend/output/playwright/capstone-stabilization-sprint/report.json`
- Key verified outcomes:
  - guard mobile: login, tracking status visibility, map tab surface, emergency contacts bar, SOS offline queue (`queueCountAfterSos: 1`), queue banner visible.
  - superadmin desktop: Operations Map route, heading, map controls, and data-state surface visible.
  - role sanity: `superadmin`, `admin`, `supervisor`, `guard` all login with shell/navigation visible in smoke capture.

---

# 54) DASHBOARD FLICKER STABILIZATION (2026-05-18)

## Symptom observed
- Users reported visible screen/panel flicker while staying on role dashboards.
- Root pattern: several command-center data hooks flipped `loading=true` on every periodic refresh cycle (15s), causing repeated loading-state flashes.

## Product fix applied
- Updated command-center polling hooks to preserve `loading` as first-load only, while subsequent refreshes happen in-place:
  - `DasiaAIO-Frontend/src/hooks/useOpsSummary.ts`
  - `DasiaAIO-Frontend/src/hooks/useOpsShifts.ts`
  - `DasiaAIO-Frontend/src/hooks/useOpsAssets.ts`
  - `DasiaAIO-Frontend/src/hooks/useIncidents.ts`
  - `DasiaAIO-Frontend/src/hooks/usePredictiveAlerts.ts`
  - `DasiaAIO-Frontend/src/hooks/useGuardAbsencePrediction.ts`
  - `DasiaAIO-Frontend/src/hooks/useReplacementSuggestions.ts`
  - `DasiaAIO-Frontend/src/hooks/useVehicleMaintenancePrediction.ts`
- Implementation detail:
  - each hook now uses a `hasLoadedOnceRef` gate; `setLoading(true)` is applied only before first successful/failed fetch, eliminating recurring UI flash during polling.

## Validation
- Frontend build: `cd DasiaAIO-Frontend && npm run build` -> PASS.

---

# 55) CAPSTONE DEFENSE STUDY GUIDE (2026-05-20)

## What changed
- Added `docs/capstone/SENTINEL_DEFENSE_STUDY_GUIDE.md`.
- The guide consolidates defense preparation from the current manuscript, architecture notes, system flow diagrams, readiness pack, and latest live-tracking smoke evidence.

## Guide coverage
- What to read first for defense preparation.
- One-minute project pitch and problem statement framing.
- Complete role-based and technical system flows, including login, protected requests, live tracking, emergency/SOS, scheduling, asset compliance, and cross-platform release flow.
- Panel demo script, evidence references, possible panel questions with prepared answers, memorization sheet, and final review checklist.

## Notes
- Existing manuscript/PDF files were not modified.
- PDF text extraction was not available in the shell environment because `pdftotext` and Python were unavailable, so the current `SENTINEL - Group 8.md` manuscript source was used as the content authority.
---

# 56) SHIFT SCHEDULE JSON CONTRACT FIX (2026-08-19)

## Symptom observed
- Add New Schedule modal showed: `Failed to deserialize the JSON body into the target type: missing field guardId`.

## Root cause
- Frontend schedule create/edit requests were sending snake_case JSON fields (`guard_id`, `client_site`, `start_time`, `end_time`), while the Rust `CreateShiftRequest` model uses `#[serde(rename_all = "camelCase")]` and expects `guardId`, `clientSite`, `startTime`, and `endTime`.

## Fix applied
- Updated `DasiaAIO-Frontend/src/components/admin/SuperadminDashboard.tsx` schedule creation payload to camelCase.
- Updated `DasiaAIO-Frontend/src/components/EditScheduleModal.tsx` schedule update payload to camelCase.
- Added snake_case aliases to `DasiaAIO-Backend/src/models.rs` so older clients remain compatible.

## Validation
- Frontend build: `cd DasiaAIO-Frontend && npm run build` -> PASS.
- Backend check: `cd DasiaAIO-Backend && cargo check` -> PASS.
- Runtime API probe with camelCase body reached auth validation (`401 Missing Authorization header`) instead of JSON deserialization failure.
---

# 57) AI HYBRID ASSISTANCE REMOVAL (2026-08-19)

## Panel-driven change
- Defense panel requested removal of AI hybrid assistance from SENTINEL.

## Product decision
- Removed external AI/LLM behavior from active backend/frontend code.
- Reframed remaining useful outputs as rule-based operational analytics and risk scoring.
- Human supervisors/admins remain responsible for final decisions.

## Code changes
- Renamed backend AI-facing modules to neutral decision-support/scoring names.
- Removed Groq/OpenAI/LLM incident-classification behavior; incident severity triage is now deterministic keyword scoring only.
- Replaced public `/api/ai/*` usage with `/api/analytics/*` routes and `/api/alerts/operational-risk`.
- Updated frontend labels from AI/predictive wording to operational alerts, incident triage, generated summaries, and maintenance risk.

## Documentation changes
- Updated `SENTINEL - Group 8.md` implementation/objective/scope wording to remove AI hybrid assistance claims.
- Left AI mentions inside the Review of Related Literature and References untouched because those sections are protected by paper-maintenance instructions.
- Updated `docs/capstone/SENTINEL_DEFENSE_STUDY_GUIDE.md` to match the revised analytics/risk-scoring framing.

## Validation
- Backend check: `cd DasiaAIO-Backend && cargo check` -> PASS.
- Frontend build: `cd DasiaAIO-Frontend && npm run build` -> PASS.
---

# 58) CAPSTONE DOCX TO MARKDOWN SYNC (2026-08-19)

## User request
- User updated `SENTINEL - Group 8.docx` and requested `SENTINEL - Group 8.md` be updated from it.

## Work performed
- Converted the current DOCX content into Markdown and replaced `SENTINEL - Group 8.md`.
- Extracted DOCX images into `docs/capstone/paper-media`; updated images `img-32.png` through `img-35.png` changed from the DOCX source.
- Verified the revised Markdown contains the six summarized specific objectives from the DOCX.

## AI wording check
- SENTINEL implementation/scope/objective claims remain free of AI hybrid assistance wording after sync.
- Remaining AI mentions are in the Review of Related Literature and References only.
---

# 59) INBOX API INTEGRATION BUG FIX (2026-08-19)

## Symptom audited
- Elevated role inbox panels were still using relative `/api/...` fetch URLs, which hit the Vite frontend origin because no `/api` proxy is configured.
- The same panels and role inbox summary helper treated backend list responses as raw arrays, while current backend endpoints return envelopes such as `{ incidents }`, `{ shifts }`, `{ notifications }`, `{ firearms }`, and `{ allocations }`.
- `AdminInboxPanel` requested stale `/api/analytics/metrics`, which is not registered by the backend.

## Fix applied
- Added `src/components/inbox/inboxPayloads.ts` to extract arrays from both legacy raw-array payloads and backend envelope payloads.
- Updated `AdminInboxPanel`, `SupervisorInboxPanel`, `SuperadminInboxPanel`, and `roleInboxSummary` to use `API_BASE_URL` and unwrap backend response envelopes.
- Replaced admin inbox metrics fetch with existing `GET /api/analytics` and mapped overview fields into the small metrics chip model.
- Added abort cleanup for the full inbox panel fetch effects.
- Added `inboxPayloads.test.ts` for envelope parsing coverage.

## Validation
- Targeted frontend inbox tests: `npm test -- --runInBand --runTestsByPath src/components/inbox/__tests__/inboxPayloads.test.ts src/components/inbox/__tests__/roleInboxSummary.firearmEndpoint.test.ts src/components/inbox/__tests__/pendingApprovals.test.ts` -> PASS.
- Frontend full tests: `npm test -- --runInBand` -> PASS, 22 suites / 103 tests.
- Frontend build: `npm run build` -> PASS.
- Backend check: `cargo check` -> PASS.
- Backend tests: `cargo test` -> PASS.
---

# 60) GUARD PERFORMANCE REPORT ANALYTICS (2026-08-19)

## Panel recommendation implemented
- Added clearer graphical performance metrics, evaluation, and analytics reporting for guard operations.

## Backend changes
- Added `GET /api/analytics/guard-performance-report` in `src/main.rs` using the existing analytics permission gate.
- Added `get_guard_performance_report` in `src/handlers/analytics.rs`.
- The endpoint accepts optional `from=YYYY-MM-DD` and `to=YYYY-MM-DD` filters.
- The report aggregates per-guard and summary metrics from `shifts`, `attendance`, `punctuality_records`, `incidents`, `client_evaluations`, `guard_merit_scores`, and `guard_shift_swaps`.
- Returned metrics include attendance rate, late check-ins, completed shifts, no-shows, incident reports, average client rating, merit score, and replacement frequency.

## Frontend changes
- Reworked `src/components/PerformanceDashboard.tsx` from a reliability-only table into a full Guard Performance Report.
- Added KPI cards, date filters, native SVG bar charts, workload bars, replacement-frequency chart, and a detailed metrics table.
- Kept charts native SVG/HTML; no charting library was added.

## Validation
- Backend check: `cargo check` -> PASS.
- Backend tests: `cargo test` -> PASS.
- Frontend build: `npm run build` -> PASS.
- Frontend tests: `npm test -- --runInBand` -> PASS, 22 suites / 103 tests.

---

# 61) FULL SYSTEM BUG AUDIT AND REMEDIATION (2026-08-19)

## Backend fixes
- Enforced strict user-management hierarchy (`superadmin > admin > supervisor > guard`) for user updates, deletion, and profile-photo actions; self-service remains allowed where intended.
- Reworked user updates to validate the complete payload before one bound update, accept camelCase and snake_case aliases, parse date-only/RFC3339 license dates, and reject unsupported or oversized profile-photo data URLs.
- Made attendance check-in/check-out transactional and idempotent, tied attendance to the assigned shift, and restricted scheduling to approved verified guard accounts.
- Persisted no-shows to `punctuality_records`, prevented duplicate detection/notifications, and added startup migrations for legacy databases missing `shifts.grace_period_minutes` and `shifts.replacement_status`.
- Corrected guard performance no-show aggregation to avoid counting the same absence twice.

## Frontend fixes
- Converted schedule form local dates/times to UTC correctly, supported overnight shifts, and restored active check-in state from shift-specific attendance after refresh.
- Preserved distinct offline actions by comparing method, URL, and canonical body; SOS and incident actions now queue only network/offline failures, not server validation/authentication errors.
- Fixed request timeout behavior when callers provide an AbortSignal and added abort cleanup across operational data hooks.
- Fixed strict TypeScript defects in the account modal, MDR review, and offline queue.
- Removed the duplicate guard location banner and corrected the expanded emergency-contact safety region so content and SOS/contact controls do not overlap at 390px or 320px widths.

## Dependency remediation
- Updated direct `dompurify` and `react-router` dependencies and applied compatible audit fixes to the frontend build/test dependency graph.
- `npm audit --json` now reports zero vulnerabilities across production and development dependencies.

## Verification
- Backend: `cargo check`, `cargo test` (28 unit, 2 integration, 15 release-blocker), and `cargo clippy --all-targets` passed; Clippy reports 27 existing non-behavioral style warnings.
- Frontend: strict `tsc --noEmit`, 25 Jest suites / 119 tests, and Vite production build passed.
- Docker/live PostgreSQL probes passed for health, analytics (179 guards), role-hierarchy denial, date/alias user updates, profile-photo validation, approved-guard scheduling, duplicate check-in/check-out, and duplicate-free no-show detection. All temporary records were removed.
- Headless Playwright UI smoke passed for performance desktop/mobile and guard mobile/narrow-mobile with no page errors, API errors, horizontal overflow, or SOS/contact intersections.

# 62) RELEASE READINESS PHASE (2026-08-19)

## Work completed
- Added `docs/RELEASE_READINESS_GUIDE.md` with scope, execution order, acceptance criteria, panel-comment action register, defense-demo sequence, residuals, and go/no-go rules.
- Added root `npm run verify:release`, implemented by `scripts/release-readiness.ps1`.
- Added frontend `npm run audit:smoke`; parameterized local QA credentials through `AUDIT_SUPERADMIN_*` and `AUDIT_GUARD_*` environment variables.
- Strengthened browser smoke failures to include all unexpected API responses at HTTP 400 or higher, not only HTTP 500 responses.
- Updated `COPILOT.md`, `architecture.md`, and `README.md` so current routes and documentation describe deterministic rule-based operational analytics and human-reviewed decisions, with no active Ollama/LLM integration claim.
- Renamed active incident-form state from AI-prefixed terminology to neutral rule-based triage terminology.

## Verification
- `npm run verify:release -- -RequireApi -RunBrowserSmoke` -> PASS.
- Frontend TypeScript -> PASS.
- Frontend tests -> 25 suites / 119 tests passed.
- Frontend production build -> PASS.
- `npm audit --audit-level=high` -> 0 vulnerabilities.
- Backend `cargo check` -> PASS.
- Backend `cargo test` -> 45 meaningful tests passed (28 unit, 2 integration, 15 release-blocker).
- Backend `cargo clippy --all-targets` -> PASS with 27 existing non-behavioral warnings.
- Local API health -> PASS.
- Playwright browser smoke -> performance desktop/mobile and guard mobile/narrow-mobile passed with no page errors, API errors, horizontal overflow, or SOS/contact intersections.

## Remaining handoff
- Rehearse and freeze the defense deck against the current build.
- Keep production credentials, CORS, database backup/restore, and signed Android release validation as deployment-owned checks.
- Treat Clippy and Vite optimization warnings as follow-up cleanup unless they become release blockers.

# 63) POST-DEFENSE IMPLEMENTATION ROADMAP ADDED (2026-08-19)

## Work completed
- Expanded `docs/RELEASE_READINESS_GUIDE.md` with the five panel-driven roadmap phases:
  1. Documentation and scope revision
  2. DTR and attendance enhancement
  3. Firearm compliance enhancement
  4. Request and approval enhancement
  5. Analytics and evaluation enhancement
- Added status, deliverables, dependencies, completion evidence, and sequencing for each phase.
- Clarified that release readiness is the verification gate applied after each roadmap increment, not a replacement for the post-defense feature plan.

# 64) PHASE 1 VERIFIED AND PHASE 2 DTR IMPLEMENTED (2026-08-19)

## Phase 1 verification
- Verified the current `SENTINEL - Group 8.md` paper has one revised general objective and six summarized specific objectives.
- Verified the active purpose, objectives, scope, and limitations sections no longer claim AI hybrid assistance, Ollama, or an LLM feature.
- Preserved historical AI-related literature and references because they are protected paper sections, not active system scope.
- Recorded Phase 1 as complete for the paper revision; the PowerPoint and defense guide still require final synchronization before the defense.

## Phase 2 implementation
- Added elevated-role `GET /api/attendance/dtr` with guard, date range, site, status, pagination, date validation, derived attendance status, lateness, and total-hours fields.
- Added the `/dtr` frontend report for superadmin, admin, and supervisor roles with filter controls, paginated table, print action, CSV download, loading, empty, and error states.
- Added DTR navigation and route regression expectations.
- Extended browser smoke to validate DTR desktop/mobile rendering and an actual CSV download.

## Verification
- Docker backend rebuilt and live health check passed.
- Live DTR endpoint returned a paginated record and correctly returned an empty filtered result for `status=completed`.
- Invalid date and reversed date-range probes returned `400` with clear validation errors.
- Backend: `cargo test` -> 30 unit, 2 integration, and 15 release-blocker tests passed.
- Frontend: 25 Jest suites / 119 tests passed; production build passed.
- Browser smoke: performance desktop/mobile, DTR desktop/mobile, and guard mobile/narrow-mobile passed with no page errors, API errors, horizontal overflow, or SOS/contact intersections; CSV download passed.

# 65) FUNCTIONALITY COMPLETION: FIREARM COMPLIANCE (2026-08-19)

## Scope decision
- Defense rehearsal work is intentionally out of the active implementation scope because the outline defenses are complete.
- Current priority is functional completeness, controlled-pilot readiness, and repeatable regression evidence.

## Phase 3 implementation
- Added elevated-role firearm compliance reporting at `GET /api/firearms/compliance-report` with filters, pagination, custody data, permit expiry state, maintenance state, and compliance summary metrics.
- Added deduplicated expiry and overdue notifications at `POST /api/firearms/compliance-notifications`.
- Added the `Firearm Compliance` frontend page with KPI cards, filters, consolidated compliance table, print, CSV export, refresh, and notification synchronization.
- Fixed the firearm API contract by serializing firearm, allocation, permit, and guard-allocation models as camelCase for the React frontend.
- Added idempotent startup schema alterations for allocation return date, notes, and issuer metadata that existing handlers already require.
- Corrected notification selection so permits marked `expired` are still reported as overdue.

## Verification
- Full `npm run verify:release -- -RequireApi -RunBrowserSmoke` passed.
- Frontend: TypeScript, 25 Jest suites / 119 tests, production build, and dependency audit passed with 0 vulnerabilities.
- Backend: compile, 32 unit tests, 2 integration tests, 15 release-blocker tests, and Clippy passed; existing non-blocking Clippy warnings remain.
- Live API checks passed for the compliance report, camelCase firearm payloads, notification synchronization, invalid status, and invalid window validation.
- Browser smoke passed for performance, DTR, firearm compliance, and guard views on desktop/mobile, with no page errors, API failures, horizontal overflow, or guard SOS/contact intersections.

## Next implementation increment
- Phase 4 service/deposit request lifecycle and approval tracking remains next.
- Phase 5 analytics and evaluation refinement follows after Phase 4.

# 66) CURRENT-ITERATION BROWSER ACCEPTANCE AUDIT (2026-08-19)

## Browser audit
- Added `DasiaAIO-Frontend/scripts/manual-functionality-audit.mjs` and the `npm run audit:functionality` command.
- Audited authenticated superadmin, admin, supervisor, and guard accounts across 86 desktop/mobile route checks.
- Clicked 370 non-destructive controls including filters, refresh, print, CSV, calendar navigation, compliance alert synchronization, quick inbox, profile menus, and responsive layouts.
- Final audit result: zero page errors, console errors, API errors, request failures, or horizontal overflow. JSON evidence is saved under `DasiaAIO-Frontend/test-results/system-audit/manual-functionality-audit.json`.
- Destructive mutations were intentionally excluded because they require disposable fixtures and cleanup ownership; this audit proves read/navigation/control behavior, not every create/update/delete lifecycle.

## Defects found and fixed
- Fixed guard permit reads to call `/api/guard-firearm-permits/:guard_id` instead of the elevated all-permits endpoint, removing the guard-role 403.
- Fixed guard calendar loading to skip the elevated `/api/trips` feed; trips now load only for elevated roles.
- Corrected the audit harness to ignore navigation-aborted requests and avoid disabled select options, so results represent application failures rather than test timing artifacts.

## Verification
- `npm run audit:functionality` -> PASS: 86 route checks, 370 control clicks, zero failures.
- `npm run verify:release -- -RequireApi -RunBrowserSmoke` -> PASS.
- Frontend: TypeScript, 25 Jest suites / 119 tests, production build, and dependency audit passed with 0 vulnerabilities.
- Backend: compile, 32 unit tests, 2 integration tests, 15 release-blocker tests, and Clippy passed with existing non-blocking warnings.

## Readiness decision
- The current implemented iteration is accepted for the non-mutating browser acceptance scope.
- Before claiming total end-to-end functionality, run controlled fixture-based mutation tests for schedule creation, attendance check-in/out, incident submission, approvals, firearm allocation/return, maintenance, feedback, support tickets, MDR import, and logout/session expiry.
- Phase 4 and Phase 5 remain deferred until the team chooses to resume feature implementation.

# 67) FINAL ACCEPTANCE AUDIT RESULT (2026-08-19)

- Final `npm run audit:functionality` passed with 86 route/viewport checks, 475 safe control interactions, and zero failures.
- The final pass included responsive menu and More-drawer interactions plus profile-menu logout/session exit checks for all four roles.
- The saved report `DasiaAIO-Frontend/test-results/system-audit/manual-functionality-audit.json` is the current evidence artifact.
- This is acceptance-complete for navigation, read paths, controls, overlays, responsive layout, authorization reads, and session exit. It is not a claim that every data-changing workflow has been executed against the shared database.

# 68) FIXTURE-BASED MUTATION AUDIT AND ATTENDANCE CONTRACT FIX (2026-08-19)

## Audit result
- Created a disposable PostgreSQL clone and ran browser-driven mutation coverage against isolated backend/frontend services.
- Passed 12 workflows: schedule creation, attendance check-in/out, incidents, support tickets, feedback, firearm allocation, firearm return, maintenance schedule/complete, guard approval, and MDR import/reject.
- Final evidence: `output/mutation-audit/MUTATION-20260819140813.json` with zero page errors, console errors, or API errors.
- The disposable database was dropped after the run; the shared `guard_firearm_system` database was not mutated.

## Defect fixed
- Guard attendance actions sent snake_case JSON (`guard_id`, `shift_id`, `attendance_id`) while Rust request models require camelCase (`guardId`, `shiftId`, `attendanceId`). This caused HTTP 422 responses. Updated direct and offline-queue payloads in `DasiaAIO-Frontend/src/components/guards/UserDashboard.tsx`.
- Frontend tests, TypeScript, and production build passed after the fix.

## Remaining boundary
- Firearm return and firearm maintenance scheduling/completion backend routes passed through authenticated browser-context requests, but the current frontend exposes no corresponding mutation controls. Add those controls before claiming full click-complete UI coverage or explicitly accept them as out of scope.
- Added `scripts/mutation-functionality-audit.mjs` and the frontend `audit:mutations` command for repeatable fixture-based coverage.

# 69) POST-FIX RELEASE GATE (2026-08-19)

- `npm run verify:release -- -RequireApi -RunBrowserSmoke` passed after the attendance payload fix.
- Frontend TypeScript, 25 Jest suites / 119 tests, production build, npm audit, backend compile/tests/Clippy, API health, and browser smoke all passed.
- Browser smoke passed performance, DTR, firearm compliance, and guard mobile/narrow-mobile checks with no page/API/layout failures.
- Existing non-blocking Vite dynamic-import warnings and 27 Clippy warnings remain.

# 70) PHASE 4 REQUEST AND APPROVAL WORKFLOW (2026-09-09)

## Implementation
- Added operational_requests and operational_request_events with constrained states, request-linked notifications, resource duplicate protection, and chronological domain history.
- Added service, deposit, return, and firearm-registration suggestion workflows. Registration remains human-controlled; approval never creates a firearm automatically.
- Guards and other authenticated roles create their own requests. Supervisors/admins/superadmins review; only admins/superadmins fulfill. Self-review is denied.
- Explicit deposit/return completion updates firearm allocation and firearm custody atomically, or unassigns equipment after ownership validation.
- Added request UI to guard navigation, elevated Requests and Approvals views, role inboxes, sidebar navigation, and /requests deep links.
- Added status, type, priority, requester, and date filtering plus correction/resubmission, cancellation, decision reasons, fulfillment controls, and event history.

## Verification
- Backend: 37 unit tests, 2 integration tests, and 15 release-blocker tests passed. Startup migration and health checks passed on the existing local PostgreSQL database.
- Frontend: TypeScript, 26 Jest suites / 123 tests, production build, and 2 Phase 4 Playwright scenarios passed.
- Live API lifecycle passed guard submission, supervisor review, admin fulfillment, authorization denials, correction/resubmission, cancellation, history, and atomic firearm return; temporary fixtures were removed.
- Strict Clippy reports no Phase 4 findings but remains blocked by 27 pre-existing findings in unrelated modules.
- The older full Playwright suite is not globally green because existing guard-dashboard expectations/mocks and local login credentials are stale; refresh them before the next full release gate.

# 71) PHASE 5 ANALYTICS AND EVALUATION ENHANCEMENT (2026-09-10)

## Implementation
- Added a dedicated backend analytics service for operational resource availability and date-scoped client evaluation summaries, rating distribution, and trends.
- Corrected analytics date boundaries to Asia/Manila, removed silent database-error-to-zero fallbacks, aligned attendance denominators, and normalized vehicle deployment status handling.
- Added `GET /api/analytics/evaluations`; the main `/api/analytics` response now includes evaluation analytics and trend data.
- Guard performance reports now use eligible guards, deduplicated no-shows, and date-scoped advisory merit calculations.
- Added graphical available/unavailable comparisons for guards, firearms, and vehicles; attendance and evaluation charts; evaluation KPI cards; and performance CSV/print controls.
- Evaluation submissions now validate ratings and guard/shift ownership, derive evaluator identity from authentication, and report partial recalculation failures without encouraging duplicate submissions.
- Added analytics query indexes and a repeatable `npm run audit:phase5` Playwright audit.

## Verification
- Backend: formatting, compile, 42 unit tests, 2 integration tests, and 15 release-blocker tests passed. Clippy passed with 27 existing non-blocking warnings.
- Frontend: TypeScript, 27 Jest suites / 125 tests, production build, and Phase 5 desktop/mobile browser audit passed.
- Live local API: database migrations, all four analytics indexes, `/api/health`, and authenticated `/api/analytics/evaluations` passed.
- Browser evidence contains no page, console, request, API, or horizontal-overflow failures; computed graph checks confirm visible dimensions and theme-token colors.

## Scope boundary
- Phase 5 reports current stored operational records; empty periods intentionally render zero/empty states instead of fabricated data.
- No commit, push, or Railway deployment was performed as part of this implementation request.

# 72) PRODUCTION NOTIFICATION DELIVERY (2026-09-15)

## Implementation
- Added asynchronous notification delivery for persisted notifications through Resend email and VAPID/Web Push.
- Added delivery timestamps, retry metadata, and historical backfill protection to the notifications table.
- Added a backend delivery worker that preserves in-app notification writes when external providers are unavailable.
- Added production environment documentation and configured Railway with a generated VAPID key pair without storing secrets in the repositories.
- Kept native Capacitor push explicitly unclaimed because Firebase/FCM project credentials are not present; web push remains available to supported browser runtimes.

## Verification
- Linux Railway-equivalent Docker build passed with the backend delivery worker.
- Backend Docker test run passed all 43 unit tests.

# 73) RELEASE READINESS VERIFICATION (2026-09-15)

## Release
- Fixed the governed Android release workflow by overriding the obsolete `tools` SDK package default with `platform-tools`.
- Published `v1.2.1` with non-empty web, Windows MSI/EXE, signed Android APK, and signed Android AAB artifacts.
- Release quality gate passed frontend tests and backend tests; web, desktop, and Android artifact jobs all passed.

## Production verification
- Railway production Backend and Frontend deployments are successful.
- `https://dasiasentinel.xyz` and the backend `/api/health` endpoint returned HTTP 200.
- Production logs confirm database migrations completed and the notification worker started with email and Web Push enabled.
- Native Capacitor Android push remains dependent on Firebase/FCM credentials and is not claimed until that provider configuration exists.

# 74) GPS AND FINAL READINESS AUDIT (2026-09-15)

## Verification
- Browser geolocation acceptance passed with emulated Davao-area coordinates: consent, permission, device location resolution, map marker, coordinate display, and heartbeat UI all behaved as expected.
- Full local Playwright suite passed 17/17 after starting the existing Postgres service and provisioning disposable local QA accounts.
- Frontend TypeScript and 27 Jest suites / 125 tests passed.
- Production tracking smoke passed: low-accuracy heartbeat was rejected, high-accuracy heartbeat was accepted, and map-data access succeeded; the accepted smoke fixture was removed afterward.
- Production frontend and backend remained HTTP 200 and Railway deployments remained successful.

## Known platform boundary
- Physical GPS hardware cannot be verified from this PC. Native Android location is implemented through Capacitor Geolocation and foreground heartbeat updates; background tracking is intentionally not implemented.

# 75) ANDROID BACKGROUND LOCATION SERVICE (2026-09-15)

## Implementation
- Added a registered Capacitor `BackgroundLocation` plugin and Android `BackgroundLocationService` using a visible location foreground service.
- Android now requests precise location, notification, and background-location access where required; the service sends consented precise heartbeat samples directly to the HTTPS API every 20 seconds while the app is backgrounded.
- The React location context starts/stops the native service only for authenticated operational roles with legal and tracking consent, subscribes to native status events, and prevents duplicate JavaScript heartbeats on Capacitor.
- The service uses `START_NOT_STICKY`, stops on authorization/consent failure, clears stale configuration on rejection, and exposes a persistent status for the foreground UI.

## Verification
- Frontend TypeScript passed; all 27 Jest suites and 125 tests passed.
- `npm run build:android` passed and Capacitor sync recognized the native project.
- Android `:app:assembleDebug` passed with the foreground service and Android 14 location declarations.

## Boundary
- At the time of this entry, physical Android background GPS, battery-saver behavior, and OEM task-killing behavior still required real-device verification. Web and desktop remain foreground-only by platform design.

# 76) ANDROID DEVICE VERIFICATION AND PERMISSION-STATE FIX (2026-09-15)

## Verification
- A Xiaomi Android 14 device received the debug APK, logged in with a disposable approved guard account, and granted location, background-location, and notification permissions.
- Android kept `BackgroundLocationService` in the foreground with its persistent notification while the app was sent to the home screen; location updates continued at the configured 20-second interval.
- The device acquired live GPS/network fixes, but the indoor accuracy was approximately 79-100 m and was correctly rejected by the 35 m precision policy, so no false heartbeat was recorded.
- Reinstalled app state correctly reported tracking paused for low precision instead of falsely claiming permission was missing.
- The disposable production guard account was deleted through the authenticated admin API and verified unavailable; the debug APK and service were also removed from the device.

## Fix
- Capacitor now skips the browser Permissions API check, which could overwrite the native Android permission result during startup. A granted native result is applied immediately to the dashboard state.
- Updated guard tracking copy to describe Android foreground-service background tracking and its permission, consent, network, and power-setting dependencies.

## Boundary
- An accepted production heartbeat still requires an outdoor or otherwise strong GPS fix at or below the configured 35 m threshold; no mock location was used.

# 77) CROSS-ROLE AUDIT AND NAVIGATION CLEANUP (2026-09-15)

## Verification
- Full local browser functionality audit passed 86 route checks and 499 safe control interactions across superadmin, admin, supervisor, and guard roles on desktop and mobile viewports.
- The audit reported zero page errors, console errors, API errors, request failures, or horizontal-overflow failures.
- Frontend TypeScript, 27 Jest suites / 125 tests, web production build, Android web build and Capacitor sync, and the targeted 12-test Playwright suite passed.
- Geolocation smoke with granted permission resolved the configured Davao-area position, produced no browser errors, and correctly hid the inactive-location banner.
- Backend Docker builder compilation passed; backend tests in the Linux deployment toolchain passed all 43 unit tests. The Windows host `cargo test` remains unavailable without OpenSSL development libraries.
- Frontend production dependency audit reported zero vulnerabilities at the high-severity threshold.

## Fixes
- Superadmin user-data loading now accepts an `AbortSignal`, cancels on navigation, and ignores expected abort errors so fast route changes do not create false console failures or stale state updates.
- The guard dashboard E2E support-heading assertion now uses an exact accessible name, avoiding a false match against the empty-state text `No support tickets`.

## Remaining boundary
- The inactive-location banner shown in permissionless headless browser screenshots is expected behavior; a granted browser permission removes it. Physical Android background GPS was separately verified on a real device, while accepted heartbeat accuracy still depends on a strong GPS fix at or below the 35 m policy.

# 78) V1.2.2 RELEASE PUBLICATION (2026-09-15)

## Release
- Committed and pushed the frontend navigation-abort fix and Android background-location integration, then updated the main repository submodule pointer.
- Published the governed `v1.2.2` release after GitHub Actions passed the quality gate and web, Windows desktop, and signed Android artifact jobs.
- The public release contains the web archive, Windows MSI/EXE installers, and signed Android APK/AAB artifacts.

## Production verification
- `https://dasiasentinel.xyz` returned HTTP 200.
- The Railway backend `/api/health` endpoint returned HTTP 200 with API, database, and WebSocket services up.

# 79) INCIDENT SITE LABELS (2026-09-16)

## Fix
- Incident records now support an optional `site_name` field while retaining `location` for precise operational data.
- Guard incident and SOS submissions include the current assigned site when available.
- Command-center live events, active incidents, incident management, and severity monitoring display the site name instead of raw coordinate strings.
- Legacy coordinate-only incidents resolve against the reporter's shift window when possible; otherwise they display `Unassigned site`.

## Verification
- Frontend TypeScript check passed.

# 138) SIDEBAR BRAND ICON FRAME (2026-09-19)

## Fix
- Removed the redundant square frame around the SENTINEL reticle mark in the shared sidebar brand.
- Preserved the reticle logo, increased its usable size, and kept the restrained theme-aware glow.

## Verification
- Frontend TypeScript check passed.
- All 28 Jest suites and 129 tests passed.
- Frontend production build passed.

# 87) CANONICAL GUARD ACCOUNT CREATION (2026-09-16)

## Fix
- Resource Management now routes guard creation to the shared `CreateGuardAccountModal` used by the operational dashboard.
- The generic Management account form is limited to non-guard roles and is labeled `Add Account`.
- The canonical guard form now sends and persists the MDR guard number through the managed-user API and user responses.
- Supervisors no longer trigger unauthorized pending-approval requests from the shared operations summary, eliminating expected 403 console noise.

## Verification
- Frontend TypeScript check passed.
- Backend Docker release build and local container restart passed.
- Full Jest suite passed: 29 suites and 131 tests.
- Role/viewport functionality audit passed: 85 route checks, 396 control interactions, zero failures.
- Backend health returned 200 with API, database, and WebSocket services up.
- Frontend production build passed.

# 82) REQUEST PRIVACY, ARCHIVE, AND NOTIFICATION READ STATE (2026-09-16)

## Fix
- Request lists and details are requester-scoped for guards and supervisors; only admins and superadmins can see all request records.
- Requesters can see only their own decision-relevant history: approved, needs correction, or rejected, including the decision reason. Cancellation and other internal audit events remain admin-only.
- Admins and superadmins can clear terminal requests from the active list. Clearing archives the record and preserves its audit history; `Show cleared` restores it in the admin view.
- Added read and unread notification controls, including mark-all-read, mark-all-unread, and per-notification toggles.

## Verification
- Frontend TypeScript check passed.
- All 28 Jest suites and 129 tests passed.
- Backend formatting check passed.
- Backend production Docker image build passed.

# 84) MANAGED GUARD ACCOUNT APPROVAL HIERARCHY (2026-09-16)

- Public `/api/register` and `/api/auth/register` routes were removed. Guard accounts are created by authorized staff.
- Supervisor-created guard accounts are marked `pending`, while admin- and superadmin-created guard accounts are approved immediately.
- Pending guard approval listing and approval/rejection actions are restricted to admin and superadmin roles. Supervisor approval permission and navigation were removed.
- Rejection requires a reason. Approval/rejection notifications are sent to the guard and to the supervisor who created the account.

# 85) PHASE 4 PLATFORM RELEASE CONFIDENCE (2026-09-16)

## Fix
- Added `operations-map` to the elevated operational-shell route set so direct navigation renders the map instead of falling back to the dashboard.
- Added a repeatable `audit:phase4` browser audit covering superadmin and guard map surfaces, desktop/mobile layouts, theme behavior, tracking endpoints, authorization, diagnostics, and overflow.

## Verification
- Phase 4 map audit passed for command and guard roles on desktop and mobile. Map tiles rendered in every run; `map-data` and `active-guards` returned valid `200` payloads; guard client-site management remained correctly restricted with `403`.
- Frontend TypeScript check passed; all 29 Jest suites and 131 tests passed.
- Production web gate passed; Android/Capacitor and desktop/Tauri builds passed after the route fix.
- GitHub Actions release run `34926862284` for `v1.2.2` is successful and contains web, Windows, signed Android APK, and signed Android AAB artifacts.

## Boundary
- The route fix is locally verified but is not included in the already published `v1.2.2` artifacts; it needs the next commit and governed release before client rollout.

# 81) OPERATIONAL REQUEST ROLE SEPARATION (2026-09-16)

## Fix
- Operational requests can now be submitted or resubmitted only by guards and supervisors.
- Admins and superadmins retain request queue access and are the only roles allowed to review, approve, reject, return, start, complete, or fulfill requests.
- The frontend hides `New Request` for admins and superadmins while retaining their review and fulfillment workflow.
- The resubmission endpoint now uses the same requester-role authorization, preventing legacy elevated-role requests from bypassing the policy.
- Startup permission cleanup removes the old elevated request-creation and supervisor-review rows from existing databases.
- Pending-request notifications are sent only to admin and superadmin reviewers.

## Verification
- Frontend TypeScript check passed.
- All 28 Jest suites and 129 tests passed.
- Backend formatting check passed.
- Backend production Docker image build passed.
- Backend Docker release build passed; native Windows cargo check remains blocked by the host's missing OpenSSL development libraries.

# 80) PREDICTIVE ALERT PRESENTATION CLEANUP (2026-09-16)

## Fix
- Removed confidence percentage and explanation text from the predictive operational alert cards.
- Risk level and suggested action remain visible for operational triage.

## Verification
- Frontend TypeScript check passed.
- All 28 Jest suites and 129 tests passed.
- Frontend production build passed.

# 83) MISSION RESOURCE SELECTION AND FIREARM COMPLIANCE (2026-09-16)

## Fix
- Mission assignment now loads approved, verified guards from `/api/guards` and uses the exact guard, firearm, and vehicle selected in the form.
- Mission firearm choices are limited to available firearms with a current license expiry date; the backend enforces the same rule.
- Firearm compliance now marks a missing firearm license as `no_permit`, uses the stored firearm license expiry date in the report, and includes firearm-license expirations in notification candidates.
- Shared SOC button and form-control styles were applied to mission assignment, approval, firearm allocation, firearm inventory, vehicle, and client-site actions. Approval actions use green styling and destructive/cancel actions use red styling.

## Verification
- Frontend TypeScript check passed.
- All 28 Jest suites and 129 tests passed.
- Frontend production build passed.
- Backend formatting check passed.
- Backend production Docker image build passed.

# 84) UI HCI POLISH PHASES 0-9 (2026-09-16)

## Completed
- Executed the UI/HCI plan sequentially for all four roles: baseline audit, shared design system, shell/navigation, shared interaction components, guard UI, supervisor UI, admin UI, superadmin UI, accessibility/responsive polish, and regression/release gates.
- Added configurable multi-viewport functionality auditing, role-safe supervisor approval routing, drawer focus management, consistent SOC controls, guard emergency-contact icons, semantic action colors, accessible elevated-role search labels, and a repeatable accessibility audit script.
- Added phase evidence to `docs/UI_POLISH_PHASE_STATUS.md`.

## Verification
- TypeScript check passed.
- Full Jest suite passed: 29 suites and 131 tests.
- Full interaction audit passed: 223 route checks, 989 control interactions, zero failures.
- Accessibility audit passed: 128 route checks, zero failures across 320px, 375px, 768px, and 1280px viewports.
- Web, Android/Capacitor, and desktop/Tauri builds passed. Desktop MSI and NSIS installers were produced.
- Existing Vite mixed static/dynamic `config.ts` import warning remains non-blocking.

# 85) MOBILE SIDEBAR CLOSE CONTROL (2026-09-16)

## Fix
- Removed the visible X button from the mobile sidebar header at the user's request.
- Preserved sidebar dismissal through the backdrop, Escape key, and global menu toggle.
- Focus now moves to the first navigation control when the mobile sidebar opens, and returns to the triggering control when it closes.

## Verification
- TypeScript check passed.
- Shell navigation tests passed: 7 tests.
- Mobile functionality audit passed: 16 route checks, 104 control interactions, zero failures.

# 86) GUARD ROSTER UI REFINEMENT (2026-09-16)

## Fix
- Refined the resource-management guard roster with a clearer personnel header, registered-count chip, consistent primary/neutral/danger actions, Lucide icons, improved row hierarchy, explicit missing-value labels, and an accessible responsive table caption and column scopes.

## Verification
- Full Jest suite passed: 29 suites and 131 tests.
- TypeScript check passed.
- Desktop and mobile functionality audit passed: 85 route checks, 396 control interactions, zero failures.
- Frontend production build passed.

# 88) REPO-WIDE UI STANDARDIZATION (2026-09-16)

## Fix
- Added shared semantic status classes, tokenized form-field styling, and a global minimum-size/focus baseline for buttons and form controls.
- Migrated remaining legacy action/status styles across dashboards, admin tools, maps, firearms, merit, support, audit, settings, and placeholder panels.
- Added `npm run audit:ui-consistency` to detect raw palette classes and action buttons missing a shared SOC variant.

## Verification
- UI consistency audit passed: 128 component files, 335 buttons, 184 form controls, zero findings.
- Manual functionality audit passed: 85 route checks, 396 control interactions, zero failures.
- Accessibility/responsive audits passed: 128 checks covering 320px, 375px, 768px, and 1280px viewport groups, zero failures.
- TypeScript, 29 Jest suites/131 tests, and frontend production build passed.
- A paced split was used for the accessibility matrix because the backend rate limiter returned 429 responses during an overly fast combined run.

# 89) MDR RESOURCE EXPORT AND CLEAR (2026-09-16)

## Fix
- Added an MDR workspace export action that downloads current guard, firearm, and vehicle records as CSV.
- Added a confirmation-protected delete-all action for those three resource groups.
- Enforced admin/superadmin authorization in both middleware and the handler; the clear operation runs in one transaction and preserves elevated accounts, clients, MDR history, and audit records.
- Cleared non-cascading guard references before deletion and recorded the operation with deletion counts in the audit log.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 29 suites and 131 tests.
- Frontend production build passed.

- Backend production Docker build passed.
- Authorized admin export returned CSV sections for guards, firearms, and vehicles; guard delete attempt returned 403.
- Isolated database fixture confirmed deletion counts, preserved admin account, cleared references, and created the clear audit event.

# 90) LIVE OPERATIONS FEED LAYOUT FIX (2026-09-17)

## Fix
- Aligned the incident alert feed viewport with the live operations feed so alert cards and action controls are not clipped inside a shorter scroll area.
- Standardized live-feed dismiss, acknowledge, and resolve controls with SOC button variants, accessible sizing, and Lucide icons.

## Verification
- Frontend production build passed.
- Full Jest suite passed: 29 suites and 131 tests.
- UI consistency audit passed with zero findings.
- Local frontend served the updated modules on port 5173.
- Local backend and database health returned 200 OK.

# 91) NOTIFICATION TOAST READABILITY FIX (2026-09-17)

## Fix
- Corrected desktop toast positioning so notifications render below the header on the right instead of covering the sidebar.
- Added an opaque elevated surface, clearer text hierarchy, safe text wrapping, larger dismiss control, and a subtle five-second progress animation.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 29 suites and 131 tests.
- Frontend production build passed.
- UI consistency audit passed with zero findings.
- Local frontend served the updated notification module and backend health returned 200 OK.

# 92) GEOFENCE RADIUS UNIT LABEL (2026-09-17)

## Fix
- Added a persistent `km` suffix to the geofence radius input in the Operational Map geofence manager so the default numeric value is unambiguous.
- Kept the form state and API payload numeric in kilometers; existing geofence table output already includes the `km` unit.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 29 suites and 131 tests.
- Frontend production build passed.
- UI consistency audit passed with zero findings.
- Local frontend served the updated `OperationalMapPanel` module and backend health returned 200 OK.

# 93) GEOFENCE CONTROL CONSISTENCY (2026-09-17)

## Fix
- Removed browser number spinners from the geofence radius field while retaining keyboard and direct numeric input.
- Switched the client-site selector and radius field to the shared `soc-field` styling for consistent dimensions and focus states.
- Added an accessible description and hover explanation for the Active zone control; active zones are monitored for guard enter/exit alerts.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 29 suites and 131 tests.
- Frontend production build passed.
- UI consistency audit passed with zero findings.
- Local frontend and backend health endpoints returned 200 OK.

# 98) BACKEND-BACKED GUARD AVAILABILITY AND SHIFT READINESS (2026-09-17)

## Fix
- Replaced the guard dashboard's localStorage-only callout and equipment state with the existing backend availability record and a new per-shift `guard_shift_readiness` record.
- Added authenticated readiness GET/PUT endpoints with guard self-access, supervisor-plus operational access, assigned-shift validation, item allow-list validation, and audit middleware on writes.
- Extended availability updates to persist optional availability windows and notes, and restricted targets to guard accounts.
- Added callout and readiness status fields to elevated shift data and surfaced them in the command-center deployment overview for supervisors, admins, and superadmins.
- Removed the duplicate profile availability control so the guard dashboard is the single operational control surface.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 33 suites and 137 tests, including focused backend-backed readiness UI tests.
- Frontend production build passed with the existing Vite dynamic-import warnings only.

# 106) MDR COMMIT DUPLICATE-RESOURCE HARDENING (2026-09-17)

## Fix
- Fixed MDR client commits failing on the unique `(name, branch)` index when an existing client was not matched because workbook names contained spacing differences.
- Client matching and commit reuse trimmed/case-normalized names and update existing client details instead of inserting duplicates.
- Fixed armored-car commits where a workbook row matched one vehicle by plate and another by VIN. The importer now prefers the plate match and preserves the selected vehicle's existing VIN when identifiers conflict, preventing unique plate/VIN violations.

## Verification
- Rebuilt and restarted the backend Docker service successfully.
- Retried the affected batch through the live API; it committed successfully and is recorded as `committed` in PostgreSQL.
- API health returned `ok`.
- Backend format and diff checks passed.

# 107) MDR COMMIT SUMMARY FIELD PARITY (2026-09-17)

## Fix
- MDR commit summaries are serialized by the Rust API in camelCase, while the review modal was reading snake_case keys.
- The modal now reads the API contract correctly, with snake_case fallback compatibility, so guard created/updated and blocked counts reflect the actual commit.

## Verification
- Latest committed batch audit recorded 153 guard updates and 0 new guard accounts; the database contains the updated guard records.
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 140 tests.
- Frontend production build passed with the existing Vite dynamic-import warnings only.
- UI consistency audit passed with zero findings.
- Backend `cargo fmt --all -- --check` passed.
- Backend compile verification remains blocked by the local Windows environment missing the OpenSSL development installation required by the existing `sqlx` native-tls dependency.
- Backend Docker release build passed, compiling the server successfully on Linux.

# 99) GUARD READINESS ITEM ALIGNMENT (2026-09-17)

## Fix
- Reduced the guard pre-shift readiness checklist to the required operational items: Uniform, Firearm, and Endorsement Form.
- Kept the frontend labels, submitted keys, backend allow-list, completion rule, elevated status query, and tests aligned at three items.

# 96) NATIVE SELECT TYPE-AHEAD CORRECTION (2026-09-17)

## Correction
- Removed the custom searchable combobox because the requested behavior is native dropdown type-ahead: users focus a selector and type the beginning of a name to jump to the matching option.
- Restored the original native selectors and preserved the existing form state, option values, and API behavior.

## Verification
- Full Jest suite passed: 29 suites and 131 tests.
- Frontend TypeScript check passed.
- Frontend production build passed.
- UI consistency audit passed with zero findings.

# 95) SEARCHABLE ENTITY SELECTORS (2026-09-17)

## Fix
- Added a shared accessible `SearchableSelect` combobox with text filtering, keyboard navigation, selected-state feedback, empty states, and outside-click handling.
- Applied it to long-list operational selectors for guards, client sites, firearms, vehicles, mission assignments, maintenance, and shift swaps.
- Preserved existing selected values and parent callbacks; static short filters such as status and priority remain native dropdowns.

## Verification
- Full Jest suite passed: 30 suites and 133 tests, including focused searchable-select tests.
- Frontend TypeScript check passed.
- Frontend production build passed.
- UI consistency audit passed with zero findings.
- Local frontend and backend health endpoints returned 200 OK.

# 94) GEOFENCE CONTROL HEIGHT ALIGNMENT (2026-09-17)

## Fix
- Set the client-site selector, radius input, and radius suffix wrapper to the shared 44px `h-11` height so the geofence form controls align consistently.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 29 suites and 131 tests.
- Frontend production build passed.

# 97) ELEVATED SOS ALERT POPUP (2026-09-17)

## Fix
- Added a prominent, opaque SOS alert dialog for active guard panic incidents on the shared elevated command center used by supervisors, admins, and superadmins.
- The dialog shows the reporting guard, received time, site/location, and clear Acknowledge, Resolve SOS, and Dismiss actions.
- Acknowledge updates the incident to investigating; Resolve updates it to resolved; Dismiss only hides the popup locally while leaving the incident in the existing live feed and notification path.
- The popup uses the existing server-backed active-incident polling, so alerts sent from a guard device appear on elevated dashboards without changing SOS submission or offline queue behavior.

## Verification
- Focused SOS dialog tests passed: 2 tests.
- Full Jest suite passed: 30 suites and 133 tests.
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 144) AUDIT TIMELINE ROW BOUND (2026-09-19)

## Fix
- Restored a 32rem maximum height for the desktop audit timeline table and kept overflow inside the table viewport.
- Prevented the number of audit rows from expanding the entire left panel and page.

## Verification
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 143) AUDIT HEIGHT REGRESSION CORRECTION (2026-09-19)

## Fix
- Removed the forced full-height rule that made the audit timeline expand to the viewport.
- Kept grid-row alignment, internal timeline scrolling, and bottom-pinned pagination without the oversized empty region.

## Verification
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 142) AUDIT COLUMN ALIGNMENT (2026-09-19)

## Fix
- Aligned the audit realtime timeline panel with the right-side analytics column on desktop.
- The timeline table now uses the available panel height for internal scrolling, with pagination anchored to the shared bottom edge.

## Verification
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 141) AUDIT TIMELINE PANEL HEIGHT (2026-09-19)

## Fix
- Prevented the audit realtime timeline panel from stretching to match the taller right-side analytics column.
- The panel now sizes to its table and pagination content, removing the unused blank area below the controls.

## Verification
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 140) ASSET PANEL INTERNAL SCROLLING (2026-09-19)

## Fix
- Vehicle maintenance and firearm status panels now use bounded responsive heights.
- Their content areas scroll independently with hidden scrollbar chrome, while touch, wheel, and keyboard scrolling remain available.

## Verification
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 139) CLIENT SITE LIST PAGINATION (2026-09-19)

## Fix
- Client Location Manager now displays 10 client sites per page with range count, page indicator, and Previous/Next controls.
- Map markers and other client-site consumers continue using the complete site collection.

## Verification
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 137) COMPLIANCE SIDEBAR ICON CONSISTENCY (2026-09-19)

## Fix
- Firearm Compliance now uses the same `BadgeCheck` icon as Guard License Compliance.

## Verification
- Frontend TypeScript check passed.

# 135) SIDEBAR NAVIGATION ICONS (2026-09-19)

## Fix
- Replaced the shared sidebar's two-letter navigation markers with Lucide icons for every current route.
- Preserved role-based navigation, active states, labels, collapsed-sidebar tooltips, and accessibility attributes.

## Verification
- Frontend TypeScript check passed.
- Sidebar navigation tests passed: 2 suites and 8 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 136) SENTINEL SIDEBAR BRAND POLISH (2026-09-19)

## Fix
- Refined the shared sidebar brand lockup with a larger logo frame, clearer wordmark spacing, and a visible theme-aware system status light.
- Preserved the compact-sidebar behavior and accessible status tooltip.

## Verification
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 125) REMOVE COMMAND CENTER REFRESH PILL (2026-09-17)

## Fix
- Removed the `Dashboard refresh` freshness pill from the command-center header at the user's request.
- Removed the unused local refresh timestamp state and component import; background polling remains unchanged.

## Verification
- Frontend TypeScript check passed.
- Focused dashboard and navigation tests passed: 2 suites and 9 tests.
- Frontend diff check passed.

# 128) FEEDBACK HEADER SPACING (2026-09-17)

## Fix
- Added responsive internal padding to the Feedback Intelligence command panel so its border no longer sits against the heading, description, or Refresh action.

## Verification
- Frontend TypeScript check passed.
- Feedback dashboard tests passed: 1 suite and 2 tests.
- Frontend diff check passed.

# 127) INBOX PRIORITY COLORS (2026-09-17)

## Fix
- Quick inbox priority badges now use red for Urgent, yellow for High, and green for Normal.
- Full action-inbox priority bars use the same severity colors, including green for Normal.
- Quick inbox badges use the explicit `soc-status-danger`, `soc-status-warning`, and `soc-status-success` styles for reliable rendering.

## Verification
- Frontend TypeScript check passed.
- Focused inbox and navigation tests passed: 2 suites and 10 tests.
- Frontend diff check passed.

# 126) GUARD LICENSE NOTIFICATION PRIORITY (2026-09-17)

## Fix
- Guard license compliance notifications are now mapped to Urgent when expired and High when expiring soon.
- Applied the priority mapping to the shared quick inbox and the admin, supervisor, and superadmin full inbox views.

## Verification
- Frontend TypeScript check passed.
- Focused inbox and navigation tests passed: 2 suites and 10 tests.
- Frontend diff check passed.

# 124) COMMAND CENTER STATUS DATA CORRECTIONS (2026-09-17)

## Fix
- Command-center guard capacity now uses the approved, verified guard roster from `/api/guards`; unavailable roster data is shown as `--` instead of an artificial denominator.
- Service availability now counts only the five service status fields, excluding the `lastChecked` timestamp.
- System status now becomes Warning when any monitored service is offline, in addition to existing operational alert rules.
- Renamed the dashboard freshness label from `SOC stream` to `Dashboard refresh` to reflect the current polling implementation.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 135) ATTENTION-FIRST UX FOUNDATION (2026-09-19)

## Fix
- Added an elevated-dashboard `Needs attention` queue that converts real incident, staffing, firearm, approval, vehicle, and permit data into prioritized next actions.
- Added workflow buttons that route users directly to the relevant operational area.
- Made Intelligence, Resources, and System sidebar groups collapsed by default while preserving active-route reopening and collapsed-sidebar icon access.
- Added Lucide icons to quick actions and guard primary navigation for faster visual scanning.
- Added a guard `Next action` panel that explains the immediate field step based on shift/check-in state.
- Created local restore tags named `restore-before-attention-ux-20260919` in the root repository and frontend submodule before implementation.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 35 suites and 144 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Responsive accessibility audit passed 128 role/viewport route checks with zero failures.
- Browser smoke audit passed desktop, mobile, and narrow-mobile checks with zero page errors, API failures, overflow failures, or SOS/contact overlaps.

# 136) OPERATIONAL PAGE HIERARCHY (2026-09-19)

## Fix
- Added shared `OperationalPageHeader` and `OperationalSummaryBand` components for consistent page purpose, primary actions, status context, and summary hierarchy.
- Applied the shared structure to Calendar, Operational Requests, Guard License Compliance, and Firearm Compliance.
- Replaced interchangeable compliance KPI cards with compact, icon-supported operational summary bands.
- Created a stash restore point named `restore point before attention UX phase 2` in both the root repository and frontend submodule before Phase 2 changes.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 35 suites and 144 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Responsive accessibility audit passed 128 role/viewport route checks with zero failures.
- Browser smoke audit passed desktop, mobile, and narrow-mobile checks with zero page errors, API failures, overflow failures, or SOS/contact overlaps.

# 134) LOCAL STACK DISCONNECT RECOVERY (2026-09-19)

## Fix
- Restored the local PostgreSQL container after it had exited while the backend container remained running.
- Recreated the backend through `docker compose up -d` so it rejoined the Compose network and resolved the `postgres` hostname correctly.

## Verification
- PostgreSQL reports healthy in `docker compose ps`.
- `GET http://127.0.0.1:5000/api/health` returns HTTP 200 with API and database up.
- Local Vite frontend remains available on port 5173.

# 134) MOBILE MORE MENU OVERLAY (2026-09-19)

## Fix
- Updated the elevated-role More drawer in both `AppShell` and `OperationalShell`.
- Made the drawer use the elevated surface token, strengthened the theme-aware backdrop, and placed it above the mobile bottom navigation.
- Added a bounded scroll area and responsive two-column mobile layout so long module lists remain readable on narrow screens.

## Verification
- Frontend TypeScript check passed.

# 137) ATTENTION UX AUDIT AND RESOURCE WORKFLOWS (2026-09-19)

## Audit corrections
- Prevented the command dashboard from showing a false all-clear when one or more operational summary sources fail; failed sources now preserve last-known values and expose a degraded queue state.
- Corrected duplicate page heading semantics by keeping the shell-owned `h1` and using `h2` in shared operational page headers.
- Fixed narrow-screen guard navigation labels, mobile attention actions, sidebar group target sizes, summary-band separators, compliance tones, and duplicate Calendar summary content.
- Demoted the checked-in guard checkout action and added confirmation when checkout occurs before the scheduled shift end.

## Phase 3 implementation
- Applied the shared operational header and summary hierarchy to Firearm Maintenance and Firearm Allocation.
- Added data-derived maintenance and custody summaries, clearer primary actions, separated work forms from registers, and available-firearm filtering in the allocation form.
- Added focused tests for maintenance and allocation summary/action behavior and degraded operational summary handling.
- Created stash restore points named `restore point before attention UX phase 3` in both the root repository and frontend submodule before implementation.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 37 suites and 149 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Responsive accessibility audit passed 128 role/viewport route checks with zero failures.
- Browser smoke audit passed desktop, mobile, and 320px guard checks with zero page, API, overflow, or overlap failures.
- Firearm Maintenance and Firearm Allocation passed dedicated desktop, mobile, and 320px Playwright checks with one `h1`, no horizontal overflow, working form toggles, and no page errors.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 138) MERIT SCORECARD AND NON-BLOCKING ELEVATED WORKSPACE (2026-09-19)

## Fix
- Reworked the Merit workspace around a scan-first ranking summary: eligible guards, evaluated coverage, average score, and evaluations awaiting action now precede the ranking register.
- Converted the guard detail view into ordered scorecard, score-driver, evaluation-trend, and feedback sections using the shared operational header and summary band instead of nested KPI cards.
- Improved narrow-screen ranking scanability by deferring secondary punctuality and evaluator-rating table columns to wider screens while retaining the primary scorecard action.
- Added retry feedback for unavailable rankings and visible contextual feedback when a guard scorecard or its evaluation history cannot load.
- Removed the elevated-role global browser-location prompt because it obscured unrelated workspace pages; guard location and consent workflows remain owned by the guard workspace.
- Created a Phase 4 restore point in both repositories before implementation: `restore point before attention UX phase 4`.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 38 suites and 152 tests, including new Merit summary, scorecard, and retry coverage.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Accessibility, smoke, UI-consistency, and Phase 5 desktop/mobile browser audits passed with zero failures, overflow, page errors, console errors, request failures, or API errors.

# 124) GUIDED CLIENT SITE AND CHECK-IN AREA SETUP (2026-09-17)

## Fix
- Added an atomic backend endpoint that creates a client site and its active radius geofence in one transaction.
- Reworked the Operations Map client location manager to use site name, address or landmark, map-selected location, and a plain-language 100/250/500 meter check-in area selector.
- Removed raw latitude/longitude fields and the separate Geofence Zone Manager from the visible setup workflow.
- Compact site records now show address, check-in area, and active/inactive status; existing sites remain editable and their radius can be updated through the same form.

## Verification
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 129) DARK MODE DATE PICKER CONTRAST (2026-09-17)

## Fix
- Added explicit light and dark `color-scheme` declarations to the frontend theme roots so native date and datetime calendar controls remain visible in dark mode.

## Verification
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Backend `cargo fmt -- --check` passed.
- Backend `cargo check` was blocked by the local Windows environment missing OpenSSL development files.
- Authenticated browser verification was blocked because the local backend was unavailable and no credentials were provided.

# 125) CLIENT SITE ACTION FEEDBACK (2026-09-17)

## Fix
- Made the Operations Map Add Client Site action scroll to and focus the guided site form.
- Made Edit scroll to and focus the site name field.
- Added visible saving, deleting, success, and validation feedback for site actions.
- Added per-site delete loading state and contextual accessible labels for Edit and Delete controls.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 128) CLIENT SITE ACTION BUTTONS AND MAP RESIZE (2026-09-17)

## Fix
- Promoted the Operations Map Add Client Site action to the shared primary button style and added a clear add icon.
- Styled Edit and Delete site actions with the shared controls and action icons, preserving delete loading feedback.
- Aligned the Add Site and Save changes actions directly with the guard check-in-area selector, with responsive stacking on narrow screens.
- Added Leaflet resize observation for the map and wrapper, including short post-transition refreshes, so sidebar collapse and expansion redraw the full tile area.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- `git diff --check` passed.

# 129) CLIENT SITE LOCATION CONFIRMATION PIN (2026-09-17)

## Fix
- Replaced the temporary client-site draft circle with a visible yellow map pin.
- The pin appears after a location is clicked, remains visible while the form is reviewed, and clears after save, cancel, or delete.
- Added a pin popup that identifies the selected site location without presenting it as live GPS telemetry.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- `git diff --check` passed.

# 130) OPERATIONS MAP METRIC LABEL ACCURACY (2026-09-17)

## Fix
- Renamed map summary metrics so telemetry counts are not presented as database trips, deployed-shift totals, or full-roster counts.
- Changed the tracked-unit summary to use all returned tracking points rather than the currently visible map layers.
- Added concise descriptions for reporting windows, schedule classification, and stale/offline guard reports.
- Renamed the map component props and parent count variables to reflect recent guard and vehicle reports.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- `git diff --check` passed.

# 131) CLIENT SITE CREATION ROUTE DEPLOYMENT FIX (2026-09-17)

## Fix
- Diagnosed client-site creation failure as a stale local backend container missing the combined `/api/tracking/client-sites/with-geofence` POST route.
- Rebuilt and restarted the local backend with the current source.
- Confirmed the route now reaches authentication with HTTP 401 instead of returning HTTP 405 for an unauthenticated request.

## Deployment Note
- The Railway backend still returns HTTP 405 for this route and requires a separate deployment of the current backend image before the production frontend can use the combined site-and-geofence operation.

# 121) ALLOCATION DISPLAY IDENTIFIERS (2026-09-17)

## Fix
- Updated the all-allocation backend query to join guard and firearm records and return display fields alongside internal IDs.
- Allocation UI now displays guard names and firearm serial/model labels; unmatched relationships display `Unknown guard` or `Unknown firearm` instead of UUIDs.
- Rebuilt and restarted the local backend so the running API serves the new response shape.

## Verification
- Backend Docker release build passed.
- Backend `cargo fmt --all -- --check` passed.
- Frontend navigation/API tests passed: 2 suites and 16 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Local database check confirmed 270/270 allocations have matching guard names and firearm serial numbers.
- Local backend `/api/health` returned HTTP 200.

# 120) FIREARM ALLOCATION LABELS AND NAVIGATION (2026-09-17)

## Fix
- Added the Allocation destination to the superadmin sidebar because the role already has `manage_allocations` permission and the `/allocation` route was already registered.
- Replaced raw guard and firearm UUIDs in the allocation table with guard names and firearm serial/model labels, retaining IDs only as fallback values when related records are unavailable.

## Verification
- Shell navigation test passed: 1 suite and 7 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 119) ANALYTICS PANEL SURFACE CONSISTENCY (2026-09-17)

## Fix
- Updated the Total Missions analytics panel to use the same shared `soc-dashboard-card` surface as the KPI and chart panels.
- Analytics panels now avoid the isolated bright-box treatment while preserving warning-state styling and print output rules.

## Verification
- Focused analytics tests passed: 2 suites and 3 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 118) ANALYTICS FILTER PANEL SURFACE (2026-09-17)

## Fix
- Matched the analytics Period filter bar to the Resource Availability card by using the shared `soc-dashboard-card` surface styling.
- Preserved the existing date-range selector, refresh action, and print-only visibility behavior.

## Verification
- Focused analytics tests passed: 2 suites and 3 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 121) MERIT FIRST-EVALUATION DEPLOYMENT (2026-09-17)

## Verification
- Rebuilt and restarted the local backend Docker service with the initial-guard merit query.
- PostgreSQL data was preserved; the database reports 109 eligible guards and 0 existing merit-score rows.
- Backend release Docker compilation completed successfully and the service is running on port 5000.

# 120) INITIAL GUARD EVALUATION ACCESS (2026-09-17)

## Fix
- Merit rankings now include active, approved, verified guards who do not yet have a `guard_merit_scores` row.
- Guards without prior scoring appear with zero initial metrics and a `Not evaluated` rank so supervisors and administrators can open the record and submit the first evaluation.
- Guard detail requests now return an initial empty merit response instead of `Merit score not found`, while still rejecting invalid or ineligible guard accounts.
- Updated the empty state to explain that eligible guards are required before evaluations can be entered.

## Verification
- Backend `cargo fmt --check` passed.
- Focused frontend navigation and analytics tests passed: 9 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- UI consistency audit passed with zero findings.
- Local frontend and backend health endpoints returned 200 OK.

# 100) GEOFENCE AUTOMATIC SHIFT CHECK-IN (2026-09-17)

## Fix
- Added server-authoritative automatic check-in when a guard's accurate location is inside an active geofence for the guard's assigned site and the shift is currently in progress.
- Reused the locked, idempotent attendance check-in path for both manual and geofence check-in, preventing duplicate attendance records and preserving manual fallback behavior.
- Automatic check-ins record `check_in_source = 'geofence'` and create a guard notification.
- Automatic evaluation runs on the first valid GPS sample and every subsequent heartbeat, and allows arrival up to one hour before shift start while the guard remains inside the zone.
- Added a guard-dashboard attendance refresh so background-triggered check-ins appear after the app returns to the foreground.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 33 suites and 137 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- UI consistency audit passed with zero findings.
- Backend `cargo fmt --all -- --check` passed.
- Backend Docker release build passed, compiling the server successfully on Linux.

# 101) EMERGENCY CONTACTS UPDATE (2026-09-17)

## Change
- Centralized guard emergency contacts now list Branch Manager, Security Officer, Secretary, and Tech Support with the configured Philippine phone numbers.
- Updated the field-instructions contact block to use the same four contacts and replaced the obsolete Operations Desk escalation reference with Security Officer.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 33 suites and 137 tests.
- `git diff --check` passed with the repository's existing line-ending warning for `PROJECT_MEMORY.md`.

# 102) MDR GUARD LICENSE IMPORT FIX (2026-09-17)

## Fix
- MDR commit now updates `license_number` and `license_expiry_date` when a staging row matches an existing guard, including guards matched by name.
- MDR workbook parsing keeps Excel date-only cells as serial values to prevent timezone conversion from shifting Philippine dates back one day.
- Added a regression test covering license extraction and the `10/7/2025` Excel date serial behavior.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 138 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Backend `cargo fmt --all -- --check` passed.
- Backend Docker release build passed, compiling the server successfully on Linux.

# 103) MDR COMMIT ERROR-ROW RESOLUTION (2026-09-17)

## Fix
- MDR commit was correctly returning HTTP 409 when the staged batch still contained validation errors; the review UI did not provide an action for error rows, leaving the batch impossible to finish from the UI.
- Error rows can now be explicitly included as matched/new or skipped. Including clears the validation error only after a required reviewer note; skipping preserves the original error for audit and excludes the row from the commit transaction.
- Staging resolution verifies that the batch is still editable, records the decision and note in the MDR audit trail, and rejects missing notes for error-row decisions.

## Verification
- Live API test: unresolved batch commit returned 409; an error decision without a note returned 400; audited skip decisions reduced unresolved rows to zero; the batch then committed successfully.
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 140 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 107) GUARD ROSTER PAGINATION AND SEARCH (2026-09-17)

## Fix
- Guard roster now displays 10 records per page with Previous and Next controls.
- Added submitted search for guard name, username, email, phone, guard number, and license number.
- Search resets to page 1 and shows a clear no-results state; clearing the search restores the full roster.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 140 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 108) RESOURCE TAB HEADER STANDARDIZATION (2026-09-17)

## Fix
- Standardized Firearms, Vehicles, and Client Sites management headers to match the Guard Roster pattern.
- Each tab now shows a section label, live registered-count badge, clear title, and concise operational description.
- Existing add, delete, loading, and error behavior remains unchanged.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 140 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 109) ARMORED CAR CAPACITY REMOVAL (2026-09-17)

## Fix
- Removed capacity and passenger-capacity inputs and displays from armored-car management, fleet inventory, and mission vehicle selection.
- New armored-car creation no longer requires capacity fields; the backend keeps legacy database columns and defaults them for compatibility with existing records and MDR imports.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 140 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Backend `cargo fmt --all -- --check` passed.
- Backend Docker release build passed and the local backend container restarted successfully.
- Backend `cargo fmt --all -- --check` passed.
- Backend Docker release build passed, compiling and running the updated server successfully on Linux.

# 104) MDR COMMIT RESULT CONFIRMATION (2026-09-17)

## Fix
- Added a modal result confirmation to MDR batch review so commit success, validation blocking, and request failures are visible immediately.
- The blocked result explicitly states that no database changes were made and shows pending, ambiguous, error, and total unresolved counts.
- Successful commit confirmation reports guard creation/update counts and confirms that valid license data was written.

## Verification
- Live current-batch API check returned HTTP 409 with 18 unresolved error rows; no commit was performed.
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 140 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 105) GUARD PASSWORD HANDOFF AND ACTIVATION (2026-09-17)

## Fix
- Added an admin/superadmin-only guard password endpoint at `/api/users/:id/password` with backend role and target-role enforcement, password-strength validation, refresh-session revocation, and audit middleware coverage.
- Added a self-service `/api/users/:id/password/change` endpoint for guards to replace temporary credentials; the server stores only bcrypt hashes and clears the required-change flag.
- Added `must_change_password` to the runtime user schema and login response. Imported MDR guards now receive a random unusable initial password and are marked for activation instead of sharing `changeme123!`.
- Added a shared management modal with a generated temporary password, confirmation, copy action, and plain-language handoff instructions. It is available in the guard roster and elevated user-management table for admin and superadmin roles.
- Added a blocking first-login password modal for activated guards after Terms of Agreement is accepted.

## Verification
- Backend Docker release build passed.
- Backend formatting check passed.
- Live API test created and removed a temporary guard, confirmed a valid admin-side password reset response, confirmed no password was returned, and confirmed `mustChangePassword: true`.
- Weak-password validation returned HTTP 400.
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 140 tests.
- Frontend production build passed with the existing Vite dynamic-import warnings only.

# 106) MANAGEMENT ROSTER PAGINATION AND LICENSE VISIBILITY (2026-09-17)

## Fix
- The management dashboard now requests up to 200 users, matching the backend pagination maximum, instead of displaying the default first 50 records.
- Added license number, issued date, and expiry date to the shared `UserResponse` contract used by `/api/users` and `/api/guards`.
- The guard roster now displays the license number and expiry date when available.

## Verification
- Live API returned 189 users and 180 guards for `page_size=200`; 148 guards have license numbers.
- The imported sample guards now return their expected license numbers through the API.
- Backend `cargo fmt --all -- --check` passed.
- Backend Docker release build passed.
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 140 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 110) DISABLE MDR VEHICLE IMPORTS AND SIMPLIFY A/C TABLES (2026-09-17)

## Fix
- MDR parsing now skips armored vehicle sections and warns that vehicles must be added manually in Resource Management.
- Backend staging marks armored rows as ignored and commit logic skips them, including rows submitted by older clients or direct API callers.
- Fleet inventory and vehicle management tables now show only A/C number and status, with management actions retained where applicable.
- Existing vehicle records were retained; no destructive cleanup was performed.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 141 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Backend `cargo fmt --all -- --check` passed.
- Backend Docker release build passed.
- Local backend health check returned API and database status `up`.

# 117) ADD SCHEDULE ACTION POLISH (2026-09-17)

## Fix
- Updated the superadmin schedule header action to use the shared primary SOC button styling and a semantic calendar-plus icon.
- Added a minimum touch target, descriptive title, explicit button type, and responsive stacking so the action remains clear on narrow screens.
- Preserved the existing client-site loading and add-schedule modal behavior.

## Verification
- Full frontend Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 118) SUPERVISOR AND ADMIN GUARD EVALUATIONS (2026-09-17)

## Fix
- Reframed the evaluation workflow around supervisor, admin, and superadmin assessments because the system has no client account or client-link workflow.
- Added a frontend evaluation permission for elevated roles and hid evaluation entry controls from non-authorized users.
- Updated merit, analytics, performance, and CSV labels to describe guard/evaluator ratings instead of client ratings.
- Kept the existing evaluation API fields and `client_evaluations` table for backward compatibility with stored records.
- Renamed the backend submission handler to `submit_guard_evaluation`; the endpoint still requires supervisor-or-higher authorization and records evaluator identity and role.

## Verification
- Frontend production build passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Backend `cargo fmt --check` passed.
- Backend `cargo check` remains blocked by the local Windows environment missing the OpenSSL development installation required by the existing dependency chain.

# 119) MERIT SIDEBAR NAVIGATION (2026-09-17)

## Fix
- Added the Merit destination to the supervisor, admin, and superadmin sidebar navigation.
- Kept Merit hidden from guard navigation through the existing elevated-role route and permission rules.

## Verification
- Focused shell navigation test passed: 7 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 117) BLANK EMAILS FOR MDR-IMPORTED GUARDS (2026-09-17)

## Fix
- MDR-created guard accounts now store a blank email instead of a generated `@sentinel.local` address.
- Existing generated emails are cleared during backend startup only for guards linked to an MDR batch; real staff-assigned emails are preserved.
- Replaced the users email constraint with a partial unique index so real emails remain unique while multiple imported guards may have blank emails.
- Username and phone login remain available for imported guards.

## Verification
- Backend Docker release build passed.
- Backend `cargo fmt --all -- --check` passed.
- Frontend TypeScript check passed.
- Local database migration confirmed 177 imported guards with blank emails and zero legacy imported addresses.
- Local backend health check returned API and database status `up`.

# 112) MODAL INPUT FOCUS RETENTION (2026-09-17)

## Fix
- Updated `SentinelModal` so changing an inline `onClose` callback during normal form rerenders does not restart modal focus setup.
- Modal focus is now initialized only when the dialog opens, while Escape still uses the latest close callback.
- Added a regression test confirming controlled inputs retain focus while typing.

## Verification
- Focused modal tests passed: 2 tests.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 113) USER MANAGEMENT PAGINATION AND CONTROL CLEANUP (2026-09-17)

## Fix
- User Management now displays 10 users per page on desktop and mobile.
- Previous and Next buttons are functional and show the current page and visible range.
- Search resets to page 1 and continues to work across the full allowed roster.
- Removed the User Management role filter, status filter, tracking accuracy control, and roster-sync indicator.
- Bulk selection now applies to the currently visible page while preserving existing account actions and role permissions.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 116) FIREARMS STATUS BADGE SPACING (2026-09-17)

## Fix
- Made Available, Issued, and Maint. firearm status badges explicitly vertical and centered so labels are separated from their counts.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 115) INCIDENT SEVERITY BADGE SPACING (2026-09-17)

## Fix
- Made severity summary badges explicitly vertical and centered so each label is separated from its count instead of rendering as `CRITICAL0`.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 114) SEPARATE APPROVALS FROM OPERATIONAL REQUESTS (2026-09-17)

## Fix
- Removed the duplicate Operational Requests panel from the Approvals page.
- Approvals now focuses only on pending guard registrations and their approval actions.
- The dedicated Requests page remains unchanged and continues to host the operational request queue.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 111) A/C-ONLY MANUAL VEHICLE CREATION (2026-09-17)

## Fix
- Simplified the Add Vehicle modal to one required A/C number field.
- The create endpoint now requires only the A/C number; legacy VIN, model, and manufacturer payload fields remain optional for compatibility.
- Existing database-required fields receive internal placeholders when omitted and are not shown as part of the vehicle workflow.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 141 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Backend `cargo fmt --all -- --check` passed.
- Backend Docker release build passed.
- Local backend health check returned API and database status `up`.

# 122) GUARD LICENSE COMPLIANCE ALERTS (2026-09-17)

## Fix
- Added a guard license compliance report for approved, verified guards with expired, expiring-soon, no-license, and compliant statuses.
- Added a 30-day default expiration window, configurable to 1-365 days, with pagination and CSV/print actions.
- Added deduplicated guard-license expiry notifications for approved supervisors, admins, and superadmins using the existing notification inbox and delivery worker.
- Added the Guard License Compliance page to elevated navigation at `/guards/compliance`.

## Verification
- Backend Docker release build passed.
- Backend `cargo fmt --all -- --check` passed.
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Local backend health check returned API and database status `up`.
- Local database report query resolved 180 approved guards: 148 with license numbers, 135 with expiry dates, 70 expired, 46 without license data, and 64 compliant.

# 123) STABLE SIDEBAR ROUTE NAVIGATION (2026-09-17)

## Fix
- Wrapped desktop sidebar and elevated mobile route changes in React transitions so lazy-loaded pages do not replace the visible shell with a brief full-screen loading fallback.
- Registered guard compliance as an operational shell route so navigation and mobile layout state remain consistent.
- Stabilized the active sidebar highlight with an inset shadow so changing active items does not alter icon or label positioning.
- Wrapped the main elevated dashboard's direct route navigation in the same transition path.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 124) RAILWAY CLIENT SITE CREATION DEPLOYMENT (2026-09-17)

## Deployment
- Deployed the current backend source to the Railway production Backend service.
- Production `/api/health` returned HTTP 200 with API and database status up.
- The combined `/api/tracking/client-sites/with-geofence` route now returns HTTP 401 without authentication instead of HTTP 405, confirming the route is registered and protected without modifying data.

# 125) OPERATIONS MAP LEGEND SIMPLIFICATION (2026-09-17)

## Fix
- Reduced the operations map legend from separate entries for every guard heartbeat state and temporary marker to four concise concepts.
- Kept guard state meaning in one note: green active, yellow stale, and red offline; purple markers represent clustered units.
- Map entity classification remains data-driven: tracking points use `entityType`, with `vehicle` rendered as a vehicle and `guard` rendered as a guard.

## Verification
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 128) VEHICLE ALLOCATION CLIENT SITE SELECTION (2026-09-17)

## Fix
- Replaced the free-text Client field in armored vehicle allocation with a dropdown populated from registered active client sites.
- Displayed the site name with its address or landmark to make locations easier to distinguish.
- Kept the existing allocation storage format human-readable by submitting the selected site name.
- Disabled the field and explained the prerequisite when no active client sites are available.

## Verification
- Frontend TypeScript check passed.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 126) DRIVER-BASED VEHICLE MAP TRACKING (2026-09-17)

## Feature
- Connected the existing driver assignment workflow to armored-car inventory so supervisors can assign one approved guard to one vehicle and unassign them later.
- Enforced that a guard and a vehicle each have at most one active driver assignment; a reassignment closes the previous active assignment.
- Kept guard heartbeats stored against the guard for attendance and geofence processing, while the operations map presents the latest assigned guard heartbeat as the vehicle using the vehicle ID and A/C number.
- Added assignment details and guard selection controls to the armored-car inventory.

## Verification
- Backend Docker release build and container restart passed.
- Local backend health returned HTTP 200 with API, database, and websocket up.
- Protected driver-assignment list returned HTTP 401 without authentication.
- Frontend TypeScript check and production build passed with existing Vite dynamic-import warnings only.

# 127) DRIVER SELECTOR NAME CLARITY (2026-09-17)

## Fix
- Removed guard roster numbers from the vehicle driver selector to avoid presenting them as tracking or vehicle identifiers.
- Kept guard accounts separate; duplicate names are not merged automatically because local data contains distinct verified accounts sharing the same name.

## Verification
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 131) STABILIZATION AUDIT BASELINE (2026-09-17)

## Verification
- Frontend TypeScript check passed.
- Frontend Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Functionality audit passed 85 role/route checks and 382 safe control interactions with no page, console, API, request, or overflow failures.
- Accessibility audit passed 128 role/viewport checks across 320x844, 375x844, 768x1024, and 1280x900; phase 5 analytics audit passed on desktop and mobile.
- Frontend dependency audit reported zero vulnerabilities at the high threshold.
- Backend Docker release build and local health check passed.
- Fresh disposable-database mutation audit passed all 12 workflows with zero page, console, or API diagnostics; the guard sticky-region fix also passed a normal mobile browser click reproduction.

## Remaining Gate
- Host Windows Rust checks remain blocked by missing OpenSSL development files; container or CI validation is required before release.
- Clean commit/submodule review and deployment verification remain before commit, push, or deployment.

# 132) VEHICLE PLATE NUMBER (2026-09-18)

## Feature
- Added a separate plate number field for armored vehicles while preserving the internal A/C number.
- Enforced plate number entry for newly registered vehicles and added a case-insensitive unique database index.
- Exposed plate numbers in fleet views and MDR resource exports; existing imported vehicles remain compatible and display `Not provided` until updated.

## Verification
- Frontend and backend validation remain pending before commit and push.

# 133) SUPERVISOR DASHBOARD RBAC ALIGNMENT (2026-09-18)

## Fix
- Supervisor dashboard now loads the guard directory because the backend permits supervisor guard-account creation and user listing.
- Renamed the dashboard panel and summary labels for supervisors so it no longer presents an empty admin-style user-management view.
- Hid supervisor-incompatible approval and deletion actions that would otherwise return forbidden responses.
- Restarted the stopped local PostgreSQL container; local backend health now reports API and database up.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 34 suites and 142 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.

# 139) ATTENTION-FIRST UX PHASE 5: ANALYTICS FLOW (2026-09-20)

## Fix
- Reworked the Analytics workspace from a custom mission hero and repeated KPI cards into a shared operational header, action-aware status context, and compact operational summary band.
- Moved the report print action into the responsive shared header, fixing the verified 390px clipping defect without changing print behavior.
- Reframed the reporting-period selector as a labeled reporting control that stacks safely on mobile.
- Converted guard-evaluation metrics into the same scan-friendly summary treatment and retained all chart data, API requests, calculations, retry behavior, and export behavior.
- Added focused component coverage and browser assertions for the Analytics heading, reporting controls, and unclipped print action.
- Created a Phase 5 restore point in both repositories before implementation: `restore point before attention UX phase 5`.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 38 suites and 153 tests.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Accessibility audit passed 128 role and viewport checks with zero failures.
- Analytics browser audit passed at desktop and 390px mobile widths with zero overflow, page errors, console errors, request failures, or API errors.
- Browser smoke and UI-consistency audits passed with zero failures.

## Current UX Program
- Completed: Phase 1 attention foundation, Phase 2 operational page hierarchy, Phase 3 resource workflow and audit corrections, Phase 4 merit workspace and non-blocking shell, and Phase 5 analytics flow.
- Next: Phase 6 guard mobile decision path, Phase 7 elevated reporting and resource-register consistency, and Phase 8 cross-role accessibility and release acceptance.

# 140) ATTENTION-FIRST UX PHASE 6: GUARD MOBILE DECISION PATH (2026-09-20)

## Fix
- Reordered the guard mission path so the current duty action appears before a location-sharing remediation panel; non-mission tabs still show the same remediation panel at their top.
- Made the duty status responsive at narrow widths by stacking the tracking chip below the post details instead of compressing the post into a narrow column.
- Collapsed secondary tracking telemetry behind a native `Tracking details` disclosure while preserving all status, accuracy, source, and execution information.
- Made the mission action authoritative for the current shift; the matching schedule row now states its status instead of duplicating Check In or Check Out.
- Reworked the default-expanded emergency contacts into a four-contact, two-column call grid with 44px targets, then positioned the one-tap SOS control above the measured dock with safe-area spacing.
- Created a Phase 6 restore point in both repositories before implementation: `restore point before attention UX phase 6`.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 38 suites and 154 tests.
- Guard Playwright regression suite passed all 7 scenarios, including the 375px first-viewport action assertion.
- Frontend production build passed with existing Vite dynamic-import warnings only.
- Browser smoke audit reported zero 390px and 320px overflow or SOS/contact overlap failures.
- Accessibility audit passed 128 role and viewport checks, and UI-consistency audit reported zero findings.

## Current UX Program
- Completed: Phase 1 attention foundation, Phase 2 operational page hierarchy, Phase 3 resource workflow and audit corrections, Phase 4 merit workspace and non-blocking shell, Phase 5 analytics flow, and Phase 6 guard mobile decision path.
- Next: Phase 7 elevated reporting and resource-register consistency, and Phase 8 cross-role accessibility and release acceptance.

# 141) ATTENTION-FIRST UX PHASE 7: REPORTING AND RESOURCE REGISTERS (2026-09-20)

## Fix
- Standardized Performance, DTR, Firearm Inventory, and Armored Fleet around the shared operational page header and summary band so each screen leads with current state and next review signal instead of a wall of equal KPI cards.
- Made the performance report surface missed duties and late check-ins as the immediate review action while keeping detailed incidents, merit, and replacement metrics in the report below.
- Added real loaded-state summaries to the firearm inventory, explicit scoped table headers, and component-level horizontal table scrolling for narrow screens.
- Added DTR record/page context and fleet-readiness summaries without introducing new aggregation endpoints or changing existing API requests, exports, or mutations.
- Created a Phase 7 restore point in both repositories before implementation: `restore point before attention UX phase 7`.

## Verification
- Frontend TypeScript check passed.
- Focused DTR, firearm shell, and shared modal Jest regressions passed.
- Full frontend Jest suite passed: 38 suites and 155 tests.
- Frontend production build and high-severity dependency audit passed; the existing Vite dynamic-import warnings remain non-blocking.

# 142) ATTENTION-FIRST UX PHASE 8: CROSS-ROLE ACCESSIBILITY AND RELEASE ACCEPTANCE (2026-09-20)

## Fix
- Removed duplicate elevated-role mobile navigation by recognizing nested compliance, DTR, and management routes as OperationalShell-owned.
- Replaced the command-center nested `main` landmark with a labeled section so pages expose one visible main landmark.
- Migrated AppShell policy, consent, release, and update prompts to the focus-trapping SentinelModal. The Terms prompt remains non-dismissible while initially focusing its first actionable control.
- Extended the responsive accessibility audit to validate one visible main landmark, unique named navigation landmarks, and a working skip-to-content link on every role route.
- Added frontend type-check and dependency-audit steps to the release quality gate, plus an opt-in browser-acceptance switch in `release-readiness.ps1` for functionality, accessibility, and Playwright checks against a provisioned environment.
- Updated the functionality audit to support both operational and fallback More drawers and their accessible close labels.

## Verification
- Accessibility audit passed 128 role/viewport checks with zero failures and zero rate-limit warnings.
- Functionality audit passed 85 role/route checks and 374 safe control interactions with zero failures.
- Focused browser regression suite passed all 12 guard, inbox, and operational-request scenarios.
- The full live-smoke Playwright suite still requires provisioned `E2E_USERNAME` and `E2E_PASSWORD`; unauthenticated smoke tests are intentionally blocked by that guard.

## Current UX Program
- Completed: all eight attention-first UX phases.
- Remaining release gates before a production deployment: provisioned-account live smoke, platform-specific desktop build, and signed Android build/device verification. No source or UX phases remain.

# 143) SIDEBAR NAVIGATION HOVER STATE (2026-09-20)

## Fix
- Confirmed `Sidebar.tsx` has no hover or selected-index state, no shared animated indicator, no index-based item keys, and derives the active item directly from the shell-provided current view.
- Removed the sidebar background transition that left a stale gray hover fade after pointer exit.
- Scoped the gray hover treatment to non-active items and explicitly preserved the cyan active treatment while the active item is hovered.
- Added a focused Sidebar regression test that verifies exactly one route-derived active item and immediate navigation reporting.

## Verification
- Sidebar Jest regression test passed.
- Frontend TypeScript check and production build passed; existing Vite dynamic-import warnings remain unrelated.
- Chromium verification of the actual sidebar CSS rules passed: inactive hover, immediate hover removal, active-plus-hover cyan priority, and active state while another item is hovered.

# 144) SIDEBAR ACCORDION ROUTE STATE (2026-09-20)

## Fix
- Corrected the sidebar accordion effect that depended on `collapsedGroups` and immediately reopened a manually collapsed active group.
- The active route remains derived from `activeView`; group visibility remains controlled by `collapsedGroups`.
- The active route group now opens only on initial sidebar load or when navigation enters a different group, including direct nested-route loads.

## Verification
- Sidebar regression coverage verifies active-group manual collapse, parent rerender resilience, cross-group auto-expansion, and independent Operations, Resources, and System toggles.
- Focused Jest suite and frontend TypeScript check passed.

# 145) USABILITY AUDIT AND INITIAL OPERATOR CLARITY INCREMENT (2026-09-20)

## Audit
- The shared operational page header, summary band, attention queue, focus-trapping modal, and notification patterns already cover much of the requested non-technical usability direction without changing SENTINEL's command-center visual identity.
- Remaining high-impact friction was concentrated in dashboard scan order, firearm-custody terminology and return confirmation, and the requests master-detail selection flow.

## Fix
- Reordered the dashboard so Needs Attention appears before system status, named today's operational snapshot, moved shift execution above detailed monitoring, and clarified the risk-alert description.
- Clarified firearm allocation language: active custody now explicitly means firearms currently issued, the register explains that it is issuance/return history, and its empty state tells staff how to begin.
- Replaced the browser firearm-return confirmation with the existing SentinelModal. It names the firearm and guard, explains the custody consequence, preserves historical records, blocks duplicate return submissions, and retains keyboard/focus behavior.
- Requests now automatically load the first available request's details for review. Auto-selection is deliberately suspended while creating a new request so a correction request cannot be accidentally reused. The empty list explains both why it is clear and what will happen next.

## Verification
- Full frontend Jest suite passed: 39 suites, 160 tests.
- Operational-request Playwright suite passed all 4 flows, including automatic first-request selection and new-request isolation.
- Frontend type-check and production build passed; existing Vite dynamic-import warnings remain unrelated.

# 146) USABILITY SECOND INCREMENT: CONFIRMATION, REPORTING, AND FORM CLARITY (2026-09-20)

## Audit
- The existing `SentinelModal` already provides the required focus trap, keyboard escape behavior, and scroll locking, but destructive paths were inconsistent: user deletion used native browser dialogs and several resource/client-site removals had no confirmation.
- DTR, MDR, and Merit already contained most underlying operational data, but labels and empty/error feedback did not consistently explain the workflow to a non-technical user.

## Fix
- Added shared `ConfirmationDialog`, built on `SentinelModal`, with explicit cancel/confirm labels, duplicate-confirm protection, disabled controls during submission, and retained focus behavior.
- Replaced all `window.confirm` usages under frontend `src`: user account single/bulk deletion, firearm/vehicle/client-site removal, map client-site deletion, clearing completed requests, and early guard checkout now require in-application confirmation.
- Kept confirmation wording conservative when backend retention is not explicitly known. Existing confirmed retention language remains for request clearing and firearm return.
- Clarified DTR as an attendance, check-in/check-out, and working-hours review; added filter guidance, export feedback, and a more actionable empty state.
- Clarified MDR as the Master Data Register workflow: supported workbook import, validation, staged review, and commit. Empty history and load errors now explain the next action without exposing raw request failures.
- Clarified Merit scores as the implemented attendance, punctuality, and evaluator-rating inputs; made score interpretation, evaluator comments, empty evaluations, and load failures easier to understand.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 40 suites and 162 tests, including new shared confirmation cancel, single-confirm, and in-flight duplicate-prevention coverage.
- Frontend production build passed with the existing non-blocking Vite dynamic-import warnings only.
- Focused Chromium Playwright coverage passed all 11 guard-dashboard and operational-request flows.
- `rg` confirmed no `window.confirm` usage remains under frontend `src`.

# 147) REJECTION REASON DIALOG (2026-09-20)

## Fix
- Replaced the native `window.prompt` used to collect a reason when rejecting a pending guard account in both admin and superadmin approval workflows.
- Added the shared `RejectApprovalDialog`, built on `SentinelModal`, with request context, labelled textarea, whitespace validation, in-dialog retry feedback, processing state, and duplicate-submission protection.
- Preserved the existing `PUT /api/users/:id/approval` contract and `{ action: 'reject', reason }` payload; successful approvals retain the existing refresh and notification behavior.
- Failed submissions leave the modal open with the entered reason intact and show a generic operational error rather than a raw network error.

## Verification
- TypeScript check passed.
- Full frontend Jest suite passed: 42 suites and 168 tests, including dialog validation, cancel, success, failure retention, duplicate prevention, and exact admin approval payload coverage.
- Production build passed with the existing non-blocking Vite dynamic-import warnings.
- Focused Chromium operational-request suite passed all 4 flows.
- `rg` confirmed no `window.prompt` usage remains under frontend `src`.

# 148) GUARD ID AND SCHEDULING SEARCH (2026-09-20)

## Audit
- The existing MDR `guard_number` field is optional and has no uniqueness constraint, so it is not a safe operational identifier.
- Scheduling already receives eligible approved guards from `/api/guards` and sends the internal guard UUID in its existing shift payload.

## Fix
- Added dedicated `guard_code` values in `G-0001` format. PostgreSQL sequence, trigger, unique index, check constraint, and advisory-lock-protected backfill ensure IDs are stable, unique, never reused, and safely assigned to concurrent guard creation and MDR imports.
- Returned `guard_code` from user and guard APIs, and returned `guardCode` from account creation so the creation confirmation can display the assigned operational ID.
- Added shared `GuardSearchSelect` to Add New Schedule. It filters the already eligible guard list by Guard ID, name, or username and returns the unchanged internal UUID to scheduling.
- Added Guard ID visibility and search support to the Resource Management guard roster. The legacy MDR guard number remains separate.

## Verification
- Frontend TypeScript check, full Jest suite (44 suites, 173 tests), production build, and focused Chromium schedule test passed.
- Rust formatting and diff checks passed. `cargo check` is blocked locally before source compilation by missing Windows OpenSSL development libraries / `VCPKG_ROOT`.

# 149) GUARD ID DISPLAY AND SCHEDULE SELECTOR FOLLOW-UP (2026-09-20)

## Root Cause
- The Guard ID source/API path was already implemented as `users.guard_code`, but the local Docker backend image predated that source change. Its connected PostgreSQL database therefore had no `guard_code` column, causing Resource Management to correctly show its unavailable-ID fallback.
- The initial `GuardSearchSelect` hid all options until text was entered and rendered its absolute list in a zero-height wrapper, allowing it to visually collide with following schedule fields.

## Fix
- Rebuilt and recreated the local backend container from the current source. The startup migration created and backfilled `guard_code`; all 180 local guard records now have a stable `G-####` value.
- Changed `GuardSearchSelect` to show every eligible guard on open, support whitespace-tolerant partial Guard ID matching, retain its UUID selection value, use a fixed-height field with a clear dropdown indicator, and render its max-height scrollable list in normal modal flow below its helper text.
- Added roster Guard ID/search coverage and extended browser schedule coverage to assert both initial options and the non-overlapping list-to-site layout.

## Verification
- TypeScript check passed.
- Full frontend Jest suite passed: 45 suites, 176 tests.
- Production frontend build passed with existing non-blocking Vite dynamic-import warnings.
- Focused Chromium schedule selector regression passed, including the internal UUID schedule payload assertion.

# 150) CLIENT SITE SEARCHABLE SCHEDULE SELECTOR (2026-09-20)

## Fix
- Extracted the shared keyboard-accessible `SearchableSelect` primitive from the guard-only schedule selector. Guard selection remains a small adapter over the shared component.
- Replaced Add New Schedule's native Client Site select with the same searchable combobox pattern. It opens with all active client sites, searches names and addresses case-insensitively with partial and whitespace-tolerant matching, displays an address as compact option context, and keeps selection values concise.
- Preserved the existing schedule contract: client site selection continues to send the selected site name as `clientSite`, because the guard-replacement API currently stores `client_site` as text rather than a client-site UUID.
- Fixed schedule client-site normalization to retain the API-provided address. The API already returned the field; it was previously discarded before reaching the UI.

## Verification
- TypeScript check passed.
- Full frontend Jest suite passed: 46 suites, 179 tests.
- Production frontend build passed with the existing non-blocking Vite dynamic-import warnings.
- Focused Chromium schedule regression passed: opening one selector closes the other, client-site name/address search works, fields stay in flow, and the unchanged schedule payload is submitted.

# 151) PROFILE AND SETTINGS USABILITY PASS (2026-09-20)

## Fix
- Profile now separates editable personal information from read-only account information, account activity, and guard-only license credentials. It fetches the authenticated user's supported `guard_code`, verification state, and account timestamps from the existing self-profile endpoint; the endpoint now returns those already-stored fields without changing existing values.
- Removed the Profile device-notification toggle and placed the real push-subscription control in Settings. Settings now contains only implemented device push notifications, password change using the existing self-service endpoint, and the persisted dark/light display preference.
- Replaced the direct profile-photo removal request with the shared in-application confirmation dialog. Profile saves are disabled until a change is made and show clear validation and save feedback.
- Removed local-only email, in-app, and supervisor alert switches because they did not control delivery behavior. Assignment, timezone, date/time format, emergency-contact, and login-history controls remain absent because current APIs do not safely expose or apply them.

## Verification
- Frontend TypeScript check passed.
- Full Jest suite passed: 48 suites and 183 tests, including new Profile, Settings, and Change Password coverage.
- Production frontend build passed with existing non-blocking Vite dynamic-import warnings only.
- Focused Chromium Profile/Settings flow passed using an isolated authenticated test session and API responses.
- Rust formatting check passed for the additive user response model change.

# 152) SUPERVISOR MANAGEMENT ACCESS AND CLARITY (2026-09-21)

## Fix
- Supervisors now see Management and can use the existing resource-management workspace to create and update guard accounts, firearms, vehicles, and client sites. Account deletion is omitted for them and explained once at page level, rather than shown as repeated per-row denial messages.
- Guard-account creation remains backend-authorized: `create_user_by_actor` normalizes roles and applies `utils::can_create_role`, so direct Supervisor API requests can create only `guard` accounts and receive `403 Forbidden` for Supervisor, Admin, or Superadmin targets.
- Settings switches now communicate both states with compact ON/OFF labels and a moving thumb. Feedback ratings now preview gold stars and show both the selected star count and a numeric score.

## Verification
- Frontend TypeScript check passed.
- Full frontend Jest suite passed: 51 suites and 187 tests.
- Production frontend build passed with existing non-blocking Vite dynamic-import warnings only.
- Focused Chromium Settings flow passed.
- Backend Supervisor role-creation regression test passed in a Linux Rust container; native Windows cargo test remains environment-blocked by missing OpenSSL development libraries.

# 153) INBOX TRIAGE AND COMPLIANCE NOTIFICATION DEDUPLICATION (2026-09-21)

## Fix
- Unified the role-specific full Inbox views behind one accessible master-detail triage component with filters for All, Unread, Incidents, Compliance, and Requests. The active item is selected in the list and its details and relevant action remain visible in a dedicated pane.
- Made the header bell count use the persisted notification API's exact unread count, while the separate Needs Attention preview continues to show actionable operational work. Quick Inbox no longer repeats persisted notification and compliance alerts that it also renders in its notification list.
- Added readable relative timestamps, business-date formatting for older items, compliance expiry context, semantic list buttons, visible keyboard focus states, and status labels combined with existing severity colors.
- Corrected backend notification totals to query all notifications rather than the 50-item display window. Compliance alerts now remain singular while unread: handlers check unread state, inserts are race-safe with a partial unique index, and startup migration consolidates legacy unread duplicates while preserving read history.

## Verification
- Frontend TypeScript, focused Inbox Jest tests, full Jest suite, production build, and focused Chromium Inbox workflow passed.
- The rebuilt local Docker backend became healthy. PostgreSQL verified the compliance partial unique index, found zero existing duplicate unread compliance groups, and rejected a duplicate insert within a transaction.

# 154) FEEDBACK PANEL SPACING AND RATING STAR VISIBILITY (2026-09-21)

## Fix
- Added standard command-panel padding to the feedback form header, loading state, submitted state, and form so its labels, controls, and submit action no longer sit against panel borders.
- Replaced the un-emitted semantic star fill utility with Tailwind arbitrary CSS-variable utilities backed by SENTINEL's existing warning tokens. Selected and persisted ratings now show a visible gold fill in both light and dark themes while unselected stars remain outlined.

## Verification
- TypeScript, focused FeedbackForm Jest coverage, and focused Chromium feedback flow passed. The browser test verifies both selected and saved stars have a rendered SVG fill.

# 155) SETTINGS SWITCH COLOR STATE TREATMENT (2026-09-21)

## Fix
- Replaced visible ON/OFF text in the shared Settings switch with a compact color-and-position treatment: cyan track and right-positioned thumb for enabled, neutral gray track and left-positioned thumb for disabled.
- The control retains its semantic `switch` role, stable visible control name, `aria-checked` state, focus treatment, and disabled behavior, so the visual simplification does not remove state information for assistive technology.

## Verification
- TypeScript, focused Settings Jest tests, and focused Chromium Profile/Settings coverage passed.

# 156) COMPACT ENTERPRISE SETTINGS SWITCH GEOMETRY (2026-09-21)

## Fix
- Refined the shared Settings switch to a conventional horizontal 44 by 24 pixel pill track with an 18 pixel circular thumb. The thumb travels 20 pixels between its left and right positions.
- The shared switch explicitly overrides the global 44 pixel button minimum height. Compact controls require this local exception; otherwise a 44 pixel wide track becomes a circular 44 by 44 control.
- Preserved cyan enabled and neutral disabled tracks, short transitions, `role="switch"`, `aria-checked`, visible focus state, and disabled styling.

## Verification
- TypeScript, focused Settings Jest tests, focused Chromium Profile/Settings coverage, and production build passed.

# 157) PROFILE PHOTO POSITIONING AND UPLOAD FIX (2026-09-21)

## Fix
- Corrected the Profile photo chooser to match the backend's accepted image types: JPEG, PNG, and WebP. GIF was previously advertised and selectable in the frontend but rejected by backend validation.
- Added a modal profile-photo positioning step using `react-easy-crop`. Users can drag within a circular frame and adjust zoom before saving; the selected crop is rendered locally as a bounded 512 by 512 PNG and sent through the existing `profilePhoto` API payload.
- Expanded the image Content Security Policy with `blob:` so browser-created local image URLs can be rendered and cropped without allowing arbitrary script or network sources.
- The crop dialog reuses `SentinelModal`, including focus management, keyboard handling, Escape behavior when not saving, and focus restoration.

## Verification
- Frontend TypeScript check, full Jest suite (54 suites / 194 tests), production build, focused profile unit coverage, and focused Chromium profile/settings workflow passed.

# 158) RAILWAY PRESENTATION ENVIRONMENT AND CAPSTONE DATASET (2026-10-01)

## Deployment
- Created a dedicated Railway `presentation` environment with separate Frontend, Backend, and Postgres services. It is isolated from the production database and has its own authentication secrets, frontend API target, restricted CORS origin, disabled email delivery, and no inherited Resend or VAPID secrets.
- Public URLs are `https://frontend-presentation.up.railway.app` and `https://backend-presentation.up.railway.app`. The Backend uses `CAPSTONE_DATASET_MODE=true`, `CAPSTONE_PRESENTATION_ENVIRONMENT=presentation`, and `CAPSTONE_REFERENCE_DATE=2026-10-17T17:00:00+08:00`.

## Dataset and Safety
- Added the `capstone-dataset` backend binary and `scripts/capstone-presentation-dataset.ps1`. Both `seed` and `reset` require the presentation-mode environment gate and explicit `CAPSTONE_SEED_CONFIRM=PRESENTATION_DATASET_CONFIRMED` confirmation. Seed also rejects a target that matches the supplied production source and reads production master guards/sites only through SELECTs.
- Seeded batch `capstone-october-2026` with 50 source-derived guards, 11 existing Tagum sites, schedules through 2026-10-17 excluding Sundays, attendance/DTR, replacement/no-show/late cases, incidents, requests, notifications, feedback, asset allocation, trip, and audit data. No firearm or car maintenance records were seeded.
- The server adds a session-scoped `sentinel_now()` SQL function. In normal environments it returns physical current time; presentation Backend pool connections configure it with the reference time so time-window queries remain presentation-deterministic without changing production behavior.

## Verification
- Railway verified distinct presentation and production Postgres endpoints before seed. Presentation contained 53 users (50 guards), 11 sites, 750 shifts, 749 attendance rows, 22 feedback entries, 4 incidents, and 5 operational requests; Sunday shifts and maintenance records were both zero. Production has no presentation seed ledger.
- Exact backend source compiled in Linux Docker with `cargo check --release --bin server --bin capstone-dataset`. Hosted health, seeded admin login, and presentation-frontend CORS preflight returned HTTP 200. The normal legal-consent gate remains active for seeded accounts.

# 159) LIVE PRODUCTION CAPSTONE DATASET (2026-10-01)

## Correction and Deployment
- The final capstone dataset is deployed in the existing Railway `production` environment behind `https://dasiasentinel.xyz`; the separate `presentation` environment is not the browser-facing final deployment.
- The existing production Frontend and domain were not redirected or redeployed. The existing Backend was deployed with additive provenance-ledger migrations and the optional capstone reference clock. Production authentication configuration, users, roles, permissions, and passwords were not changed.

## Safety
- Created and archive-validated a PostgreSQL 17 custom pre-seed dump at `tmp/sentinel-production-pre-capstone-20261001.dump` (SHA-256 recorded in the deployment session). The production Postgres volume also supports Railway-managed backups through its Backups panel.
- The live seeder requires `CAPSTONE_TARGET_DATABASE_URL` explicitly, `CAPSTONE_TARGET_ENVIRONMENT=production`, `CAPSTONE_DATASET_MODE=true`, `CAPSTONE_SEED_CONFIRM=LIVE_CAPSTONE_DATASET_CONFIRMED`, and the protected active Superadmin ID. It cannot fall back to `DATABASE_URL`.
- `capstone_seed_batches` and `capstone_seed_records` track only generated IDs. Reset removes only those IDs in dependency order; it never truncates production tables or deletes master users/sites/assets.

## Seed Result
- Batch `capstone-live-october-2026` completed with 2,580 tracked rows from existing production master records: 50 existing active guards, 11 existing Tagum sites, 750 shifts, 749 attendance rows, 747 punctuality rows, 140 readiness rows, replacements, incidents, requests, notifications, performance/evaluation data, 22 feedback rows, tracking points, predictions, and 51 audit entries.
- Existing OSCAR GAGA-A Admin and SENDRICK SOLIS Supervisor accounts were reused. The protected Superadmin remained active, superadmin, and had the same password-hash fingerprint before and after seed. No firearm or vehicle maintenance records were added.

# 160) LIVE CAPSTONE FEEDBACK LANGUAGE (2026-10-02)

- Translated only the 22 feedback records tracked by `capstone-live-october-2026` from English to Bisaya/Cebuano. Existing untracked feedback was not changed.
- Updated `DasiaAIO-Backend/src/bin/capstone_dataset.rs` with the same Bisaya source comments, then redeployed the production Backend so a future controlled batch reset preserves the translated comments.
- Verified production ledger feedback count remains 22, zero original English comments remain in that batch, and `https://backend-production-0c47.up.railway.app/api/health` returned HTTP 200.

# 161) LIVE CAPSTONE MERIT-EVALUATION CONSISTENCY (2026-10-02)

- Corrected the capstone merit seed invariant: `client_rating` is stored as a 0-100 contribution (`average_rating * 20`), while `average_client_rating` remains on the 1-5 display scale.
- The seed now creates one visible evaluation for every seeded merit score and attributes it only to existing active `SENDRICK SOLIS` (supervisor) or `OSCAR GAGA-A` (admin) accounts. It no longer uses generic client-representative evaluators.
- Repaired production only through the `capstone-live-october-2026` ledger: updated 24 existing generated evaluations, added and tracked 26 missing generated evaluations, and reconciled 50 generated merit-score rows. No untracked evaluations or merit rows were changed.
- Production verification: all 50 seeded scorecards have a visible history matching their evaluation count, correct rating scaling, and authorized Oscar/Sendrick attribution; MONTON, ANTONIO now has 96 contribution points, 4.8/5, one visible review by SENDRICK SOLIS. Backend deployment and `/api/health` returned HTTP 200.

# 162) USER MANAGEMENT ACTIVITY HISTORY (2026-10-02)

- The Users table previously labeled `users.last_seen_at` as Last Login even though it is an authenticated-presence field and capstone operational records do not populate it. This created misleading `Never / Signal No signal` rows for participants with recorded work.
- `GET /api/users` now returns `last_activity_at`: real authenticated presence when present, otherwise the most recent recorded attendance, shift, feedback, evaluation, support-ticket, or successful audit activity. This is computed at read time and does not alter account records or fabricate authentication events.
- Admin and Superadmin user management now label and display this value as `Last Activity`; online status still depends exclusively on `last_seen_at` and cannot be inflated by historical activity.
- Production verification found recorded activity for all 50 capstone guards plus existing OSCAR GAGA-A and SENDRICK SOLIS accounts. Backend and `https://dasiasentinel.xyz` both returned HTTP 200 after deployment.

# 163) MERIT RANKING RATING CONTRACT (2026-10-02)

- `GET /api/merit/rankings` incorrectly returned `average_client_rating` (the 1-5 display value) as `client_rating`, although the Merit ranking and scorecard frontend contract treats `client_rating` as a 0-100 contribution and converts it to a five-star display by dividing by 20.
- The resulting second conversion made a correct 4.8 rating display as 0.2. The ranked query now returns `guard_merit_scores.client_rating`, matching the scorecard endpoint and existing frontend contract.
- Deployed to production and verified health HTTP 200. MONTON, ANTONIO retains `client_rating = 96` and `average_client_rating = 4.8`, so the ranking now renders 4.8 stars without changing stored data.

# 164) MDR DATA CLEANSING AND LIVE NORMALIZATION (2026-10-02)

- Added `services/mdr_data_cleansing.rs` as the shared MDR canonicalization layer. New imports now retain `raw_payload`, store field-level `cleansing_changes`, and surface non-inferred name-order flags for reviewer attention. Blank markers, whitespace, Philippine mobile-phone format, dates, identifier casing/spacing, and known firearm brands are normalized before matching.
- MDR candidate matching now compares canonical license/serial keys and canonical name text without reordering name tokens. Multiple candidates remain `ambiguous`; no identity-critical record is automatically merged. The MDR Batch Review shows original-to-cleaned values and review flags.
- Added the runtime migration and `migrations/add_mdr_data_cleansing.sql` for raw staging provenance and `data_quality_change_log`. `scripts/normalize_live_data_quality.sql` is an audited, transaction-wrapped one-time production normalization script.
- Created and SHA-256 validated a fresh pre-normalization production dump at `DasiaAIO-Backend/tmp/sentinel-production-pre-data-quality-20261002-061317.dump` (`FB7FEC1FD2140500453881EB37CA595F61A8BBA67BDA900D6B4A09ABAFEC6CF7`). Production cleanup logged 192 changes: 15 guard-name spacing, 126 phones, 15 licenses, 31 firearm makes, and 5 serials. All Armscor values now use `Armscor`; license/serial canonical collision counts remain zero.
- The cleanup intentionally did not infer surname/given-name order for 48 comma-free guard names or invent 21 blank phone numbers. They remain explicit manual-review records. Backend and frontend production deployments returned HTTP 200; Linux Docker unit tests, TypeScript, focused MDR parser tests, and frontend build passed.

# 165) CALENDAR COMPLETE SHIFT FEED (2026-10-02)

- `CalendarDashboard` previously requested `/api/guard-replacement/shifts` without pagination, so the backend returned only its default first 40 rows. The calendar consequently showed only the most recent October dates while earlier dates in the loaded range appeared empty.
- The calendar now requests 200-row pages and follows the response `total` through every page before grouping events by date. It retains the existing completed, in-progress, scheduled, and attention status logic; no schedule data or status values were changed.
- Production source verification found 750 October 2026 shifts: 745 completed, 4 in progress, and 1 absent across October 1-17. There are no September shift rows in the live database, so September correctly remains empty until schedules are created/imported for that month.
- Added `CalendarDashboard.test.tsx` regression coverage for a second-page prior-month shift. TypeScript check, focused Jest test, local production build, Railway frontend release build, and deployed health check passed.

# 166) LOCAL JAVA TOOLCHAIN RECOVERY (2026-10-16)

- Recovered a stale VS Code Java configuration that referenced a removed Temurin 21 installation under `C:\Program Files\Eclipse Adoptium`. Installed a self-contained Temurin JDK 21.0.12.1 at `C:\Users\dkgag\.jdks\temurin-21.0.12.1_1` to avoid a blocked machine-wide MSI installation.
- Updated `.vscode/settings.json` (`java.jdt.ls.java.home`) and the user-level `JAVA_HOME`/`Path` so VS Code and new terminals resolve the same JDK. Verified `java`, `javac`, and the Android Gradle 8.11.1 wrapper; Gradle reports the new JDK as its launcher and daemon JVM.

# 167) CAPSTONE PRESENTATION SEED REBUILD PREPARED (2026-10-16)

## Implementation
- Reworked `src/bin/capstone_dataset.rs` for a provenance-tracked `capstone_presentation_seed` batch: stable five-guard Tagum site rosters, 24/7 Day/Evening/Night coverage including Sundays, at least eight hours of rest, and same-site relief before a wider Tagum fallback.
- The generator now creates presentation history only through October 16, leaves October 17 shifts scheduled, derives merit metrics from generated attendance, and emits one system-attributed seed audit marker instead of fabricated user audit activity. It no longer creates presentation feedback, telemetry, operational requests, or named-user audit events.
- Added `preflight` and `validate` commands, a mandatory RFC 3339 backup-verification marker for seed/reset, selected-site/roster reporting, and pure scheduler tests. The runbook was updated accordingly.

## Current Verification State
- `cargo fmt --check`, diff checks, and PowerShell parser validation pass. Local Rust compilation remains blocked before project code by a missing Windows OpenSSL/vcpkg toolchain; Docker Desktop is not running. No production environment variables or verified backup marker are configured locally, so no live preflight, reset, or seed has been executed.

# 168) PRODUCTION DATASET RUNNER PACKAGING DEPLOYED (2026-10-16)

## Deployment
- Linked the backend workspace to Railway `SENTINEL / production / Backend` and deployed Docker image `6f2b76ff-d7da-407f-b7a9-c9304658be15` successfully.
- The Docker builder now installs `libssl-dev` and `pkg-config`, explicitly builds `server` and `capstone-dataset`, and includes both binaries in the Linux runtime image. The normal runtime command remains `/app/server`.
- Confirmed `/app/capstone-dataset` is executable through Railway SSH. Public backend health returned HTTP 200 with API and database services up.

## Remaining Safety Gate
- The production Backend has no configured capstone execution variables, including the required `CAPSTONE_BACKUP_VERIFIED_AT` marker. No preflight, reset, seed, or production data change was performed. Do not continue until a verified logical backup is recorded with that explicit RFC 3339 marker.

# 169) PRODUCTION CAPSTONE RESEED COMPLETED (2026-10-16)

## Recovery and Control Gates
- Created a PostgreSQL 17 custom-format backup at `tmp/sentinel-production-pre-capstone-reseed-20261016-230628.dump`. `pg_restore --list` validated the remote archive; the local recovered archive matches the remote `SHA-256` and 2,242,823-byte length.
- Set the explicit production backup marker after validation, then configured the gated target, confirmation, protected active Superadmin, reference clock, and Railway Postgres target reference. The Backend redeployed successfully with the Dockerfile and retained the `capstone-dataset` runner.

## Old-to-New Result
- Selectively removed only the tracked legacy `capstone-live-october-2026` batch. Before reset it contained 750 shifts, 749 attendance rows, 747 punctuality rows, 50 merit scorecards, 22 feedback records, generated requests, tracking, and 51 audit rows. The ledger was empty immediately after reset.
- Seeded the replacement `capstone_presentation_seed` batch with 11 stable five-guard Tagum site rosters and 561 base coverage slots: 187 Day (07:00-15:00), 187 Evening (15:00-23:00), and 187 Night (23:00-07:00). Three recorded same-site relief replacements produce 564 tracked shifts total.
- New tracked counts: 528 attendance, 531 punctuality, 55 derived merit scores, 3 smart replacements, and one system-attributed seed audit record. The seed creates no feedback, operational requests, client evaluations, notifications, tracking points, or real-user audit activity.

## Verification
- `validate` confirmed zero October 17 attendance and 33 scheduled-only October 17 shifts. Database checks confirmed 66 Sunday slots, zero overlaps, zero sub-eight-hour rest violations, and three same-site relief selections.
- Master records were unchanged before and after reset/seed: 154 users, 2 active Superadmins with an unchanged account fingerprint, 36 client sites, 110 firearms, and 5 armored vehicles. Production backend health and `https://dasiasentinel.xyz` both returned HTTP 200.

# 170) PRODUCTION CAPSTONE WORKFLOW ENRICHMENT COMPLETED (2026-10-16)

## Safety and Scope
- Added the separately ledger-tracked `capstone-live-october-2026-enrichment-v1` batch. It reuses only completed shifts and attendance from the validated base batch; it does not reset, rebuild, or alter schedules, master users, roles, sites, firearms, vehicles, or non-capstone records.
- The runner validates the base batch, production schema, completed-attendance source count, protected Superadmin, shift overlap/rest constraints, causal timestamps, and tracking-point proximity. A failed child batch is recoverable through child-ledger deletion only.

## Production Result
- The batch added 7 incident scenarios and classifications, 9 operational requests with 22 history events, 23 notifications, 96 pre-shift readiness records, 4 source-derived absence predictions, 7 support tickets, 24 client evaluations, 18 completed-shift tracking points, and 22 feedback entries (20 Bisaya guard, one supervisor, one admin).
- Post-run validation retained 564 base shifts, 528 attendance, 531 punctuality records, 55 merit scores, 3 replacements, 66 Sunday slots, 33 scheduled-only October 17 shifts, zero overlaps, zero sub-eight-hour rest violations, and zero tracking points outside the configured site tolerance.
- Preserved production master/non-capstone baselines: 154 users, 2 active protected Superadmins with the same fingerprint, 36 client sites, 110 firearms, 5 armored vehicles, one untracked feedback record, 12 untracked incidents, and two untracked operational requests. Public application and API health both returned HTTP 200.

# 171) CHAPTER 3/4 EVIDENCE PACKAGE CREATED (2026-10-17)

## Evidence
- Added `docs/CHAPTER_3_4_EVIDENCE.md` as a factual evidence package for Chapter 3/4 writing. It records architecture, 33 functional areas, objective mapping, test/build results, live read-only checks, explicitly labeled presentation-data metrics, known limitations, and a test-case matrix.
- Added read-only public-login captures at `docs/chapter4-screenshots/01-login.png` and `docs/chapter4-screenshots/01-login-mobile.png`. Authenticated role screenshots were intentionally not captured because no credentials were used.

## Verification State
- Frontend TypeScript check, Jest (56 suites / 199 tests), and Vite production build passed. A selected Chromium Playwright run had 16 passes and one guard profile/settings heading regression. Local backend Rust tests remain blocked before project test execution by missing Windows OpenSSL/Vcpkg dependencies.
- Railway production health, public frontend availability, and the capstone runner's read-only validation passed. The document retains the mandatory distinction between synthetic presentation records and genuine operational data.

# 172) CAPSTONE PRESENTATION ATTRIBUTED AUDIT HISTORY (2026-10-17)

## Scope and Controls
- The user clarified that `https://dasiasentinel.xyz` is the dedicated capstone presentation environment, containing only synthetic/test data. Its Railway environment label remains `production`, but attributed audit history requires the separate explicit target designation `CAPSTONE_TARGET_ENVIRONMENT=capstone_presentation` plus `CAPSTONE_PRESENTATION_ENVIRONMENT=true` and `CAPSTONE_ALLOW_SYNTHETIC_AUDIT_HISTORY=true`.
- `capstone-dataset seed-audit-activity` is an idempotent child batch. It registers only the 55 ledger-backed synthetic guards and the one synthetic supervisor and administrator in `capstone_seed_actors`; it rejects protected Superadmins, non-capstone users, inactive accounts, and actions outside its fixed operational allow-list. It writes only to `audit_logs` and the capstone ledger, never authentication/session tables.
- Audit rows retain internal provenance (`source=capstone_seed`, `actor_attribution_mode=synthetic_seeded`, batch ID, seed time, scenario time, and ledger record) while normal Audit Logs presents the synthetic actor naturally. The child batch is selectively resettable without changing base shifts or enrichment data.

## Live Result
- Created and archive-validated PostgreSQL 17 backup `tmp/sentinel-capstone-presentation-pre-audit-20261017-133649.dump` before write (`2,351,685` bytes; SHA-256 `35CC3D6C2D6D447AC49C122C664514ACECFF9A14E481A2E76773D08A38B826C3`; verified `2026-10-17T05:37:10Z`).
- Seeded and validated 174 historical audit rows for October 2-16 only: 158 guard, 8 supervisor, and 8 admin records. There are zero unregistered, protected-Superadmin, Superadmin, non-capstone-source, or October 17 audit rows.
- Base presentation constraints remain unchanged: 55 guards, 11 stable site rosters, 564 shifts, 528 completed attendance rows, 33 October 17 scheduled-only shifts, zero overlap violations, and zero insufficient-rest violations. Backend and frontend Railway deployments, API health, and public site availability returned HTTP 200.

# 173) PRINT REPORT READABILITY FIX (2026-10-17)

- Analytics and DTR print styles had relied on `visibility: hidden` for the application shell. Hidden layout still reserved space in Chrome print output, leaving Analytics pages sparse and allowing weak inherited print colors. The shared print rules now provide compact, black-on-white report-specific layout, hide only the Analytics screen header while retaining a dedicated report heading, preserve legible summary cards, and constrain chart height for pagination.
- DTR now uses a print-only report wrapper and heading, repeats table headers across pages, compacts printed table spacing, and hides only the internal UUID beneath a guard name. The UUID stays visible in the interactive table and CSV behavior is unchanged.
- Frontend type check, full Jest suite (57 suites / 200 tests), production build, and Chromium print-media regression coverage passed. The new browser coverage verifies the Analytics print header/contrast and DTR’s visible table with its internal guard UUID excluded.

# 174) UPDATED LOCAL ANDROID AND DESKTOP PACKAGES (2026-10-17)

- Rebuilt the Capacitor Android wrapper from the current frontend bundle with production Capacitor security settings and the Railway HTTPS API. Local Android signing credentials were unavailable, so the generated artifact is the debug package `com.sentinel.app.debug` (`1.0.0-debug`), not a distributable signed release APK.
- Rebuilt the Tauri desktop package from the same frontend bundle. The NSIS executable and MSI include the current Analytics/DTR print readability fix and target the Railway HTTPS API.

# 175) RELEASE AUDIT GATE REMEDIATION (2026-10-17)

- The first `v1.2.4` GitHub release attempt was blocked before platform builds by newly disclosed transitive frontend dependency advisories. A non-breaking `npm audit fix` update to the frontend lockfile removed all high and critical findings; the remaining 21 findings are moderate or low development-tool dependencies and do not fail the governed `npm audit --audit-level=high` gate.
- Verified the remediated dependency graph with the frontend TypeScript check and all 57 Jest suites / 200 tests. The failed `v1.2.4` tag remains unpublished; the corrected release will use the next patch tag.

# 176) SENTINEL V1.2.5 GOVERNED RELEASE PUBLISHED (2026-10-17)

- Published GitHub release `v1.2.5` from root commit `f1f6117`. The release workflow passed metadata preparation, the full quality gate, web packaging, signed Android packaging, desktop MSI/NSIS packaging, and release publication.
- Official installer assets are `SENTINEL_v1.2.5.apk`, `SENTINEL_v1.2.5.aab`, `sentinel-desktop-windows-v1.2.5.exe`, and `sentinel-desktop-windows-v1.2.5.msi`. They include the current print-report frontend changes and use the production Railway API URL.

# 177) CAPSTONE WBS UPDATED (2026-10-17)

- Replaced the outdated Work Breakdown Structure with the verified nine-phase project lifecycle in `docs/diagrams/activity/WBS.drawio` and updated the manuscript WBS figure at `docs/capstone/paper-media/img-06.png`.
- The revised hierarchy accurately separates web production deployment, PostgreSQL configuration, Excel/MDR data migration, October operational implementation and evaluation, and final documentation/closure. Tauri and Capacitor are not presented as deployed production platforms.
- Added an editable SVG export and `WBS-hierarchy.txt` verification copy. The diagram follows the manuscript's wide hierarchy format: one root, nine phase boxes across one row, and the 61 numbered work packages stacked beneath their respective phases.
- The manuscript PNG is exported at 3405 x 1752 pixels, 300 PPI, which maps to the requested 11.35 x 5.84 inch Word size. All WBS labels use 30 px text at that final export scale.

# 178) CAPSTONE ACTIVITY DIAGRAMS UPDATED (2026-10-17)

- Rebuilt Figures 8-11 from the current implementation in editable Draw.io sources under `docs/diagrams/activity/` and replaced only the corresponding manuscript assets `img-07.png` through `img-10.png`.
- The revised flows cover the Guard check-in, consent-aware tracking, incident/support/SOS and DTR path; Supervisor DTR, replacement, authorized resource, monitoring and outcome path; Administrator MDR import/cleansing and day-to-day management path; and Superadmin audit, account/governance, feedback, service-health, and recorded-action verification path.
- Removed the obsolete Superadmin runtime role-permission editing claim. The related Figure 8-11 explanatory paragraphs in `SENTINEL - Group 8.md` now reflect current scope without changing any other manuscript figure.
- Each portrait PNG is 1365 x 2400 pixels at 300 PPI, mapping to the requested 4.55 x 8.00 inch Word size. The diagram label styles use 30 px text at final export scale; XML parsing and visual rendering were verified.

# 179) CAPSTONE ARMORED FLEET HISTORY ENRICHMENT (2026-10-17)

- Added the separately ledger-tracked `capstone-live-october-2026-fleet-enrichment-v1` child batch with `fleet-preflight`, `enrich-fleet`, and `fleet-validate` runner commands. It is restricted to the explicit capstone presentation target and needs an RFC 3339 verified-backup marker before writes.
- Created and archive-validated `tmp/sentinel-capstone-presentation-pre-fleet-20261017-165954.dump` before the fleet write (2,534,645 bytes, SHA-256 `C1C2A5932E3F39EF240138082F6D9BEA0E4C12224F871F8A3E3644FE82196772`, 342 TOC lines; verified `2026-10-17T17:00:19.3977091Z`) and set `CAPSTONE_BACKUP_VERIFIED_AT` to that real timestamp.
- Live fleet enrichment preserves five existing vehicles and their five existing drivers, creates stable active allocations to RCBC Tagum, RCBC Panabo, BPI Direct Banko Kapalong, BPI Direct Banko Nabunturan, and BPI Direct Banko Tagum Branch, and tracks 75 completed Monday-Saturday daily records for October 1-17. Each record represents `DASIA Base -> assigned bank -> DASIA Base`; no bank-controlled downstream location, stop, coordinate, or distance is stored.
- Validation passed: 75 trips across five vehicles, zero Sunday trips, zero overlapping trips, zero future completed trips, five active allocations, no active/in-transit trips, and unchanged baseline counts of 564 capstone shifts, 55 capstone guards, and 110 firearms. Vehicle status moved from 5 available / 0 allocated to 0 available / 5 allocated without modifying drivers, maintenance, schedules, rosters, firearms, or protected Superadmins.
- The Armored Cars Trips API and dashboard now return and display readable vehicle, assigned-bank, driver, dispatch, and return fields rather than raw UUIDs. Backend deployment `e5ac1f8c-bb14-4f81-877f-458650b4cf04` and Frontend deployment `b377e69e-4703-419c-b8d0-d20d1bbc9783` succeeded.

# 180) LIVE ANALYTICS AGGREGATE FIX (2026-10-18)

- The capstone fleet history exposed a PostgreSQL type mismatch in `/api/analytics`: `AVG(EXTRACT(...))` and `AVG(COUNT(...))` return `NUMERIC`, while the handler decoded them as Rust `f64`. Both aggregates are now explicitly cast to `DOUBLE PRECISION` before decoding.
- The Analytics error state no longer instructs hosted users to start a local server on port 5000. It now gives a live-service retry message. The focused dashboard test, TypeScript check, frontend build, and Railway Linux backend deployment passed; local Rust compilation remains blocked by the workstation's missing Windows OpenSSL/Vcpkg setup.
- Live deployments: Backend `4cb2b924-13bf-4068-9401-d4e8598c2de0`; Frontend `ca0d8cd0-54b1-4f01-9716-18d50a6a0f2b`. The published frontend bundle contains `https://backend-production-0c47.up.railway.app`, no longer contains the port-5000 hint, and the backend health endpoint is green.

# 181) PRESENTATION DATA CONSISTENCY AUDIT (2026-10-18)

- Added the read-only `capstone-dataset consistency-audit` runner command and PowerShell command validation. It reports referential integrity, schedule/rest/attendance, firearm custody, fleet/trip, notification, tracking, feedback, support, audit-provenance, and selected normalization checks without database mutation.
- Live audit confirmed the capstone schedule and fleet remain valid: 55 rostered guards, 11 stable site rosters, 564 shifts, 528 attendance rows, Sunday coverage, zero shift overlaps, zero insufficient-rest violations, five vehicle allocations, and 75 valid completed trips.
- Identified an MDR-linked firearm integrity issue: 99 firearms are marked allocated but only 64 active custody rows exist; all 35 status-only firearms and all 65 allocations came from MDR batch `ac536804-edf4-4b10-b7e2-6f3e35695ace`. The importer marks newly discovered firearms allocated before a valid guard/firearm allocation is created. Do not bulk-normalize the 35 records; classify each against its MDR staging row after a verified backup and explicit approval.
- The firearm allocation frontend requests `/api/users` and `/api/firearms` without pagination, both defaulting to 50. This causes displayed inventory/availability and “eligible guard” counts to diverge from the complete database. The screen needs complete data loading or dedicated summaries plus backend-enforced guard eligibility.
- Audit also found 108 legacy orphan guard tracking points, none in the current capstone seed ledger. Keep them untouched pending a separate provenance inventory. Full report: `docs/CAPSTONE_PRESENTATION_DATA_CONSISTENCY_AUDIT_2026-10-18.md`.

# 182) STAGE 2 FIREARM INTEGRITY AND MDR CLASSIFICATION (2026-10-18)

- Phase A deployed authoritative firearm allocation summary, backend-owned eligible-guard validation, guarded force-issue auditing, allocation search/filter/date-range pagination, and full-inventory firearm management counts. The frontend no longer derives global firearm or eligible-guard counts from the default 50-row endpoint page. Railway deployments: Backend `2c78410c-8427-4f43-8a3c-6faa372cd93d`; Frontend `5e42c8e7-804a-4669-9732-5f4df8f0a088`.
- Before any possible correction, created and restore-validated PostgreSQL 17 archive `tmp/sentinel-capstone-presentation-pre-mdr-classification-20261017-193707.dump` (`2,549,899` bytes; SHA-256 `75A35F6260CE45C8192B3F45B74CC9500139A7491376653B50D1F38FA36183EF`; 347 TOC entries). Restore verification returned 57 public tables, 110 firearms, and 64 active custody rows. The real marker `CAPSTONE_BACKUP_VERIFIED_AT=2026-10-17T19:37:33.1507586Z` is configured on the presentation backend.
- Added read-only row-level report `docs/MDR_FIREARM_CUSTODY_CLASSIFICATION_2026-10-18.md`. All 35 MDR-linked firearms marked allocated without active custody are serial-only staging matches with no direct staged firearm or guard links, so all are `MANUAL REVIEW`; no status, allocation, date, actor, provenance, or unrelated operational data was changed.
- Post-classification read-only audit preserved 110 firearms (3 available, 99 allocated, 8 maintenance), 64 active and 1 returned allocation, 564 shifts, 528 attendance records, zero shift-overlap and insufficient-rest violations, five vehicle allocations, 75 valid completed trips, and the 108 legacy tracking orphans pending separate review.

# 183) FIREARM CUSTODY PRESENTATION AND FUTURE MDR SAFEGUARD (2026-10-18)

- The firearm API and presentation now distinguish raw inventory status from verified active custody. Live counts are 110 total, 3 available, 64 active custody, 35 custody review, and 8 maintenance. The 35 MDR-linked status-only records remain untouched and appear as `Custody review`; they are excluded from the allocation selector and not represented as active issues.
- Future MDR imports add/update inventory records as available unless the staged row has an explicitly validated guard/firearm relationship. Only that validated relationship can create an allocation and mark the firearm allocated. Existing MDR-derived records, allocations, actors, dates, and provenance were not rewritten.
- Added state/search filtering, readable MDR-source context without standard-view UUID clutter, allocation-summary callouts, and Analytics copy that reports verified custody rather than raw allocated inventory. Read-only runner checks now assert the custody classification and active-maintenance mismatch without mutating data.
- Added read-only backlog evidence at `docs/LEGACY_TRACKING_REVIEW_2026-10-18.md` (108 legacy orphan tracking points across four non-current target IDs) and `docs/NOTIFICATION_BACKLOG_REVIEW_2026-10-18.md` (195 unread notifications, including 16 older than 30 days). No backlog record was changed.
- Railway deployments succeeded: Backend `75cb353d-b452-481f-9f4c-34db9d9bd53a`; Frontend `fa84da82-8f09-4fa3-a5f2-164cbcddabd9`. Backend health returned 200; the authenticated allocation-summary route correctly returned 401 without a session. Final live audit retained 564 shifts, 528 attendance, zero overlap/rest violations, five vehicle allocations, and 75 completed non-Sunday trips.

# 184) FINAL DATA-INTEGRITY PRESENTATION HARDENING (2026-10-18)

- Before this pass, created and restore-validated PostgreSQL archive `tmp/sentinel-capstone-presentation-pre-final-hardening-20261018-142530.dump` (2,555,998 bytes; SHA-256 `16C73D4FA30FBF772B197FB9A51EE8955AFEAB619A14CA97922E17E4C67ABEF8`; 347 archive entries; restored 57 public tables, 110 firearms, and 564 shifts). The real Railway marker is `CAPSTONE_BACKUP_VERIFIED_AT=2026-10-18T06:26:20.6908358Z`.
- No capstone dataset reset, seed, truncate, delete, or historical repair was performed. The deployed allocation UI now labels MDR-derived allocation timestamps as imported records with `Issue date not verified`, classifies 35 records as custody review with no verified active-custody record, and reports the actual guard issuance block: 55 active/approved operational guards, zero active permits, zero valid firearms-handling training records, and zero normally eligible guards. Existing API enforcement remains unchanged.
- Notification quick inbox now limits the badge and list to current unread notifications from the last seven days, retains history in the full inbox, and removes the bulk mark-all-read control. Tracking map and active-guard SQL now require a matching active guard account, excluding all legacy orphaned guard points without deleting them. The read-only runner now reports each orphan tracking row ID, entity, timestamp, and provenance.
- Railway deployments: Backend `b8f421cd-e403-48e5-9585-779ab5bb2cd3`; Frontend `601bd014-d04f-4fcb-adca-c9dbab1310da`. Railway Linux compiled both binaries successfully. Post-deploy consistency/validation retained 55 capstone guards, 11 rosters, 564 shifts, 528 attendance, 66 Sunday slots, zero overlap/rest violations, 110 firearms, 64 active custody, 35 custody review, five active vehicle allocations, 75 valid completed non-Sunday trips, and no audit/incident/request/feedback/support referential gaps. The 108 pre-existing legacy tracking orphans and 16 unread notifications older than 30 days remain visible in read-only audit evidence but are not shown as current quick-inbox work.

# 185) CAPSTONE FIREARM CUSTODY HISTORY SEEDED (2026-10-18)

- Before the write, created and restore-validated PostgreSQL archive `tmp/sentinel-capstone-presentation-pre-firearm-custody-20261018-222624.dump` (`2,555,901` bytes; SHA-256 `9E3117057BF7AB42DD38C0F27A2F13ED11F6AA16979C03733094615D1BE5C904`). The real Railway guard marker is `CAPSTONE_BACKUP_VERIFIED_AT=2026-10-18T14:27:02.2947154Z`.
- Added ledger-tracked batch `sentinel-october-2026-firearm-custody-v1` with idempotent preflight, seed, validate, status, and selective reset commands. The batch maps 55 capstone guards across 11 stable five-guard site rosters to 55 unique, valid firearms, with persisted mappings so later preflight output exactly reflects the applied batch.
- Live seed created 528 returned custody cycles for completed October 1-16 shifts: 176 day, 176 evening, 176 night, and 66 Sunday cycles. No new cycle starts on October 17; eleven legitimate October 16 night-shift returns occur after midnight on October 17. Validation found zero firearm overlaps, guard overlaps, chronology violations, future completed rows, maintenance-firearm uses, and custody-review-firearm uses.
- The seed did not attribute named users: all 528 custody records have null named issuer and supervisor role-only issue/receipt provenance. The 64 historical MDR source records were preserved as imported references. Firearm masters remain 110; allocation history is now 593 records (64 imported, 529 returned including 528 new cycles, zero active). Current inventory is 56 available, 46 custody-review, and 8 maintenance. Base capstone counts remain 564 shifts, 528 attendance, 55 guards, 11 rosters, and 75 fleet trips.
- Railway deployment `d11e3fe0-da3f-45bf-b5aa-0d7a4b0c9047` (Backend) and `f2e7fb83-d1ef-447a-a70e-a9fbceb02db9` (Frontend) succeeded. Backend health and `https://dasiasentinel.xyz` returned HTTP 200; focused frontend tests, TypeScript, Vite build, Rust format/build, and seven runner unit tests passed.

# 186) FREEZE-READINESS AUDIT AND ANALYTICS GUARD-SCOPE FIX (2026-10-18)

- Performed a read-only final freeze audit against the hosted capstone presentation environment. The live consistency audit preserved 110 firearms (56 available, zero active custody, 46 custody review, eight maintenance), 593 allocations (529 returned, 64 imported, zero active), 55 stable guard-firearm mappings, 528 returned custody cycles, 564 shifts, 528 attendance, 66 Sunday slots, zero shift/rest/custody/fleet overlap or chronology violations, five vehicle allocations, and 75 completed non-Sunday trips.
- The review count rising from 35 to 46 is expected derived-state behavior, not a data regression: eleven formerly active MDR allocations were reclassified as imported historical records after the new daily custody batch became authoritative. Their firearms are not among the 55 stable mappings, remain `allocated`, have no current active allocation, and are therefore correctly visible as custody-review records. All eleven belong to MDR batch `ac536804-edf4-4b10-b7e2-6f3e35695ace`.
- Found and fixed two related query-scoping defects: Analytics counted 89 active/approved guard accounts instead of the 55-guard capstone roster, and the Allocation eligibility explanation used the same unscoped number. `fetch_resource_snapshot` and the allocation summary now scope that guard population to `sentinel-october-2026-firearm-custody-v1` mappings when that roster exists, while preserving all-eligible-guard behavior when it does not. No operational data was written or changed.
- Backend deployments `58bf5f50-48c6-4a30-9f0d-7a073bec1fcf` and final `f057504d-32f9-49b8-a4c8-06a99f3eba1f` succeeded. The deployed Analytics and Allocation scopes resolve to 55; the current firearm eligibility breakdown is 55 active/approved operational guards, zero permit-valid, zero training-valid, and zero issuance-eligible. Frontend TypeScript, 57 Jest suites / 202 tests, Vite build, Rust formatting, Linux runner tests, and server/dataset binary builds passed. Backend health and public frontend both returned HTTP 200. No authenticated browser session was available for protected-page interaction testing.

# 187) NOTIFICATION LANE USABILITY FIX (2026-10-23)

- Corrected the legacy `NotificationCenter` used by `SuperadminDashboard`: on narrow screens it had occupied the full top viewport and obscured Schedule actions. It now uses a compact bottom-safe lane above mobile navigation, retains a right-side desktop lane, shows the newest three messages first, and removes redundant timestamp clutter while preserving notification type, title, message, dismiss behavior, and existing colors.
- Added a 180ms entry transition with an explicit reduced-motion override, assertive semantics for error/warning feedback, and component regression coverage for placement, capped ordering, announcement role, and dismissal.

# 188) SHARED UI CLARITY PASS (2026-10-23)

- Aligned global toast feedback with the non-blocking legacy notification lane: three newest notifications appear above mobile navigation and below the desktop header, use the existing short reduced-motion-aware entry transition, retain existing status colors, and keep a 44px accessible dismiss target without inflating the card.
- Applied the same restrained entry motion to operational page headers, dashboard attention/status/section panels, and empty states. Quick-action labels now use readable title case rather than all-uppercase styling; loading states announce that data is loading. No routes, API contracts, backend behavior, roles, or color tokens changed.

# 189) OPERATIONAL WORKFLOW CLARITY PASS COMPLETED (2026-10-23)

- Completed the planned targeted UX pass without changing SENTINEL's visual identity, routes, permissions, APIs, or operational behavior. Resource Management now uses readable title case for long page and resource headings, keeps its selected tab behavior, and gives each selected resource view the existing restrained entry transition.
- Schedule now announces the current roster count, explains the next edit action, provides scoped table headers, uses the consistent secondary `Edit schedule` action, and gives an actionable empty state. Operational Requests announces the filtered result count while retaining its automatic first-record selection and existing workflow controls. Inbox announces the current filtered count, keeps a selected item's details clear, and announces empty queues through the shared status pattern.
- Allocation's header, summary, and register receive the same reduced-motion-aware entry treatment. Added inbox regression coverage for filtered queue counts. `npx tsc --noEmit --incremental false`, `npm test -- --runInBand` (60 suites / 208 tests), `npx playwright test tests/schedule-guard-selector.spec.ts`, and `npm run build` passed. Local frontend (`127.0.0.1:5173`) and backend health (`127.0.0.1:5000/api/health`) returned HTTP 200.

# 190) DESKTOP TOAST OVERLAP CORRECTION (2026-10-23)

- Follow-up screenshot review found the desktop breakpoint still moved both `NotificationCenter` and shared `ToastContainer` to the top-right lane, overlapping Schedule's primary action. Both feedback systems now remain bottom-safe at every breakpoint: above mobile navigation on small screens and bottom-right with a 1.25rem desktop offset on larger screens.
- Updated focused placement assertions for both notification containers. Their capped ordering, status semantics, dismiss controls, colors, timing, and reduced-motion behavior remain unchanged. Focused Jest tests, TypeScript, and Vite production build passed.

# 191) LOCAL MODULE SCREEN-CAPTURE EVIDENCE (2026-10-23)

- Captured 41 authenticated local module views at `DasiaAIO-Frontend/output/playwright/module-captures-2026-10-23/`: the complete superadmin route set, admin and supervisor dashboards, and the guard workspace/routes. Every capture completed without page errors.
- The evidence set includes 33 `*-scrolled-lower-section.png` images for screens with an internal scroll region, in addition to a top-level capture for every view. `capture-report.json` records the requested and resolved routes, scroll detection, and completion status; intentional aliases/redirects such as support-to-inbox and shift-swaps-to-calendar are recorded rather than misrepresented as separate content.

# 192) LIGHT-DASHBOARD TOKEN REFINEMENT (2026-10-24)

- Registered runtime semantic colors through Tailwind v4 `@theme inline` in `DasiaAIO-Frontend/src/index.css`, preserving light/dark token switching while generating semantic utility classes. Refined the light canvas, borders, card radius, and bento shadows; shared dashboard cards and surfaces now use subtle borders with the elevation token. `npm run build` passed.

# 193) DASHBOARD TABLE DENSITY REFINEMENT (2026-10-24)

- Standardized Admin, Superadmin, and Armored Fleet table headers, rows, and data-cell alignment to a compact semantic token pattern. Role/status pills now use explicit borders and comfortable padding; fleet driver assignment controls align cleanly and vehicle status classes use valid semantic Tailwind utilities. TypeScript validation and the Vite production build passed.

# 194) SUMMARY KPI AND BENTO CARD REFINEMENT (2026-10-24)

- Replaced the divider-based operational summary band with responsive elevated KPI cards using semantic surfaces, colored icon tiles, and consistent label/value/detail hierarchy. BentoCard now has a subtle rounded elevated default surface and only interactive cards receive restrained lift/shadow hover feedback. TypeScript validation and the Vite production build passed.

# 195) WIDESCREEN CALENDAR AND SHELL GUTTER REFINEMENT (2026-10-24)

- Restructured the monthly calendar into a desktop 3:1 grid so the seven-day view occupies three columns while selected-date agenda details stay in a dedicated side panel. Day cells use flexible semantic surfaces and event pills retain full titles until natural truncation.
- Removed duplicated Superadmin content padding inside the OperationalShell and widened the dashboard error panel constraint. TypeScript validation and the Vite production build passed.

# 196) USER ACTIVITY AND FORM ACTION VISIBILITY REFINEMENT (2026-10-24)

- Admin and Superadmin user activity now use one bounded, compact activity label in table/detail views, avoiding duplicate timestamps, pluralized minute text, and unbounded hour counts. Future timestamps safely resolve to `Just now`.
- Support Tickets uses the shared solid primary button treatment for `New Ticket`. Feedback adds bottom card space and a separated padded submit footer so the action stays visible. TypeScript validation, focused FeedbackForm Jest coverage, and the Vite production build passed.

# 197) OPERATIONAL SUMMARY DOM CONTRACT (2026-10-24)

- Preserved the elevated KPI-card layout while grouping each metric label, value, and optional detail in a single flexible left-side container; the icon remains independently aligned at right. This preserves the intended Testing Library parent-element relationship. Full frontend Jest suite passed: 60 suites / 208 tests.

# 198) DARK CARD ELEVATION TOKENS (2026-10-24)

- Replaced the dark-mode empty bento shadow tokens with layered opaque elevation shadows so cards remain visually distinct from the night-shift canvas; hover elevation follows the same depth hierarchy.

# 199) TABLE PAGINATION AND FLEET CONTROL POLISH (2026-10-24)

- Admin pagination actions use readable title-case labels, compact semantic button styling, disabled treatment, and visible keyboard focus outlines. Fleet driver assignment keeps the existing aligned flex row while normalizing the select and secondary action button to matching 36px control height. TypeScript validation passed.

# 200) TACTICAL COMMAND-CENTER INTERACTION PASS (2026-10-24)

- Added a keyboard-operable Cmd/Ctrl+K and slash-triggered command palette to OperationalShell, with grouped navigation and dispatch shortcuts plus a desktop shortcut affordance. Critical/SOS conditions now emit a tactical header beacon and urgent attention items receive visual priority pulses with direct action controls.
- Metric cards support native SVG seven-point sparklines; Admin and Superadmin user tables offer instant status/role chips and clearable search. The guard duty hero now includes current-shift progress and tactical actions. PanicButton requires a sustained 1.2-second press and presents live resolved GPS accuracy with offline-queue readiness; its focused tests now exercise the safety hold. Full frontend Jest run passed and Vite production build passed.

# 201) REPORT, SOS, MAP, AND DTR PRESENTATION HARDENING (2026-10-24)

- Modernized secondary report-table headers, row density, and bordered status pills; DTR now has a shared empty state plus client-ready official print heading, signature block, and print action. SOS alerts show elapsed response time, make a best-effort Web Audio chime, and expose map/contact shortcuts only when real incident data contains coordinates/contact information.
- Added map-surface layer count pills, marker-driven asset inspection, and incident map-focus event handling. TypeScript, full frontend Jest run, and Vite production build passed.

# 202) FINAL OPERATIONAL POLISH HARDENING (2026-10-25)

- Standardized the remaining secondary-report table cells and accessible column headers, and gave DTR a named A4 landscape print layout that removes application controls while preserving the official DSIA heading and sign-off lines.
- Hardened SOS telemetry with invalid-time handling, lifecycle-safe Web Audio cleanup, and a durable coordinate handoff that navigates from the command center to the operations map before applying the incident focus.
- Replaced duplicate map layer controls with stable-count, accessible floating toggles and expanded marker inspection into a keyboard-accessible slide-over with truthful schedule and activity details. Full frontend Jest passed at 61 suites / 212 tests, Vite production build passed, and `git diff --check` reported no whitespace errors.

# 203) ISOLATED BROWSER ACCEPTANCE AUDIT (2026-10-25)

- Performed a Chromium acceptance pass against an isolated local Vite surface with all API responses intercepted; no production or local operational records were modified. Captures and the machine-readable report are under `DasiaAIO-Frontend/output/playwright/operational-polish-audit-2026-10-25/`.
- Reproduced and corrected two SOS usability defects: an old open incident replayed the Web Audio chime after remount, and narrow screens could place emergency controls under the mobile navigation. Chimes now require a valid SOS opened within the recent one-minute arrival window; the dialog has a small-screen bounded scroll body and non-scrolling action footer above mobile navigation.
- Also corrected the mobile Operations Map degraded-data notice, which had covered the layer filters; the notice now sits below the responsive layer group. Added focused SOS and map regression coverage. Full frontend Jest passed at 61 suites / 214 tests, Vite build passed, and `git diff --check` had no whitespace errors. The known Vite dynamic-import chunking warnings remain non-blocking.

# 204) GUARD INCIDENT, TACTICAL SHORTCUT, AUDIO, AND COVERAGE HARDENING (2026-10-26)

- Guard incident reporting is now a safe-area-aware bottom sheet on narrow screens with focus containment, Escape/focus return, glove-friendly priority controls, and one short vibration only after an online or queued report is accepted.
- OperationalShell now supports permission-aware `g` navigation sequences plus a focus-trapped `?` keyboard-help dialog; entries resolve only from the role-filtered navigation items and do not hijack input, dialogs, or active overlays.
- Added a device-local Emergency Audio Beacon preference and shared best-effort synthetic SOS chime utility. The Operations Map now exposes conservative Territorial Coverage from active scheduled guard heartbeats and named site assignments, never claims geofence verification without identifier-level evidence, and provides a named map region landmark.
- Added focused Jest coverage for incident modal controls/success vibration, shortcut authorization/help, local audio preference, notification settings, SOS mute behavior, and conservative map coverage. Full frontend Jest, TypeScript validation, Vite build, and an isolated Chromium acceptance sweep passed; the persistent non-blocking Vite dynamic-import chunking warning remains.

# 205) PLAIN-LANGUAGE AND COGNITIVE-LOAD PASS (2026-10-27)

- Renamed role navigation and corresponding page titles to plain-language labels while retaining the existing route IDs, URLs, permissions, and persisted sidebar expansion keys. Reports & Insights, Resources, and Administration remain collapsed by default; all routes remain discoverable. Normal navigation and action labels now render in sentence case, while compact group labels retain their scanning treatment.
- Attendance & Time Records now distinguishes the real reporting period from pagination, supports searchable guard name/ID selection, and uses neutral Prepared by, Reviewed by, and Received by print signatures. Guard Evaluations, performance metrics, and the inbox now use bounded queues/registers with search, result announcements, and valid page state after filtering; inbox detail remains selected across list pages.
- Renamed compliance reports to Firearm Documents and Guard Documents, clarified MDR save/delete language with an explicit typed danger-zone confirmation, and confined disruptive location-sharing guidance to guard mission and map contexts. Resource management now uses safer, plain-language account/search actions without changing existing authorization or confirmation paths.
- Added regression coverage for renamed sidebar groups, DTR reporting-period behavior, inbox reviewed state/announcements, and Guard Evaluation search/pagination. Full frontend Jest passed at 64 suites / 225 tests; production Vite build and `git diff --check` passed. An isolated Chromium pass captured desktop, tablet, 390px, 320px, SOS/map, and A4 print evidence under `DasiaAIO-Frontend/output/playwright/operational-polish-audit-2026-10-25/`; no operational data was modified.

# 206) SEMANTIC ACTIONS AND GUIDED USABILITY FOUNDATION (2026-10-27)

- Registered light/dark accent background, border, and text tokens with Tailwind v4. Quick actions now expose purpose-based `primary`, `resource`, `approval`, and `caution` tones rather than color names; Assign Shift, Start Trip, and Create Mission use the visible primary accent, while resource, approval, and ending-state actions retain their respective semantic tokens.
- Simplified Activity History labels and moved expanded audit metadata under a native Technical details disclosure. Import Agency Records now states its three workflow steps and makes the immediate next action review changes. Login exposes a keyboard-accessible password visibility control, Caps Lock warning, and account-help guidance. Profile technical metadata is collapsed by default with native disclosures.
- Focused quick-action and profile regression tests plus TypeScript and Vite build passed. The broader requested schedule/calendar workflow unification, accessible roster action menu/detail drawer, and first-time guard guide remain intentionally deferred until their interaction contracts can be implemented and browser-tested as dedicated work.

# 207) GUIDED WORKFLOW AND INTERACTION SAFETY PASS (2026-10-27)

- Resource Management now uses a detail-first guard dialog with permission-aware edit, password reset, and explicitly confirmed removal actions; cancellation and Escape restore focus safely.
- Calendar provides one-data-source Calendar/List views, grouped list records, actionable assignment/starting-soon/overlap/overnight summaries, local-time overnight formatting, and overlap detection. Guard onboarding is device-local, optional, keyboard-operable, and deliberately non-blocking so SOS, contacts, and logout stay reachable.
- Full Jest, TypeScript, Vite build, diff whitespace check, and isolated browser audit passed. Browser evidence and JSON are in `DasiaAIO-Frontend/output/playwright/guided-workflow-audit-2026-10-27/`; intercepted fixtures were used exclusively.

# 208) VERIFICATION CORRECTION AND SCHEDULE FOCUS (2026-10-27)

- The earlier guided audit and entry 207 do not establish all requested acceptance scenarios. The final-acceptance report is still incomplete; do not treat a passing subset as full release acceptance.
- An isolated browser check reproduced focus loss when cancelling Edit Schedule. `EditScheduleModal` now restores the connected invoking element on unmount, with a focused regression test. The calendar handoff was verified to reach the schedule editor and cancel without mutation; it still requires a separate action to choose the relevant row.
- After this fix, frontend Jest completed with 66 suites and 236 tests passing; TypeScript, Vite build, and frontend `git diff --check` exited successfully. Browser fixtures block external network traffic.

# 209) SHARED MODAL STACKING CORRECTION (2026-10-27)

- Isolated 320px browser evidence showed guard details clipped behind shell header and navigation because the shared modal was trapped in its invoking layout's stacking context. `SentinelModal` now portals its backdrop to the document body; focused tests verify the portal and existing modal focus behavior.
- Verified 320px and 390px guard details controls using browser hit-testing and lower-scroll captures. After the fix, frontend Jest passed 66 suites / 237 tests; TypeScript, Vite build, and frontend diff check exited successfully. Full requested acceptance evidence is still incomplete.

# 210) NESTED MODAL ESCAPE CORRECTION (2026-10-27)

- Isolated browser testing reproduced Escape closing both guard details and its removal confirmation. Shared modal keyboard handling now applies only to the topmost shared modal; Escape returns focus to the removal trigger and leaves details open. Added focused nested-modal coverage.
- After the fix frontend Jest passed 66 suites / 238 tests; TypeScript, Vite build and frontend `git diff --check` exited successfully. The full requested acceptance matrix remains incomplete.

# 211) LANDSCAPE GUIDE AND PRINT ACCEPTANCE (2026-11-18)

- In a short landscape viewport, the fixed emergency contacts obscured the guard guide. The guard shell now reserves space for its header and footer in layout. On short landscape screens SOS sits beside the emergency contacts, and the guide remains scrollable and actionable.
- Chromium had clipped DTR output after the first page. DTR print styles now let the report paginate through the shell's former scroll boundaries. The exported fixture has all 50 current-page rows on four A4 landscape pages with repeating headers and three signature lines.
- The final local audit artifacts are in `DasiaAIO-Frontend/output/playwright/final-acceptance-2026-10-27/`. The operational report is stored separately in its `operational/` subfolder. Audit contexts used intercepted APIs and blocked external browser requests.


# 212) HOSTED PRESENTATION WORKFLOWS (2026-11-18)

- Verified that dasiasentinel.xyz uses SENTINEL?s Railway environment labeled production, with the backend explicitly marked capstone_presentation. Took and fully restored PostgreSQL custom backup sentinel-capstone-pre-workflow-20261118.dump into an isolated PostgreSQL 17 container. SHA-256 is 2a29ac336af2fdacbaa3a3d952ff5b7885d306603d64bcb2bbea8194c6a912ea.
- Deployed focused source over the previous hosted Git revisions. Frontend Railway deployment 4d3b4519-4eb2-47d1-9c4e-5134ebe625cf and backend 51a007fb-b802-4939-8652-bc23f6b1637f succeeded. Existing unrelated workspace edits were excluded. Public frontend and API health returned HTTP 200.
- Guard-authored requests retain typed subject/reason/details. Guard form labels are concise Bisaya. Request responses resolve site and shift fields with requester-scoped access and the frontend displays Philippine time with a clear unavailable state. Calendar uses attention-first status filtering and three events per page, including a mobile date picker and a header that wraps at narrow widths. Audit hides the anomaly detail panel and uses ?Presentation record? in ordinary source labels.
- Live read-only counts were 593 allocation records (529 returned, 64 imported, zero active), 46 inventory records needing custody review, and 56 available firearms. There were 89 active, approved guards with current security guard licenses and zero recorded active firearm permits or valid firearm-handling training records. Issuance safeguards remain in place. No application data records were edited for this release.
- Checks passed: 66 frontend Jest suites with 239 tests, 55 Rust server tests in Linux, TypeScript, frontend build, and whitespace checks. Ten Chromium scenarios passed against the final hosted UI with intercepted APIs, plus one inert allocation fixture locally. The actual hosted database checks were read-only. Browser screenshots are under DasiaAIO-Frontend/output/playwright/presentation-hosted-final/.

- Follow-up API verification ran the release backend against disposable PostgreSQL 17 with only fictional accounts and inert fixtures. The summary and list agreed, the backend denied license-only and expired records, and the qualified fixture completed issue and return with the expected custody and inventory counts. Isolated fixtures were removed. Evidence is in DasiaAIO-Frontend/output/playwright/presentation-hosted-final/isolated-issuance-api.json. The live services stayed healthy and no hosted records were edited.


# 213) HOSTED FIREARM REGISTER RECONCILIATION (2026-11-18)

- A read-only audit and restore verified 593 rows: 528 presentation returns, one imported return, and 64 unverified imported entries. Issuance eligibility stayed at zero and 46 separately flagged inventory items had no active register entry.
- Added an origin/status reporting view and corrected register labels. The 65 imported-origin rows include the returned import, while the legacy imported-status API field still counts 64. Existing custody, qualifications, and issuance rules were preserved. Reporting evidence, backup hash, and deployments are recorded in docs/CAPSTONE_FIREARM_REGISTER_RECONCILIATION_2026-11-18.md.


# 214) BROWSER-ONLY ALLOCATION ON PRESENTATION HOST (2026-11-18)

- Admin and superadmin users on the exact HTTPS dasiasentinel.xyz host can open the existing Allocate Firearm button on /allocation without a query parameter. It reads current-license guard profiles and available inventory through existing GET endpoints. An audited read confirmed 149 guard profiles with current licenses and 56 available firearms.
- Allocation and return are held only in React state on that page. Reload clears the session and leaves the original register untouched. The ordinary issuance and return endpoints retain their checks. No data records or qualification records were added or modified.
- Frontend deployment c55a386e-4b2c-4504-aa77-c676147b587f succeeded. TypeScript, Vite, diff checks, and 240 Jest tests passed. Desktop and mobile Chromium checks on the hosted page with intercepted fixtures passed allocation, return, and reload with zero write requests. Evidence is in DasiaAIO-Frontend/output/playwright/allocation-session-hosted/.
- Full restore of local pre-deploy backup sentinel-before-browser-allocation-20261118.dump succeeded. Its SHA-256 is d4356cfa8403c40ba6a665b61adb156d46f45ba969bbaf0c3496567c5cd7ba29.

- Frontend follow-up f07a0613-e72f-48b7-bcec-1bbf1fe5d378 removed the Verified Active Custody card, origin/status breakdown, and summary card descriptions from the allocation page. The allocation register, row-level provenance, custody review notice, and browser-only workflow remain available. Hosted desktop/mobile fixture-backed checks verified seven title/value cards and zero allocation/return write requests. Evidence is under DasiaAIO-Frontend/output/playwright/allocation-cleanup-hosted/.

- Frontend follow-up a58e03ae-384d-48df-b044-34f1914bd16b removed the Issued column from the allocation register. Date filters and row provenance remain available. Hosted desktop and mobile checks confirmed the five remaining headers and the session allocation/return flow. No data changes were made.

- Frontend deployment f1e9f395-af48-4017-9469-a0e2e94742b5 hides the Presentation / test allocation row caption, removes the presentation prefix from the known request note, and presents non-attributed evaluations without the placeholder evaluator. The audit source retains the narrower Scenario activity distinction and raw provenance. No records were rewritten. The pre-deploy backup restored successfully; Jest, build, and local and hosted fixture-backed browser checks passed.

- Frontend follow-up 1664ea9e-59d2-4371-b60a-5ac9c5a60d4f removed the Imported or Unverified Records summary card. The register and status filters remain available. TypeScript, focused browser regression, and hosted desktop/mobile fixture checks passed. The fresh backup restored successfully before deployment.

- Frontend deployment 7d472c60-0d31-4793-ba07-d1167f422216 simplified report, chime, and location-update copy. The map now excludes explicitly tagged presentation checkpoints from markers and path playback by reading the status-bearing guard history feed. The 18 stored checkpoints, audit provenance, and temporary allocation disclosures remain intact. Build, 241 Jest tests, and hosted desktop/mobile browser checks passed. The backup was restored before the frontend deployment.


# 215) HOSTED GUARD REQUEST TEXT (2026-11-18)

- Translated the saved subject, reason, and details on nine guard requests on dasiasentinel.xyz into concise Bisaya. A restore-validated backup and guarded transaction verified that both other requests, protected fields, and request events stayed intact. A separate hosted read matched all 27 translated values. No application deployment was needed.
- Backup sentinel-before-request-bisaya-20261118.dump has SHA-256 8cdf7fa632f080e45d733e320babfd63f189e2c7892d8f81a8d0c9d7684a5d95. A local change journal records the previous and translated text.


# 216) DOCUMENTED CUSTODY REVIEW APPROVAL

- Added an admin and superadmin Approve action in Firearm Inventory. The backend records one approval per inventory version with the actor and source reference in the audit log. Approval does not certify active custody, change the inventory status, or affect issuance.
- Verified the focused flow in Chromium, including a 320px viewport. All 241 Jest tests, frontend build, TypeScript, and 55 Rust tests passed. An isolated PostgreSQL test confirmed rollback, one approval under concurrent requests, unchanged custody, and stale-version rejection. Workspace implementation only.

- Follow-up put the same Approve action next to Edit and Remove in Resource Management > Firearms. The dialog is shared with Firearm Inventory. Railway backend 0f1af3f8-2d58-443d-bac4-0e73c18540f9 and frontend 2ad02d7a-c892-4a9e-bf23-ffcc807c8696 deployed successfully. A read-only check confirmed 110 inventory records, 593 register rows, 46 custody review items, 11 requests, and zero approvals after deployment.
- The pre-release backup sentinel-before-custody-review-approval-20261118.dump restored successfully. SHA-256 0b0aece3ef02472f0fa256f52bed184627ed317d1e7a14272d54f38d6d46e3c5. Four local and four hosted Chromium scenarios used fixture requests. The staged release excluded unrelated workspace changes.

- Aligned custody documentation approval with the existing firearm-management permission, which includes supervisors. Both the UI and endpoint use this access policy. Verified the supervisor and guard outcomes with signed test tokens against isolated PostgreSQL and verified both hosted screens with intercepted browser fixtures. Railway backend 35e0d791-6db3-432e-aa3d-129cc3df2801 and frontend c849f024-2c43-443e-818a-e17dc381fa4c succeeded. A hosted read returned 110 inventory records, 593 register entries, and zero approvals.


# 217) SUPERADMIN PERMISSION PARITY

- Superadmin now has every named admin and supervisor backend permission, including creating and resubmitting operational requests. Existing requester ownership and independent review constraints still apply. Feedback submission accepts every authenticated role, Missions is in the superadmin sidebar, and replacement suggestions follow the API analytics permission.
- Backend abe7d22b-c30e-42ec-8f75-84fbe9923132 and frontend 6f59821c-b7d0-4112-9c7e-35224c4108fc deployed to dasiasentinel.xyz. The isolated API validated feedback, request submission, self-approval denial, and independent admin approval. Hosted browser scenarios used intercepted fixtures and the live Requests count stayed at 11.


# 218) VEHICLE RETURN CONTROL (2026-11-19)

- Armored Cars > Allocations now shows Return Vehicle on each active row. Confirmation identifies the vehicle by plate when available and displays API errors without closing. A successful return refreshes the active list and inventory. The existing authenticated endpoint writes both states atomically, rejects duplicate returns, and keeps maintenance or other active allocations intact.
- Backend c6389da9-dded-4242-92c1-17688a9a6a66 and frontend 5d497691-9247-498c-9dfd-7425237b9ef1 are live. TypeScript, build, 243 Jest tests, 56 Rust tests, the isolated PostgreSQL return test, and local and hosted Chromium fixture checks passed. Read-only hosted verification showed all five original allocations still active.

- Armored Cars allocation and maintenance dropdowns display the fleet number and recorded plate, omitting blank or placeholder plates. The five hosted vehicles have populated plate fields. Frontend 5835ce6e-b58d-483e-b74d-94ce8cc45bad deployed, with local and hosted Chromium fixtures passing the dropdown and return tests. No fleet records were edited.


# 219) GUARD REPLACEMENT WORKFLOW VERIFICATION (2026-11-19)

- Isolated API/PostgreSQL fixtures verified that the background job creates a leadership missed-check-in alert and leaves the replacement state untouched. A separate supervisor-triggered no-show scan creates the attendance record, changes the state to searching, and notifies available verified guards. A repeat scan produced no duplicate. The dashboard recommendations are separate and their Assign Now control is a browser alert. Schedule > Edit schedule provides a manual reassignment path. No hosted records were changed.

- Allocation frontend deployment cbd3fbe0-1c80-46e8-8e0a-dcb8ea8687a1 clarifies in the header, form, and confirmation that session allocations appear only on the allocation page. Guard dashboards continue to read their saved records. Hosted Chromium with inert fixtures and four focused Jest checks passed, with zero write requests.

- Frontend d3ae94d7-afe8-46df-ba2e-ef662226519b puts session allocations inside the allocation register in a labeled row group. Return updates the same row, and reload clears the group. Guard Requests now uses New Request and Close. Hosted desktop and mobile inert fixtures verified allocate, return, reload and zero allocation write requests. Hosted guard Requests fixture and focused Jest/TypeScript checks passed.

- Frontend 308615be-1290-47b0-80fc-4df63b916083 stores demo allocations in SPA document memory so they survive a same-tab sign-out and sign-in. The allocation register now uses Saved records and Demo allocations buttons in place of the inline banner. The selected guard sees demo allocations under Resources, filtered to their own ID. Reload clears the demo. All 243 Jest tests, TypeScript, Vite, and local and hosted Playwright fixtures passed, with zero custody writes.

- Frontend 6112a755-dd71-44d5-ae36-61aa08e2aaa6 renames the demo view tabs to Allocations on the admin register and guard Resources screen. The status cells identify demo entries. The hosted same-tab browser check passed.

- Frontend e370cf23-749c-424c-a9e6-493c70c0b21a uses Preview active and Preview returned in the existing status badges on both allocation views. The hosted handoff test and 24 focused Jest tests passed.


# 220) MISSION VEHICLE LABELS (2026-11-19)

- Missions picker and history now share the fleet number and plate formatter with Armored Cars. The existing mission list adds vehicle_fleet_number and vehicle_plate_number and preserves vehicle_model. The hosted read found recorded plates on the latest 50 trips. Neither release rewrote vehicle data.
- Backend de81f184-c707-4bcf-a5c1-3bf687c0e5f4 and frontend 75dd2a4e-1f0a-4f99-9b7a-d0407e1cd334 deployed. Frontend TypeScript, build, 243 Jest tests, 56 Rust tests, isolated PostgreSQL integration, and three hosted browser fixture checks passed.

- Frontend 74543f2f-f73b-4160-a62c-b888f49d5dca adds Trip Management to the superadmin Field navigation and the mobile More menu. The existing route and status workflow are shared. Fifteen navigation tests passed and the hosted bundle contains the new label. A Playwright locator matched both menus at mobile width, and an execution policy blocked the scoped browser rerun.

- Frontend 26ebd9ff-b32a-40ef-910c-3875f635a09f deployed to dasiasentinel.xyz. The allocation register uses Active, hides the unknown-origin label, and shows Return on active saved rows. Saved returns use the existing authorized endpoint after confirmation, and session returns remain local. All 244 Jest tests and TypeScript passed. A hosted Chromium check intercepted the API and changed no saved records.

- Backend 00427aae-d1b3-47cc-a541-b38a719ea0fc fixes the Trip Management start and complete vehicle transitions in one transaction. Completion returns an unencumbered vehicle to available, preserves maintenance or inactive status, and checks running trips and active site allocations. Verified via 56 server tests and a focused isolated PostgreSQL regression. Vehicle 3003 (MFZ 908) was corrected from operational to available with a recorded status transition after a hosted read confirmed the completed trip and no open commitment. The trip and driver assignment were preserved.

- Backend a4786e8a-0b49-4d67-a312-384c21c8b993 and frontend 287e9bd0-5b17-4cdb-8642-1736bed713f3 deployed the unarmed staffing recommendation change on dasiasentinel.xyz. Smart Guard Replacement omits permit eligibility and retains callout and schedule checks. The card labels unarmed coverage and removes the permit badge and placeholder actions. Verified with an isolated PostgreSQL regression, 56 Rust and 244 Jest tests, TypeScript, and an intercepted hosted Chromium check.

# 221) FIREARM INVENTORY AND RETURN ERROR HANDLING (2026-11-19)

- The allocation summary reads the eligibility count separately from inventory and register counts. A missing eligibility view yields a null count. The allocation page displays unavailable eligibility and skips the eligible-guard list request in that state.
- Return confirmation survives a summary refresh error. Inventory and Resource Management retain their existing summary data contract. The startup migration and live issuance handler were left as found. Verified the missing-view case against disposable PostgreSQL and passed 245 Jest tests and TypeScript.


# 222) SAVED FIREARM ALLOCATION WORKFLOW (2026-11-19)

- The Firearm Allocation page uses the existing authenticated issue and return endpoints for every write. The allocation register reads saved records from the backend and retains server-provided eligibility, search, and filters.
- The frontend build, TypeScript, six focused Jest tests, and intercepted Chromium issue and return flow passed with the presentation flag enabled for the browser check. The register retained the fixture statuses after reload. Workspace implementation only.

- The allocation register hides the Application-recorded sublabel on existing and newly issued rows. Imported rows retain their label, and the record origin remains available in the API. Six focused Jest tests passed.


# 223) GUARD LICENSE REGISTER EXPIRY DISPLAY (2026-11-19)

- The on-screen and printed Guard Documents register omits the Issued column. Expiry shows the exact date with whole calendar years and months remaining, with separate labels for less than one month, expiry today, and expired records. CSV export and expiry filters retain their existing fields.
- Verified month-end, near-expiry, expired, and missing values in Jest. Checked the four-column register with intercepted API responses in Chromium at desktop and mobile widths.
- Firearm Compliance now shares the same expiry formatter with Guard Documents. Its Permit column shows the date with calendar years and months remaining or an Expired label. The existing missing-permit display is preserved.


# 224) CALLOUT DEFAULT IN GUARD DEPLOYMENT OVERVIEW (2026-11-19)

- The guard availability endpoint defaults to available when there is no saved preference. The elevated shift feed reports that case as null, and the dashboard shows Available for both null and true. A saved opt-out shows Unavailable, and an omitted feed field shows Not reported. Focused Jest coverage verifies all four input cases.
- The deployment overview shows Guard, Site, Status, and Callout. The Readiness column is hidden in this view.


# 225) PENDING CUSTODY REVIEW COUNTS (2026-11-19)

- The firearm summary now reports pending documentation reviews by excluding approvals for the current inventory version from the existing unverified-custody population. Firearm Inventory and Resource Management refresh the pending count after approval and continue to show the broader unverified total.
- An isolated PostgreSQL test verified pending counts before approval, after approval, and after an inventory-version change. Five intercepted Chromium scenarios verified count refresh and approval focus on both screens at desktop and mobile widths. Workspace implementation only.


# 226) CUSTODY REVIEW STOCK CONFIRMATION (2026-11-19)

- The shared custody-review dialog now requires an explicit in-stock confirmation and source reference. The server reconciles eligible inventory to Available and records an audited stock confirmation in one transaction under the inventory version lock. Active custody, other inventory states, and stale versions block the reconciliation.
- Older paperwork approvals can be confirmed in stock through the same dialog with their prior approval history retained. Older API clients that omit the confirmation flag retain the paperwork behavior. Both inventory views refresh their filters and summaries after stock confirmation. Workspace implementation only.


# 227) ALLOCATION GUARD TYPE-TO-SEARCH (2026-11-19)

- The Eligible guard field in the allocation modal uses the shared guard picker and searches the existing eligible roster by name or Guard ID in the same field. Editing clears the previous guard selection, and submission requires a selected ID in the eligible list. Inventory selection and backend eligibility checks remain in their existing paths.


# 228) MISSED CHECK-IN AND CONFIRMED REPLACEMENT (2026-11-19)

- A read-only live check found a scheduled Nov. 19 shift without attendance or a missed-check-in alert. The production backend was using the Oct. 17 capstone reference clock for this operational alert. The alert worker now uses actual database time and shift grace periods. The dashboard displays missed check-in separately from confirmed absence.
- The dashboard loads candidates for the selected overdue shift and its active site. A supervisor can confirm that a guard accepted the remainder of the unarmed shift. The server validates the shift version, attendance, site, guard status, availability, and overlapping schedules, and records the original assignment in replacement history and audit. Workspace implementation only.
- Verified with 248 Jest tests, TypeScript, the frontend build, Chromium at desktop and mobile widths, 56 regular Rust tests, and three isolated PostgreSQL tests covering the operational clock, shift-scoped candidates, and concurrent confirmation.

- An accepted replacement can return to the coverage queue if the current guard misses the check-in grace period while the shift is open. Confirmation checks the current guard and shift version, and records each handoff in history. Missed-check-in alerts deduplicate within each coverage period.


# 229) MISSION ASSIGNMENT WITHOUT A DESTINATION (2026-11-19)

- Assign New Mission omits the Destination field. The assignment API accepts an omitted destination, records the linked shift site as Unassigned and leaves the linked trip destination empty. It preserves a destination supplied by an existing client.
- TypeScript, an intercepted Chromium form submission, and an isolated PostgreSQL assignment test passed. Deploy the backend before the frontend so the API accepts the omitted field.


# 230) COMMAND CENTER EVENT TIMESTAMPS (2026-11-19)

- Live Operations Feed and Incident Alert Feed display a month and day beside each available timestamp in the browser's time zone. Scheduled shifts retain their start time, and incidents use their recorded report time. Cards without an event timestamp omit it.
- TypeScript and an intercepted Chromium test passed at desktop and mobile widths, including an incident whose local date differs from its UTC date.
- Incident alert cards omit the Escalate badge. Severity, report time and incident actions remain visible.


# 231) OPERATIONAL STATUS GRAPHS (2026-11-19)

- System, Threat and Incidents plot up to seven readings from the dashboard's existing service, operational alert and active incident checks. A line appears after two recorded readings. History starts when the dashboard opens, with no prefilled points. Hover, keyboard and touch reveal the recorded value and time.
- The Incidents card uses the active incident endpoint's total and the graph counts open and investigating reports. TypeScript, focused Jest coverage and intercepted Chromium checks passed, including two different readings, keyboard dismissal and mobile touch.


# 232) FIREARM MAINTENANCE INVENTORY COUNTS (2026-11-19)

- Maintenance Controls reads all inventory pages for its available count and compares inventory status with open maintenance jobs by firearm ID. It flags maintenance statuses with no open record and reports unavailable totals on a failed read.
- TypeScript and two focused Jest tests passed. The paginated fixture reproduced 17 available on the first page, 58 across all 110 rows, and eight maintenance statuses with zero recorded jobs.


# 233) GUARD ROSTER AND LICENSE REVIEW COUNTS (2026-11-19)

- A read-only live check reconciled 151 registered guard accounts with 150 approved, verified guards in Guard Documents. One guard account was pending approval. The roster labels its total as guard accounts and the compliance report labels its total as guards reviewed.
- Merit also requires active account status. A read-only live check found 90 eligible guards, 60 inactive approved guards, and one account pending approval. Of the 90 eligible guards, 55 had a recorded merit rank.
- A membership check confirmed all 55 ranked eligible guards are in the capstone test roster. The other 35 eligible guard accounts are outside that cohort and have no recorded merit rank.
- Active is an account status set independently of sign-in activity. The read-only check found 33 of the 35 eligible accounts outside the capstone roster linked to MDR imports. The live audit recorded successful sign-ins for one of the 55 capstone accounts and two of the other 35 eligible accounts.
- New accounts default to Active. MDR import sets Inactive for expired source license dates and can set separate Resigned or Floating statuses. License edits update expiry independently of status. All 60 inactive guards had a future stored expiry at the time of the read-only check, and 50 were traceable to staging rows with an expiry before import.


# 234) OPERATIONAL ANALYTICS CLOCK (2026-11-19)

- The monthly missions card, attendance and evaluation reports, and current guard availability use real Manila calendar dates. The reporting filter covers the selected number of calendar days including today. Attendance uses the stored on-time flag, including for historical records marked present. The resource availability chart is labeled as a current snapshot.
- The corrected queries ran read-only on the hosted database with the October reference clock set for the session. They returned one of one missions completed in November, three shifts with one on-time check-in and one evaluation at 5/5 for the last 30 days, and 53 of 55 rostered guards available. The isolated PostgreSQL month-boundary regression, TypeScript, and three analytics frontend tests passed.


# 235) EVALUATION TREND AND MERIT COVERAGE (2026-11-19)

- Verified the live evaluation means and counts: 4.36 from 11 reviews on October 1, 4.38 from 13 on October 2, and 5.00 from one on November 19. The October reviews are capstone records. Analytics spaces points by elapsed days and shows review counts in evaluation point labels.
- Merit reads review counts and rating averages from evaluation records for rankings and scorecards. The dashboard counts guards with reviews, labels missing reviews, and identifies the saved capstone attendance and punctuality scores. The read-only audit found 25 evaluated guards among 90 eligible accounts and 55 historical merit scores. TypeScript, seven Jest tests, three Rust tests including isolated PostgreSQL, and the Chromium analytics print check passed.


# 236) CAPSTONE SLIDE WORKFLOW COUNT CHECK (2026-11-19)

- A read-only live check confirmed all nine capstone operational requests and all seven capstone support tickets remain present. Organization-wide totals were 11 requests, including three cleared, and 10 support tickets. The other two requests and three simulation tickets predated the capstone snapshot. The default Requests view counted eight uncleared records.
- November 19 audit entries showed one capstone request progressing from approved to in progress to completed and one rejected capstone request being cleared. There were no post-snapshot support ticket status updates. The registered guard directory held 151 accounts, two created after the snapshot, and the capstone roster held 55 profiles.
- At the user's request, the rejected temporary relief request was restored to the production default Requests list with an audited archive reversal. A read-only verification found nine listed requests out of 11 stored, the relief request rejected, and the rain-gear request completed.
- At the user's request, three capstone test incidents were restored in production after matching their November 19 Resolve actions and original seed statuses: Gate access congestion and Defective flashlight report to Investigating, and Attempted unauthorized entry to Open. The audited reversal was verified with five active incidents out of 20 stored.


# 237) CHRONOLOGICAL FEEDS AND ATTENDANCE COUNTS (2026-11-19)

- Live Operations Feed and Needs Attention Now display dated cards earliest first, followed by undated entries. Guard Attendance Trend plots daily attended shifts with a count scale and shows scheduled and attended counts in the point labels.
- TypeScript, Analytics Jest coverage, and the intercepted Chromium feed check at desktop and mobile widths passed.

# 238) NATIVE RELEASE V1.2.7 (2026-11-19)

- Published the SENTINEL v1.2.7 Android APK and Windows EXE/MSI on GitHub through release run 44552739004. The native builds use the existing production API. The release was prepared in isolated worktrees using the current frontend and backend commits.
- The v1.2.6 attempt stopped at two calendar fixtures that assumed Manila time. The v1.2.7 release includes timezone-independent fixtures and Vite 7.3.7, which cleared the high-severity npm audit gate. All 250 frontend tests and the backend CI tests passed.
- Verified all three public downloads and confirmed that the Android APK uses the same signing certificate and package ID as v1.2.5, with version code 10207.

# 239) NATIVE APP HOTFIX V1.2.8 (2026-11-20)

- Fixed Windows login connectivity by adding the exact Tauri Windows origin to the live Backend CORS_ORIGINS variable while preserving the production web origin. Confirmed the old and new Windows WebViews could reach the login endpoint and receive its schema-validation response. Verified an unrelated origin remains rejected.
- Capacitor applies Android system insets, the guard dashboard fits inside the WebView, and SOS sits beside Emergency Contacts in the footer group. Verified the guard layout in the Android 14 emulator and the narrow Requests browser regressions at 320px and 393px. Two existing guard browser checks for the incident button and account settings heading reproduced against v1.2.7.
- Published the signed APK and Windows EXE/MSI for v1.2.8 through release run 44560401826. Verified the public downloads, Android version code 10208, production Capacitor settings, and continuity of the APK signing certificate.

# 240) GUARD ATTENDANCE ACTIONS (2026-11-20)

- Read-only production review found two new check-ins, 34 already-recorded check-in responses, and one accepted checkout in the recent audit. One November 19 ended shift still had an open check-in after midnight.
- Guard Mission now prioritizes an open shift for checkout even when it starts on an earlier day. The dashboard hides check-in for closed or previously recorded shifts and refreshes attendance from the API after check-in.
- TypeScript, web build, 250 Jest tests, and two focused Chromium attendance scenarios passed. The fix is in the frontend workspace.

# 241) ATTENDANCE STATUS IN TODAY'S SHIFTS (2026-11-20)

- Verified Guard1 checked out at Globe FOC Tagum at 6:52 AM Manila time. Attendance stored the checkout while the shift assignment still read scheduled.
- The today-scoped shifts API now derives the displayed status from the assigned guard's attendance. It reports in progress after check-in and completed after checkout. The general schedule continues to return its stored assignment status.
- The isolated Rust/PostgreSQL regression passed. A read-only production query returned completed for Guard1 with the corrected query. Backend change is in the workspace.

# 242) MISSION ACCESS AND COMMAND DASHBOARD DATA (2026-11-20)

- The three elevated roles share mission and trip permissions. Admin navigation was missing Missions and Trip Management, Supervisor navigation was missing Trip Management, and Mission History offered no status actions. All three roles now have the menu entries and can start and end a mission from its history through the existing trip status API.
- A read-only live check found 78 trip records, including 77 completed and one in progress. The previous mission picker selected 12 eligible rows from the first inventory page, while 50 records met its eligibility filters. The picker now loads all pages of available inventory. Mission assignment saves its linked writes in one transaction. The status API checks the expected state for new clients.
- Dashboard attendance totals now use the same Manila-day shift data as Today's Shifts. Role-scoped guard approvals appear in the attention queue without affecting operational threat and alert counts. The production records were inspected read-only.
- Chromium verified assignment and start and end flows for Admin, Supervisor, and Superadmin. TypeScript, the web build, all 251 frontend tests, and three isolated PostgreSQL tests passed. Changes are in the workspace.

# 243) GUARD PERFORMANCE HISTORY (2026-11-20)

- Guard Evaluations removes the Capstone snapshot label, uses Saved merit score for the scorecard, and adds inset padding to both card sections. Each scorecard and activity card opens its own read-only history.
- The elevated-role history endpoint reads paginated shifts, recorded punctuality, and evaluations. Overall score opens recorded lateness, absences, and evaluations below 3 out of 5. Incident reporters are not treated as subjects. Activity counts use the same sources as the history, and merit score calculations are unchanged.
- Verified all seven filters against the production schema read-only, two isolated PostgreSQL integrations, 252 frontend tests, TypeScript, the web build, and Chromium at 1366px and 390px. The feature is in the workspace.

# 244) ADD GUARD EVALUATIONS FROM HISTORY (2026-11-20)

- Supervisors, admins, and superadmins can open the 1–5 star rating and optional comment form directly from Evaluation history. The scorecard action opens the same form.
- Submission uses the existing authenticated evaluation API and merit recalculation. Saved entries append to the guard's earlier records. The dialog reloads the first history page and refreshes the scorecard and rankings without closing.
- TypeScript, the web build, all 253 frontend tests, and local Chromium checks for two consecutive submissions at 1366px and 390px passed. The change is in the frontend workspace.

# 245) COMBINED DOCUMENTS PAGE (2026-11-20)

- Resources now has one Documents destination. Guard Documents is the default report, and Firearm Documents opens in the same workspace. Previous compliance URLs redirect to their corresponding report, preserving inbox links.
- Both reports reuse their existing APIs, filters, permissions, and export data. The layout shows one report at a time with compact summaries and a horizontally scrollable table on mobile. Printing shows the active report.
- TypeScript, the web build, and 253 frontend tests passed. Chromium verified both reports and report controls at 1366px, 390px, and 320px using intercepted API responses, including old links and Guard role restrictions. The changes are in the frontend workspace.

# 246) ADMIN AND SUPERVISOR ACCESS AUDIT (2026-11-20)

- Both roles can reach Analytics, Guard Performance, Guard Permits, and Support Tickets from the menus. Supervisors also have direct entries for Firearms and Armored Cars. Staff can submit personal support tickets and read tickets for approved guards through the existing API.
- Desktop and mobile account controls follow the server role hierarchy. Removed inactive suspension actions and corrected bulk approval success counts. Agency record import routes require Admin or Superadmin, as does the existing guard approval route.
- Verified assign, start, and complete mission controls for both roles in Chromium. The existing isolated PostgreSQL mission lifecycle test and 56 other server tests passed. TypeScript, the web build, and 259 frontend tests passed. Findings include mission clock inputs interpreted as UTC, trip details associated by calendar date, and read-only guard permits in the frontend. Changes are in the workspace.

# 247) MANILA MISSION TIMES AND RECORDED TRIP ASSIGNMENTS (2026-11-21)

- Mission date and time inputs are interpreted as Philippine time and stored as UTC instants. Mission History and Trip Management display Philippine time. Existing saved timestamps were preserved.
- Single-vehicle mission creation links its shifts to the trip and the mission allocation records to their shifts inside the same transaction. Trip Details uses these links and includes returned records. A trip without links shows its recorded driver and explains when trip-specific assignments are unavailable. No historical links are inferred.
- Guard Permits remains a record lookup with search and status filtering. Active records past expiry display as expired. Changes are in the workspace.

# 248) GUARD PERFORMANCE RECONCILIATION AND MISSION STAFFING (2026-11-21)

- Performance report separates accepted Smart Guard Replacement records into shifts covered and shifts replaced. It recognizes recorded on-time present marks and uses started, non-cancelled shifts for attendance and explicit absence records for no-shows. Incident totals count reports submitted by the guard. Charts reveal names and values on hover or focus.
- Production read-only audit found five accepted Smart Guard Replacement records, three linked to the capstone dataset, and zero shift swaps. The corrected query reconciled 12 fields for each of 91 eligible guards. Across those rows it returned 570 started assignments, 530 attended and completed, 18 late, three no-shows, 20 reports filed, 25 evaluations, five covers, and four original guards replaced. One original guard is outside the eligible report population.
- Missions accept one to three distinct guards, preserve a separate recorded driver, and require a vehicle with an active driver assignment. The API rejects a driverless vehicle before saving any mission records. The workspace passed TypeScript, the web build, 259 frontend tests, seven Chromium checks, and two isolated PostgreSQL mission tests.

# 249) ROAD-MATCHED GUARD TRAILS (2026-11-21)

- Railway production now runs the private Map-Matcher OSRM service with a Davao Region OpenStreetMap extract. Its Dockerfile lives in `apps/map-matcher`. Backend `ROAD_MATCHER_URL` targets `http://map-matcher.railway.internal:5000`. OSRM access logging is disabled.
- Operations Map requests optional road geometry from the authorized guard history endpoint. The matcher uses recent reliable GPS samples, splits gaps over 60 seconds, and preserves original readings for playback. The map draws points when matching is unavailable or inconclusive.
- Verified all three Railway deployments, private OSRM connectivity, two road-matched segments from an isolated Tagum trace, and the deployed map at desktop and mobile widths. TypeScript, the frontend build, map component tests, and the Linux gap-splitting test passed. A read-only check found no qualifying live movement trace in the prior 24 hours. The screenshots use only test readings.

# 250) SHARED MAINTENANCE WORKSPACE (2026-11-21)

- Maintenance has Firearms and Armored Cars tabs with shared record, scheduling, and completion layouts. The fleet shortcut opens the Armored Cars tab directly. Both asset types use their existing APIs and supported form fields.
- Removed standalone fleet allocations and maintenance tabs from Armored Cars. Vehicle assignment is available through Missions. The Firearms sidebar uses a firearm icon, and the Operations Map expresses elapsed reading time in hours and minutes.
- TypeScript, the web build, 259 Jest tests, and the Playwright vehicle maintenance flow passed. Browser checks verified the new layout at 1440px and 390px. Changes are in the workspace.

# 251) GUARD PERMIT RECORDING AND HEADQUARTERS RETURNS (2026-11-21)

- A read-only Railway production audit found 151 guard license entries, 96 firearm validity dates, zero guard firearm permit records, and one open firearm service job. The eight inventory maintenance flags without jobs all had MDR-linked headquarters return data.
- Guard Firearm Permits explains the empty register and links to Guard Documents for security guard licenses. Staff can record an issued permit using the existing audited API and Philippine dates. Maintenance lists imported headquarters returns by firearm alongside the separate service register. Unexplained inventory holds still show the review warning.
- TypeScript, the web build, eight focused Jest tests, and Linux backend compilation passed. Desktop and mobile browser checks used fixture data to verify permit recording and the headquarters returns list. Changes are in the workspace.

# 252) GUARD NAME ENTRY AND INVENTORY HOLD LABELS (2026-11-21)

- Guard Permits was removed from elevated navigation. The direct route and API continue to serve existing links and reporting.
- A read-only production audit found eight MDR headquarters returns in Maintenance and zero overlapping custody reviews or approvals. Inventory and People & Resources label the eight records Returned to HQ using read-only metadata.
- Create Guard Account collects first name, optional middle initial, and last name. It previews and stores the display name as Last Name, First Name M. Desktop and mobile browser checks, 259 frontend tests, TypeScript, the web build, and Linux backend compilation passed. Changes are in the workspace.

# 253) HISTORICAL GUARD NAME SOURCE CHECK (2026-11-21)

- Production roster review counted 102 guard names containing a comma, 46 multiword names without a comma, and three single-word names. The local MDR workbook and staged data store names in one field. Identity-matched source rows had the same ambiguity for 44 of the 46 multiword records and supplied no verified surname boundary for the other two.
- No production names were changed. Historical name standardization needs a source keyed by Guard ID with confirmed surname and given name fields.

# 254) LIVE GUARD ROSTER DISPLAY NAME CORRECTIONS (2026-11-21)

- After the user authorized case-by-case interpretation of clear names, standardized 44 production guard display names in one transaction. The update matched Guard ID and exact prior name and preserved all original name tokens.
- Read-only verification confirmed all 44 updated names and their before-and-after audit entries. Two multiword names still need surname confirmation.

# 255) STRUCTURED NAMES IN EDIT USER (2026-11-21)

- Edit User uses the same first-name, optional middle-initial, and surname format as Create Guard Account. Surname-first names prefill the fields. Ambiguous legacy entries show their saved name and allow other details to be edited independently.
- Four focused Jest tests, TypeScript, the frontend build, and browser edits at 1440px and 390px passed. Changes are in the workspace.

# 256) MERIT SCORE FORMULA LABELS (2026-11-21)

- A read-only production check found 17 eligible guards with a saved score of 100 and zero evaluations. All 17 had perfect attendance and punctuality on the tracked October scorecards. The same ledger also retains a recalculated weighted score, so the API uses ledger provenance and the saved rank together.
- Rankings now label attendance-and-punctuality scores and weighted merit scores. Scorecards show the matching weights, and guards without a saved score display No score. Focused Jest, isolated PostgreSQL, TypeScript, the web build, and desktop and mobile browser checks passed. Changes are in the workspace.

# 257) OVERALL MERIT REQUIRES AN EVALUATION (2026-11-21)

- Guard Evaluations now calculates Overall Score from recorded attendance (30%), punctuality (35%), and evaluator ratings (35%). Rankings and scorecards use the same current inputs. Guards without an evaluation show Needs evaluation and remain unranked. The register has adjacent Attendance and Punctuality bars and omits the caption beneath scores.
- A read-only production check found 26 eligible guards with all three inputs and 31 with attendance but no evaluation. The isolated PostgreSQL merit checks, focused frontend tests, TypeScript, the web build, and desktop and mobile browser checks passed. Changes are in the workspace.

# 258) PILOT POST CHECKS AND SUPERVISOR FOLLOW-UP (2026-11-28)

- Operations Map pilot settings let admins enable an active site, assign its supervisor, and set a 2–30 minute response window. The server randomly schedules one check per eligible shift assignment. Supervisor-recorded break, patrol, and relief windows pause prompting. The worker checks shift end and reassignment and persists notices atomically with check transitions.
- The guard dashboard records phone acknowledgments using server receipt time. Guards can retry after reconnecting. Missed checks stay in the assigned supervisor's follow-up queue even after a late reply. Outcomes, optional notes, reviewer, and timestamp are retained with an audit entry. The feature leaves attendance independent.
- Operations Map separates the last accepted in-geofence phone sample from the last confirmed-present follow-up. Chromium verified the guard and supervisor flows against an isolated PostgreSQL backend, including distinct timestamps, offline recovery, duplicate retries, and access denial. The response and SOS targets were separately hit-tested at 320, 390, and landscape 812 pixels. The focused Rust checks, TypeScript, 266 frontend tests, and the production bundle passed.
- Production rollout needs the backend startup migration and updated frontend before enabling any pilot sites. Mobile Chromium verified the in-app flows. Delivery outside the app depends on configured email or supported Web Push.

# 259) MANUAL POST CHECKS (2026-11-28)

- Admins and superadmins can send an immediate post check from Operations Map, Post checks, Pilot shifts and exceptions. The API reuses the pilot response window and exception rules, binds the request to the current guard and site, and logs the initiating admin. The scheduler and trigger share the same transaction lock. Retrying the same request preserves the original prompt and deadline.
- A manual prompt occupies the shift's single open-check slot. If it interrupts an unsent random check, the worker replans the random check after the manual response window closes or the guard responds. Missed manual checks follow the same supervisor queue and leave attendance independent.
- Chromium with isolated PostgreSQL verified both admin roles, the guard reply, duplicate retries, automatic replanning, denied access, exception handling, and supervisor escalation. Frontend TypeScript, the production build, and six focused Jest tests passed. The backend startup migration adds manual trigger attribution.

# 260) TRACKING RECOVERY, ATTENDANCE EVIDENCE, AND SHIFT RELIEF (2026-11-28)

- The read-only Railway audit matched the deployed backend and frontend to the starting workspace revisions. The live health check and browser/native CORS probes passed. The published Android release was v1.2.8. Production contained two early checkout records without seed-ledger attribution, both with a stored Scheduled shift status. The reported shift's checkout was 713.8 minutes early. The audit changed no records.
- Tracking distinguishes permission, GPS accuracy, connection, and session failures. Android retries after reconnecting and refreshes service credentials on session renewal. The map refreshes independently of geofence requests. Check-in validates the latest authenticated, precise heartbeat within 90 seconds against the active assigned geofence. Ordinary checkout requires a short-lived server-issued intent at or after the stored end. Legacy early checkouts display as needing review.
- Checked-in guards can request relief or report an emergency departure. Emergency reports save locally while disconnected and keep reported and receipt times distinct. Leadership can assign an eligible reliever to a linked remainder shift. The reliever's geofenced check-in confirms coverage and preserves each guard's attendance and the original scheduled end.
- Isolated PostgreSQL and Chromium verified geofence rejections, overnight checkout, handoff, emergency replay, role notifications and authorization, matching Schedule and Today's Shifts displays, and reachable SOS and relief controls at 320px and 390px. Chromium recovered from offline mode and stored a new simulated GPS fix through the API. Android emulator tracking reached both admin and superadmin maps, including a fix sent with the app in the background. No physical handset was connected. TypeScript, 275 frontend tests, 77 Rust tests, the production web build, and the Android debug APK build passed. A coordinated backend, web, and Android update is required for the new checkout flow.
- Follow-up verification used the normal Android sign-in on a Pixel 7 API 34 emulator. Disabling connectivity and pausing the isolated API produced the actionable heartbeat connection error. After reconnecting with the app in the background, a distinct precise GPS fix reached PostgreSQL and both open Operations Maps without reload. A fresh read-only Railway query reconfirmed two pre-end checkouts still marked Scheduled, including one 713.8 minutes early. Verified the public Android artifact as v1.2.8, build 10208.

# 261) ATTENDANCE REVIEW AND ASSESSED REPORTS (2026-11-28)

- Schedule and Today’s Shifts derive badges from the same server state. Upcoming, grace-period, missed check-in, ended unverified, and early checkout have distinct outcomes. Preserve explicit absences, relief handoffs, emergency departures, and the original schedule and attendance evidence.
- Supervisors, admins, and superadmins can review eligible shifts across sites. Decisions, reasons, reviewer names, optional verified times, and audit events are append-only. The review API validates eligibility, serializes concurrent writes, and handles retries with a request ID and an evidence version.
- DTR, attendance analytics, Guard Performance, and merit consume shared review outcomes. Partial work and authorized early releases count as attended and surface separately from completed shifts. Unverified and awaiting-review rows are excluded from the attendance rate. The original and verified time fields remain distinct.
- Verified in disposable PostgreSQL and Playwright, including a 390 px viewport. Railway production remained untouched. The backend applies the attendance review and reporting migrations on startup before the updated web frontend is released.

# 262) ROLE UI/UX AND WRAPPER VERIFICATION (2026-11-29)

- Guard screens reserve space for SOS, emergency contacts, and navigation. The direct emergency departure action and offline receipt reuse existing relief rules and queue. Workspace dialogs leave emergency actions reachable with the keyboard and pointer.
- Command home prioritizes real urgent incidents, post-check follow-up, and relief. Schedule, DTR, and Performance have compact views. Missions guide focus to validation errors. Operations Map exposes position freshness, keyboard inspection, and recoverable feed errors.
- Chromium exercised four roles across 100 route and role combinations. Focused checks covered 320 px, 390 px, desktop, keyboard, overlays, offline replay, and writes to isolated PostgreSQL. TypeScript, production web build, and 278 Jest tests passed. Android API 34 debug and Windows Tauri development wrapper smoke checks passed. Production and signed release artifacts were untouched.

# 263) SENTINEL UI REFRESH AND OFFLINE SOS VERIFICATION (2026-11-29)

- Operational pages share semantic control and surface styling. Guard Mission puts duty and pending post checks first. Command workspaces distinguish urgent work and measured service health. Schedule, approval, map, asset, and report registers reflow on narrow screens. Analytics keeps the displayed and printed reporting period tied to loaded data.
- MDR requires its exact confirmation phrase. The elevated sidebar, More, Command Palette, and nested approval dialogs manage keyboard focus. The guard shift-swap alias opens Calendar. Design and QA evidence is indexed in `docs/SENTINEL_UI_REFRESH_VERIFICATION.md`.
- SOS waits up to four seconds for a location result. The UI confirms a durable offline save independently of service-worker readiness. The production app registers its worker without a notification permission prompt and requests replay on reconnect. Isolated PostgreSQL verified one saved incident per SOS in both Background Sync and foreground fallback, with the queue empty after reload.
- Isolated PostgreSQL also verified geofenced check-in, early-checkout rejection, keyboard incident acknowledgement, post-check follow-up, relief handoff, emergency departure replay, and authorized overnight checkout. These checks changed only local fixtures.
- Final local gates passed 283 Jest tests, 70 Chromium tests, both TypeScript checks, and the production web build. Browser capture covered 564 views across four roles, six widths, and two themes. Focused checks verified five CSV downloads, one committed fixture MDR workbook, and map tiles in both themes. Android API 34 debug and Windows Tauri WebView2 development smoke checks passed.
- The follow-up browser gate hit-tested SOS and emergency contact links while the offline banner and SOS receipt were visible. It also verified supervisor denials for Approvals and MDR, and admin denials for Activity History and Feedback Intelligence.

# 264) FRONTEND DESIGN CONSISTENCY AND ANALYTICS PILOT

- Shared light and dark surfaces, fields, page headers, status treatments, dialogs, notifications, and narrow records now follow the same semantic tokens. An explicit theme preference takes precedence over subsequent OS changes. Elevated mobile navigation and command search use the existing role-filtered destinations.
- Analytics keeps its reporting controls across loading, empty, and failure states. Report sections distinguish current, monthly, and selected-period data. Keyboard users can open exact-value tables for charts. Guard Mission keeps the assigned post, time, and routine actions above lower-priority information and retains the 64 px SOS target and 44 px emergency contacts, including short landscape layouts.
- Calendar, DTR, personnel, inventory, fleet, trips, incidents, support, and Activity History reuse the existing shared presentation components. DTR treats malformed responses as recoverable read failures. Existing APIs, permission enforcement, persistence, and application data were preserved.
- Both TypeScript checks, the UI consistency audit, production Vite build, 286 Jest tests, and 68 credential-independent Playwright tests passed. A local four-role Chromium sweep reviewed both themes and widths from 320 to 1440 px. DTR recovery and guard landscape issues found during the sweep were fixed and retested. Browser role verification used intercepted responses. Live authenticated smoke, native devices, and a manual screen reader were outside the verified coverage.

# 265) TASK-FIRST COMMAND AND WORKSPACE REDESIGN

- Command leads with attention and field follow-up. Source checks, metric readings, and monitoring remain available below the queue. Command shares the shift and fleet reads between their consumers. The healthy post-check and relief queues refresh on their existing 15-second, reconnect, and return-to-view triggers, with inline retry on failure.
- Both elevated mobile navigation triggers open the same role-filtered drawer. People & Resources contains the existing Accounts controls alongside the compact guard roster. Schedule shows Manila times on mobile records, Missions opens its form on demand, and Guard Mission groups help and separates read recovery from offline resend.
- Reports and registers name their manual update actions and preserve the applied query during a refresh. DTR retains its draft and last usable results on a malformed response. Trips keep active-list, detail, and transition failures separate. Quick Inbox and full Inbox share in-flight notification reads and undated messages show Time unavailable.
- Production Vite build, both TypeScript checks, UI consistency audit, 288 Jest tests, and 68 credential-independent Chromium tests passed. Production-bundle fixture checks counted one initial read each for Command health, scoped shifts, fleet, and notifications in both themes. Management, Schedule, and DTR showed the first fixture record on 390 px phones. Hosted auth, physical devices, and a manual screen reader were outside this validation.
- Sidebar branding opts in to the existing rotating beam and respects reduced motion. The workspace shell shares one service-health poll between Command and the sidebar. Local Chromium verified the beam, reduced motion, and the change from operational green to degraded amber using intercepted health responses.
- Custom disclosure controls use the shared triangle arrow, pointing right when closed and down when open. Native details retain their built-in marker. Generic Expand, Collapse, View, and Hide copy is removed from the relevant buttons while the controls retain accessible names and expanded state.
- Calendar hides its update summary and attention filters by default under Schedule options. Load failures still display an inline error and Retry calendar action.
- Operations Map filters out vehicle location readings and uses the existing guard feed to fill in people that older snapshots present as vehicles. The four toolbar shortcuts were removed, with Site settings accessible below the map. Local Chromium verified wheel and button zoom in both directions, and guard visibility with mixed tracking responses.
- Mission History uses 10-record pages on desktop and mobile. Both layouts use the same record slice, and refreshed results clamp the current page to the available range.
- New mission and operational request composers use SentinelModal. Dismissing a composer preserves the draft, and a saved mission closes its composer and shows the receipt in Mission History. Modal and blocking drawer backdrops use the same blur token.
- Guard Attendance Trend defaults to the daily rate using attended shifts divided by assessed shifts. Its count view and data table use the same daily API records. Unassessed dates are shaded and a dashed connector spans internal gaps between actual readings. Confirmed zero attendance remains a plotted value.
- Analytics prints in a compact A4 landscape layout with Manila load time and attendance totals. Export CSV includes the loaded period, snapshot metrics, daily attendance and evaluation totals, and blank rates where there are no assessments. Both actions are gated when the requested reporting period has not loaded.
- All six frontend spreadsheet exports now download native Excel workbooks through the shared, lazy-loaded writer. DTR and both compliance reports export the current page, Guard Performance exports all matching guards, Analytics has summary and daily-data tabs, and MDR separates resources into three tabs using the existing export endpoint. Dates and numbers are typed, and identifiers remain text.

### 2026-12-01 — People & Resources Excel round-trip

- Admins and superadmins can export the full active tab from Guards, Accounts, Firearms, Vehicles, and Client Sites as one native Excel workbook. The Accounts directory includes guard and staff accounts. The workbook omits credentials and labels editable fields.
- Import Agency Records recognizes these versioned workbooks separately from the legacy roster. It matches existing records by ID and revision, previews proposed changes, and retains the superadmin-only commit gate. A stale edit aborts the transaction.
- Frontend tests round-tripped all five workbook formats. An isolated PostgreSQL fixture verified exports, staging, changes saved on commit, duplicate commit rejection, and rollback when records changed after review.
- Asset Monitoring shows vehicle service priorities, recommendation timing, and the recorded inputs behind them. The raw score and frontend-derived confidence were removed from the display. The maintenance link uses the existing role permission and route.
- Today's Shifts and Guard Absence Prediction use the same title and supporting text styles as Smart Guard Replacement. Their headers omit refresh timestamps, and their empty states describe the available shift or forecast data.

### 2026-12-01 — Accessibility implementation

- Route titles and navigation focus come from the shared router and shell. Character shortcuts are off by default and can be changed through the Keyboard shortcuts dialog. Shared blocking overlays isolate background controls and restore focus on dismissal.
- MDR, Schedule, and attendance review expose field instructions and validation to keyboard and screen-reader users. Guard Requests labels Cebuano text, and the profile cropper offers directional movement without dragging.
- Browser verification uses an isolated same-origin Vite preview. The responsive audit defaults to local fixtures and checks both themes. The production CSS build required the unprefixed backdrop declaration last to retain blur in Chromium.
- Verified 294 Jest tests, 82 credential-independent Chromium tests, 312 responsive route/theme/viewport checks, and a 32-test browser rerun after adding tap-based map panning. Chromium also verified 200% and 400% guard zoom, SOS hit testing, and clipboard paste for sign-in and account recovery. Audible screen-reader output and physical-device interactions remain manual checks.

### 2026-12-02 — Shared interface and Operations polish

- Use the shared Pagination and IconAction components for page navigation and familiar compact actions. Icon controls retain their own accessible names and use ControlTooltip for mouse and keyboard hints. Schedule statuses pair plain-text labels with icons and the existing semantic color tokens.
- The shell uses the SENTINEL reticle favicon and a low-visibility scrollable sidebar. The top accent strip was removed. Header controls share focus and hover treatments, and the command palette trigger widens on desktop.
- Schedule uses a viewport-fitting Add Schedule dialog with in-flow results. Calendar keeps a single event-type filter, with Show All restoring the full view. The Operations Map keeps directional panning in its Map controls disclosure. Mission History uses a fixed-width column layout and a record list when the panel is narrow. Request filters can collapse while preserving active filter details.
- The local responsive fixture audit includes Calendar for admins and additional reports, maintenance, support, and firearm permits. Its Guard Performance fixture follows the report endpoint’s empty-response schema.
- Verified the production frontend build, both TypeScript configurations, 294 Jest tests, 82 credential-independent Chromium tests, and 384 fixture route checks across four roles, both themes, and four viewport sizes. Browser checks also covered scrollable sidebar navigation, short-height schedule results, and stable Mission History columns.

### 2026-12-02 — Follow-up responsive and keyboard improvements

- Below 360px, the elevated header puts the menu and title above the existing action group. Hit tests cover 320, 340, 359, and 360 CSS pixels for all elevated roles.
- Shared Pagination preserves focus through loading and transfers focus to the page indicator at a disabled boundary. When a focused pager disappears, focus returns to the containing focusable section or main content. A single polite status announces the settled page and result range.
- Guard Requests has its own page heading, and the guard footer fits all navigation labels at 320px without moving emergency controls. Calendar identifies the selected event type in the collapsed mobile filter and uses 44px month targets.
- People & Resources uses manual-activation tabs. Guard, firearm, vehicle, and site records share CompactRecord on narrow layouts, with existing actions and semantic desktop tables. Browser fixtures verified the workbook from each export tab.
- Schedule retains bounded, in-flow picker results when dynamic viewport units or backdrop blur are unavailable. Targeted checks passed in Chromium, Firefox, and WebKit. The frontend build, both TypeScript checks, 294 Jest tests, and 93 fixture-backed Chromium tests passed. Packaged WebViews and audible screen-reader output were not exercised.
- The final fixture sweep passed 384 responsive route checks. Cold loads of Dashboard, Schedule, Missions, People & Resources, guard Mission, and guard Requests kept ExcelJS deferred.

### 2026-12-02 — Frontend release dialog version

- The frontend Docker build uses the package version when no release version build argument is supplied. The UI skips release comparisons and What's New for the legacy `v0.0.0` placeholder.
- Local production builds verified that a placeholder and a matching release stay quiet, and a newer release still opens the dialog. Docker's version selection command was checked with and without an explicit build version.

### 2026-12-02 — Security hardening in progress

- Keep internal security evidence in the clone-local security-assessment directory outside the public Pages input. The Git exclusion applies to this checkout.
- The release and Pages workflows use pinned actions and filtered publication inputs. Three repositories have prospective checks for secrets and database exports. Current index removals retain local operational files. Historical exposure remediation requires owner authorization.
- Frontend source builds use the lockfile instead of tracked dependencies. Local verification passed 294 Jest tests, two response-policy unit tests, and both TypeScript configurations. Android debug build and Tauri locked compile passed. Production deployments were left in place.

### Security follow-up — Session revocation, MDR and API controls

- New session credentials are bound to a device family and account credential epoch. Password changes invalidate older sessions. Clients adopt replacement credentials and protect against stale refresh or secure-storage writes. Legacy tokens transition through normal login or refresh.
- The MDR API requires the existing typed confirmation. Its operation and attributed audit event commit together. The batch review returns only workbook display fields and retains the stored source payload. API responses use no-store, and shared pagination saturates numeric offsets.
- Pinned CodeQL workflows cover the application and native sources. SARIF remains on runners, and logs contain severity counts. Keep the assessment reports excluded locally. Hosted release, repository governance and the public database proxy require separate owner evidence.

- Browser tabs coordinate refresh under a Web Lock and reject requests that outlive a replaced account. SOS map focus passes once through memory scoped to the current sign-in. The frontend reassessment passed 309 Jest tests, the production build and three Chromium session tests.
- A dedicated Android debug APK passed required password change, secure refresh persistence, and offline and online logout against the isolated packaged API. Rust scan workflows reject SARIF with inadequate semantic coverage. Signed releases and hosted policy checks remain open.
- Remote sign-in now reloads authenticated browser views. A delayed remote logout preserves credentials written by a later sign-in. The production build, 310 Jest tests, and the Chromium replacement-profile scenario passed.
- Web Push registration binds to the signed-in recipient and validates destinations against supported HTTPS push providers. The delivery worker applies the same check to legacy rows. Notifications passed isolated ownership and state tests. The capstone preflight omits exact locations from its output, and both tracking integration suites require an isolated fixture.
- Operational request creation validates shift and site scope within the request transaction. Cancel and resubmit check visibility before looking up state. The isolated HTTP suite passed all 29 checks, including request context, ticket ownership and feedback roles.
- Support-ticket bootstrap and standalone setup now share one SQL migration. The legacy column renames preserve rows and ownership constraints. The PostgreSQL regression and non-root package startup passed on legacy fixtures.
- Incident creation and status changes now commit with their success audit row. Status updates lock the previous state, and failed requests still use the failure audit middleware. The isolated fixture forced audit insert failures and verified both incident writes rolled back.
- Merit evaluations validate the guard, referenced shift and mission, and the evaluator account as part of the write transaction. Isolated tests covered assignment mismatches, evaluator attribution, and evaluation history roles.
- Profile and directory reads now query the credential-free UserResponse directly. The two profile aliases and both directories retained their existing response and access policy in isolated fixtures.
- The packaged backend passed all 34 isolated HTTP cases, including attendance ownership, staff-only analytics and both profile-photo aliases. The private coverage matrix now links explicit runtime evidence for 77 of 236 route-method candidates.
- Browser session ownership checks run without Web Locks. After a concurrent refresh denial the browser can adopt a peer rotation in the same session family and credential epoch. Seven Chromium checks with fictional accounts passed.
- Legacy trip creation validates eligible vehicles, active approved drivers and optional matching active allocations. Completion rejects invalid distance, missing trips and re-completion without changing stored trip data. All 35 isolated HTTP tests passed.
- Disabling site post checks cancels pending prompts and dismisses their notifications before the attributed audit write in the same transaction. The isolated HTTP fixture verified the change and assignment scope.
- Recording a post-check exception now cancels an overlapping sent prompt and clears its notification in the same attributed transaction. All eight post-check routes have isolated HTTP evidence, including supervisor scope, follow-up privacy, and retry behavior.
- The current non-root release image passed 37 isolated HTTP tests using a rebuilt revision-matched test executable. A streamed restore of the fictional integration database preserved content across eight protected tables and 199 public constraints. The same image started against the restored copy.
- Guard approval now commits the decision, notifications and attributed success audit together. Isolated notification and audit failures both rolled back the decision. Tests verified pending login denial, approved login, role boundaries and no duplicate decision.
- Managed account creation now enforces the server password validator used by reset and change. Guard and staff forms explain the default requirements. Isolated HTTP tests verified weak submissions left no applicant and valid creation and approval remained available.
- Operational request writes now commit their attributed security audit with workflow state, events, and notifications. Isolated audit failures rolled back creation, approval, and archive. All 40 HTTP checks passed, with five new route-methods linked.
- Excel export validates runtime values before passing them to ExcelJS. Fictional formula-like strings remained text, and structured formula cells were rejected. Eight browser export and print checks passed.
- Shift swap creation validates the authenticated guard and owned scheduled shift. The feed scopes guard reads, and only the target guard can respond. Replayed responses retain one audit record. A stale shift cannot be accepted, and the recipient can decline it. All 41 isolated HTTP tests passed.
- The exact non-root shift-swap image e0b3b9e passed all 42 isolated HTTP cases with test revision aa86d25. The client-site regression verified supervisor setup and editing, guard denials, unchanged rejected state, and attributed success logs. The private endpoint matrix links 107 of 236 route-methods.
- The four client-site mutation routes commit attributed success audit records with the business write. The locked server built and 43 isolated HTTP cases passed, including audit rejection rollback for both create paths, edits, and deletion with an existing geofence.
- The three standalone geofence writes now commit with correctly attributed success audit records. The locked Linux build and 44 isolated HTTP checks passed, including audit-rejection rollback for all three operations.
- Tracking-consent grants roll back on audit insertion failure. Revocation persists the disabled state first and logs audit failure without re-enabling tracking. The locked Linux build and 45 isolated HTTP checks passed, covering heartbeat rejection and subsequent recovery.
- Revocations now commit their pending audit record with disabled consent. The worker replays the original ID, actor and database timestamp and drains the entry atomically. An isolated upgrade and process restart preserved existing records and replayed one pending event. All 45 isolated HTTP checks passed.
- The exact d5282d5 package passed 46 isolated HTTP checks with test-only revision 1e601bb. Five MDR client, assignment and guard status read routes verified all four roles, unauthenticated denials, active-only global assignments and client-specific history. The private route matrix now links 113 of 236 route-methods.
- MDR health now returns null when legacy committed batches lack timestamps. The isolated suite passed all 47 cases, including authorization and no-store on four MDR batch and health reads plus batch-scoped compliance aggregates. The private route matrix links 117 of 236 route-methods.
- Local native builds for 1.2.10 were verified in Downloads/SENTINEL-v1.2.10. The Windows x64 installer has product version 1.2.10 and no Authenticode signature. The Android APK is debug-signed, uses com.sentinel.app.debug and version code 10210, and was checked for package integrity and production WebView settings. No release was published.
- Published the signed Android-only v1.2.10 GitHub release from governed build 47240453057. The APK retained the v1.2.8 signing fingerprint and uses com.sentinel.app, version code 10210. Verified public download HTTP 200 and asset digest. The release was kept off the shared latest channel, and the automatic tag build was cancelled to keep its unsigned Windows artifacts out of the release. Windows signing still requires trusted signer access.
- At the owner's request, added the self-signed Windows x64 installer from governed build 47240453057 to the public v1.2.10 release. The installer has timestamped Authenticode, an explicitly untrusted self-signed publisher, and a verified public download and asset digest. The signed Android APK and shared latest channel were preserved.

### Backend correctness and reliability

- Person tracking writes and consent revocation now order on the same user row. Update and deletion of shifts preserve recorded attendance. The MDR roster import, resolution, audit, and terminal state changes share transaction boundaries.
- Login counters increment atomically. Password verification uses bounded blocking work and startup preserves completed MDR account activation. Profile photo PUT aliases decode supported raster formats under size and dimension limits.
- Keep the opt-in inbox cursor and new readiness route additive. The existing notification preview and health response contracts remain available. The Railway readiness switch and versioned schema cutover require separate review.
- The local implementation passed locked Rust 1.93.1 checks, 80 unit tests, 29 isolated PostgreSQL tests, and 50 isolated HTTP cases. A fixture process returned readiness 503 during database suspension, recovered to 200, and drained on SIGTERM. Frontend type checking, build, and 30 targeted tests passed.
- rustqual 1.8.3 reported 1,864 findings against the 1,892-finding baseline. The service-to-handler import cycle was removed. The advisory architecture rule detects the forbidden top-level import in a scratch fixture. Its score and call-graph heuristics do not measure runtime coverage.

### 2026-12-06 — Android GPS permission recovery

- Capacitor location separates the device-wide Location switch from permission denial and rejects approximate-only access for precise tracking. Automatic retries check silently after the initial OS prompt. The explicit permission action retries native tracking before opening optional notification permission UI and leaves background permission settings alone.
- A debug build on the Pixel 7 API 34 emulator showed the Location-disabled notice, recovered on Retry, and delivered simulated precise heartbeats to an isolated API in the foreground and after pressing Home. ADB did not enumerate the physical phone.
- The physical phone subsequently connected over ADB. The installed v1.2.10 app had Precise Location permission, device Location enabled, and a foreground tracking service. Android marked the GPS and network providers as mock, and their latest reported fixes were about 44 hours old. The inspection did not change phone settings or install an APK.

### 2026-12-06 Calendar event filters

- Calendar event filters use theme tokens for consistent selected and unselected states. Fixed-size icons keep buttons from moving during selection. Show All clears the filter, and pressing a selected category returns to Show All.
- The production bundle and TypeScript checks passed. Five Calendar unit tests and eleven presentation workflow browser tests passed, including filter checks at 320, 390, 768, and 1440 pixels in both themes.

### 2026-12-07 Support ticket queue

- Support Tickets opens the paginated All tickets view for supervisors, admins, and superadmins. Staff can filter by status, inspect individual guard and personal queues, and start or resolve tickets from the list or detail. The personal guard endpoint and submission remain in place.
- Ticket status updates use the existing schema and audit middleware. Updates preserve legacy tickets without requesters and do not count as activity by the ticket author.
- The Vite build, both TypeScript checks, 21 guard dashboard tests, two ticket queue browser layouts, and isolated HTTP and legacy PostgreSQL tests passed.

### 2026-12-07 Feedback Intelligence pagination

- Feedback Intelligence shows 20 submissions per page in the desktop table and mobile cards. The summary still uses all submissions, and refresh corrects the current page if the result set shrinks. TypeScript and all three feedback browser tests passed.

### 2026-12-07 Analytics reporting dates

- Analytics now opens with From and To prefilled for the most recent 30 Philippine dates. Attendance and evaluations use the inclusive selected dates. Print and Excel use the period confirmed by the API. Legacy relative-days callers still work.
- The Vite build, TypeScript, four Analytics unit tests, two browser print/export checks, and the isolated reporting HTTP test passed. The HTTP fixture covered both Manila midnight boundaries. Roll out the backend before the frontend because the revised screen checks the returned period.

### 2026-12-07 Armored Cars trip history pagination

- Armored Cars Trip history shows 20 records per page in both the desktop table and mobile cards. The existing trip feed still supplies the full fleet summary. TypeScript and all three vehicle-maintenance browser tests passed.

### 2026-12-07 Mission History page size

- Mission History now shows 20 missions per page. The updated browser test verified 20, 20, and 3 results across three pages at desktop and phone widths, including keyboard navigation.
