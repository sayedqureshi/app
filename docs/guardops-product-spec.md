# GuardOps SaaS Product Specification

## 1) Product overview
GuardOps is a multi-tenant security operations platform for small security companies. It combines mobile-first workflows for field guards and desktop operations tooling for staff.

### Product goals
- Reduce incident response time with live duty status, site-scoped operations, and structured incident reporting.
- Improve compliance and accountability through DAR/IR workflows, approval states, and immutable audit logs.
- Centralize staffing and oversight with geofenced clock-in/out, tasks, post orders, and exportable reports.

### Primary capabilities
- Role-specific interfaces: Owner/Admin, Manager, Site Supervisor, Guard.
- Shift operations: clock-in/out, live location (on-duty only), task assignment/completion.
- Documentation: Daily Activity Reports (DAR), Incident Reports (IR), and approval/closure workflow.
- Reporting & downloads: record-level PDF/CSV/Print and bulk report generation with filters.
- Guard Activity timeline: aggregated events across DAR/IR/tasks/location/attendance.
- Site operations: geofences, post orders, supervisor reviews.

---

## 2) User roles & permissions

### Owner/Admin (Company-level)
- Scope: all companies (owned), all sites, all records.
- Permissions:
  - Full CRUD on users, sites, post orders, tasks, DAR, IR.
  - Configure billing/subscription, company settings, branding/logo.
  - Access and export all reports and raw data.
  - Assign/revoke roles and site memberships.
  - View complete audit logs.

### Manager (Company Operations Manager)
- Scope: all sites in assigned company.
- Permissions:
  - View all sites, guards, DAR, IR, tasks, shifts, live map.
  - Create/edit sites, post orders, and task templates.
  - Assign/reassign guards/tasks across sites.
  - Approve/close DAR and IR across all sites.
  - Access **Reports & Downloads** with company-wide exports.

### Site Supervisor (Site-level)
- Scope: assigned site(s) only.
- Permissions:
  - View only guards, DAR, IR, tasks, locations for assigned site(s).
  - Assign tasks only within assigned site(s).
  - Approve DAR/IR for assigned site(s).
  - Close DAR/IR only if `can_supervisor_close=true` permission flag enabled.
  - Access **Downloads (My Site)** for site-scoped exports only.

### Guard
- Scope: own records and assigned shifts/tasks.
- Permissions:
  - Clock in/out at assigned site shifts.
  - Submit DAR entries and IR.
  - Start/complete assigned tasks.
  - View own history, own activity timeline, own post orders.
  - No access to other guards’ data or company-wide reports.

### RBAC enforcement rules
- Every API route enforces company + role + site scope server-side.
- Site Supervisor access requires matching `site_id` in membership map.
- Manager/Owner bypass site check but remain tenant-scoped by `company_id`.
- Guard data reads constrained to `created_by_user_id = auth.user.id` except assigned tasks and own shifts.

---

## 3) Database schema (tables/fields/relationships + indexes)

### Multi-tenant core

#### `companies`
- `id (uuid, pk)`
- `name (text, not null)`
- `logo_url (text, nullable)`
- `timezone (text, not null, default 'UTC')`
- `billing_plan (text)`
- `created_at (timestamptz)`
- `updated_at (timestamptz)`
- Indexes: `idx_companies_name`

#### `users`
- `id (uuid, pk)`
- `company_id (uuid, fk companies.id, not null)`
- `email (citext, unique per company)`
- `full_name (text, not null)`
- `phone (text)`
- `role (enum: owner_admin, manager, site_supervisor, guard)`
- `is_active (boolean default true)`
- `created_at`, `updated_at`
- Unique index: `(company_id, email)`
- Indexes: `idx_users_company_role`, `idx_users_active`

#### `user_site_memberships`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `user_id (uuid, fk users.id)`
- `site_id (uuid, fk sites.id)`
- `can_supervisor_close (boolean default false)`
- `created_at`
- Unique: `(user_id, site_id)`
- Indexes: `idx_memberships_site`, `idx_memberships_company_user`

### Site operations

#### `sites`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `name (text, not null)`
- `code (text, not null)`
- `address_line1 (text)`
- `city (text)`
- `state (text)`
- `postal_code (text)`
- `country (text)`
- `lat (numeric)`, `lng (numeric)`
- `is_active (boolean default true)`
- `created_by_user_id (uuid)`
- `created_at`, `updated_at`
- Unique: `(company_id, code)`
- Indexes: `idx_sites_company_active`, `idx_sites_name`

#### `site_geofences`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `site_id (uuid, fk sites.id)`
- `name (text)`
- `shape_type (enum: circle, polygon)`
- `center_lat (numeric)`, `center_lng (numeric)`, `radius_meters (int)`
- `polygon_geojson (jsonb)`
- `is_active (boolean default true)`
- `created_at`, `updated_at`
- Indexes: `idx_geofences_site_active`, `idx_geofences_shape`

#### `post_orders`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `site_id (uuid, fk)`
- `title (text, not null)`
- `content_markdown (text, not null)`
- `version (int, default 1)`
- `is_active (boolean default true)`
- `published_at (timestamptz)`
- `created_by_user_id (uuid)`
- `created_at`, `updated_at`
- Indexes: `idx_post_orders_site_active`, `idx_post_orders_site_version`

### Shift, attendance, and location

#### `shifts`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `site_id (uuid, fk)`
- `guard_user_id (uuid, fk users.id)`
- `scheduled_start (timestamptz)`
- `scheduled_end (timestamptz)`
- `actual_clock_in (timestamptz)`
- `actual_clock_out (timestamptz)`
- `clock_in_method (enum: mobile, supervisor_override)`
- `clock_out_method (enum: mobile, supervisor_override)`
- `clock_in_lat (numeric)`, `clock_in_lng (numeric)`
- `clock_out_lat (numeric)`, `clock_out_lng (numeric)`
- `clock_in_geofence_status (enum: inside, outside, unknown)`
- `clock_out_geofence_status (enum: inside, outside, unknown)`
- `status (enum: scheduled, on_duty, completed, missed)`
- `exception_flags (jsonb)`
- `created_at`, `updated_at`
- Indexes: `idx_shifts_site_start`, `idx_shifts_guard_start`, `idx_shifts_status`

#### `location_events`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `site_id (uuid, fk)`
- `guard_user_id (uuid, fk users.id)`
- `shift_id (uuid, fk shifts.id)`
- `event_type (enum: periodic_ping, check_in, geofence_enter, geofence_exit, gps_off)`
- `lat (numeric)`, `lng (numeric)`
- `accuracy_meters (int)`
- `battery_percent (int)`
- `captured_at (timestamptz, not null)`
- Indexes: `idx_location_guard_time`, `idx_location_site_time`, `idx_location_shift`

### Tasks

#### `tasks`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `site_id (uuid, fk)`
- `title (text, not null)`
- `description (text)`
- `priority (enum: low, medium, high, critical)`
- `status (enum: assigned, in_progress, completed, overdue, canceled)`
- `assigned_to_user_id (uuid, fk users.id)`
- `assigned_by_user_id (uuid, fk users.id)`
- `due_at (timestamptz)`
- `started_at (timestamptz)`
- `completed_at (timestamptz)`
- `completion_notes (text)`
- `created_at`, `updated_at`
- Indexes: `idx_tasks_site_status`, `idx_tasks_assignee_status`, `idx_tasks_due`

### DAR & IR

#### `dar_reports`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `site_id (uuid, fk)`
- `guard_user_id (uuid, fk users.id)`
- `shift_id (uuid, fk shifts.id)`
- `title (text, not null)`
- `body_markdown (text, not null)`
- `status (enum: draft, submitted, needs_info, approved, closed)`
- `submitted_at (timestamptz)`
- `approved_at (timestamptz)`
- `closed_at (timestamptz)`
- `reviewed_by_user_id (uuid, fk users.id)`
- `internal_note (text)`
- `internal_note_visible_to_guard (boolean default false)`
- `created_at`, `updated_at`
- Indexes: `idx_dar_site_status`, `idx_dar_guard_date`, `idx_dar_submitted_at`

#### `incident_reports`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `site_id (uuid, fk)`
- `guard_user_id (uuid, fk users.id)`
- `shift_id (uuid, fk shifts.id)`
- `incident_type (text, not null)`
- `severity (enum: low, medium, high, critical)`
- `occurred_at (timestamptz, not null)`
- `location_description (text)`
- `summary (text, not null)`
- `detailed_report (text, not null)`
- `status (enum: draft, submitted, needs_info, approved, closed)`
- `submitted_at`, `approved_at`, `closed_at`
- `reviewed_by_user_id (uuid, fk users.id)`
- `internal_note (text)`
- `internal_note_visible_to_guard (boolean default false)`
- `created_at`, `updated_at`
- Indexes: `idx_ir_site_status`, `idx_ir_severity_date`, `idx_ir_guard_date`

#### `report_attachments`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `entity_type (enum: dar, incident)`
- `entity_id (uuid, not null)`
- `file_name (text)`
- `mime_type (text)`
- `file_size_bytes (bigint)`
- `storage_key (text)`
- `uploaded_by_user_id (uuid)`
- `created_at`
- Indexes: `idx_attachments_entity`, `idx_attachments_company`

### Guard activity aggregation and reporting

#### `guard_activity_events`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `site_id (uuid, fk)`
- `guard_user_id (uuid, fk users.id)`
- `shift_id (uuid, fk shifts.id)`
- `source_type (enum: shift, dar, incident, task, location, supervisor_action)`
- `source_id (uuid, not null)`
- `event_type (text, not null)`
- `event_payload (jsonb, not null)`
- `occurred_at (timestamptz, not null)`
- `actor_user_id (uuid, fk users.id)`
- Indexes: `idx_guard_activity_guard_time`, `idx_guard_activity_site_time`, `idx_guard_activity_type_time`

#### `generated_reports`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `requested_by_user_id (uuid, fk users.id)`
- `report_type (enum: dar, incident_summary, task_completion, shifts_attendance, guard_activity, exception)`
- `filter_json (jsonb)`
- `status (enum: queued, processing, completed, failed)`
- `output_pdf_key (text)`
- `output_csv_key (text)`
- `row_count (int)`
- `requested_at (timestamptz)`
- `completed_at (timestamptz)`
- Indexes: `idx_generated_reports_company_time`, `idx_generated_reports_user_time`, `idx_generated_reports_type_status`

#### `audit_logs`
- `id (uuid, pk)`
- `company_id (uuid, fk)`
- `actor_user_id (uuid, fk users.id)`
- `action (text, not null)`
- `resource_type (text, not null)`
- `resource_id (uuid)`
- `site_id (uuid)`
- `metadata (jsonb)`
- `ip_address (inet)`
- `user_agent (text)`
- `created_at (timestamptz, default now())`
- Indexes: `idx_audit_company_time`, `idx_audit_actor_time`, `idx_audit_action_time`, `idx_audit_site_time`

### Relationships summary
- `companies 1..* users, sites, shifts, tasks, dar_reports, incident_reports, generated_reports, audit_logs`
- `sites 1..* geofences, post_orders, shifts, tasks, dar_reports, incident_reports`
- `users *..* sites` via `user_site_memberships`
- `shifts 1..* location_events`
- `dar_reports/incident_reports 1..* report_attachments`
- `guard_activity_events` references normalized source rows for timeline queries and export performance

---

## 4) API design (routes + payloads)

Base path: `/api/v1` (JSON API, JWT auth, tenant aware).

### Auth & session
- `POST /auth/login`
- `POST /auth/logout`
- `GET /auth/me`

`GET /auth/me` response:
```json
{
  "user": {
    "id": "uuid",
    "companyId": "uuid",
    "role": "manager",
    "fullName": "Alex Rivera",
    "siteIds": ["site-1", "site-2"]
  }
}
```

### Sites
- `GET /sites?status=active`
- `POST /sites`
- `PATCH /sites/:siteId`
- `GET /sites/:siteId/post-orders`
- `POST /sites/:siteId/post-orders`
- `GET /sites/:siteId/geofence`
- `PUT /sites/:siteId/geofence`

`POST /sites` request:
```json
{
  "name": "Harbor Mall",
  "code": "HBR-01",
  "address": {
    "line1": "123 Main St",
    "city": "Miami",
    "state": "FL",
    "postalCode": "33101",
    "country": "US"
  },
  "lat": 25.7617,
  "lng": -80.1918
}
```

### Guards and staffing
- `GET /guards?siteId=&status=on_duty`
- `GET /guards/:guardId`
- `GET /guards/:guardId/activity?from=&to=&eventType=`
- `GET /shifts?siteId=&guardId=&from=&to=`
- `POST /shifts`

### Clock in/out and location
- `POST /clock-in`
- `POST /clock-out`
- `POST /location-events`
- `GET /live-map?siteId=`

`POST /clock-in` request:
```json
{
  "shiftId": "uuid",
  "lat": 25.7612,
  "lng": -80.1901,
  "capturedAt": "2026-03-05T09:00:00Z",
  "device": {
    "platform": "ios",
    "appVersion": "1.0.0"
  }
}
```

`POST /clock-in` response:
```json
{
  "status": "on_duty",
  "geofenceStatus": "inside",
  "warnings": []
}
```

### Tasks
- `GET /tasks?siteId=&status=&assignedTo=`
- `POST /tasks`
- `PATCH /tasks/:taskId`
- `POST /tasks/:taskId/start`
- `POST /tasks/:taskId/complete`

### DAR
- `GET /dar?siteId=&guardId=&status=&from=&to=`
- `POST /dar`
- `GET /dar/:darId`
- `PATCH /dar/:darId`
- `POST /dar/:darId/submit`
- `POST /dar/:darId/approve`
- `POST /dar/:darId/request-info`
- `POST /dar/:darId/close`
- `POST /dar/:darId/internal-note`
- `GET /dar/:darId/download.pdf`
- `GET /dar/:darId/download.csv`

DAR approval request:
```json
{
  "decisionNote": "Reviewed and approved.",
  "internalNote": "Cross-check with camera logs.",
  "internalNoteVisibleToGuard": false
}
```

### IR (Incident Reports)
- `GET /incidents?siteId=&guardId=&status=&severity=&from=&to=`
- `POST /incidents`
- `GET /incidents/:incidentId`
- `PATCH /incidents/:incidentId`
- `POST /incidents/:incidentId/submit`
- `POST /incidents/:incidentId/approve`
- `POST /incidents/:incidentId/request-info`
- `POST /incidents/:incidentId/close`
- `POST /incidents/:incidentId/internal-note`
- `GET /incidents/:incidentId/download.pdf`
- `GET /incidents/:incidentId/download.csv`

### Reports & Downloads
- `POST /reports/generate`
- `GET /reports?from=&to=&type=&status=`
- `GET /reports/:reportId/download.pdf`
- `GET /reports/:reportId/download.csv`
- `POST /reports/:reportId/email` (v1.1)

`POST /reports/generate` request:
```json
{
  "reportType": "guard_activity",
  "dateFrom": "2026-03-01",
  "dateTo": "2026-03-05",
  "siteId": "uuid-or-null",
  "guardUserId": "uuid-or-null",
  "status": ["submitted", "approved"],
  "format": ["pdf", "csv"]
}
```

### Audit logs
- `GET /audit-logs?actorUserId=&action=&from=&to=&siteId=` (Owner/Admin + Manager scoped)

### API security patterns
- Middleware:
  - Verify JWT and company membership.
  - Enforce role and site scope with reusable policy checks.
  - Record audit entries for sensitive actions (download, approval, close, location view).
- Idempotency key required for create/submit routes from mobile clients.

---

## 5) App screens (every screen with layout + components)

### A. Manager UI (desktop-first, responsive)

#### Global shell layout
- **Left Sidebar (fixed, 280px desktop):**
  1. Dashboard
  2. Sites
  3. Guards
  4. Tasks
  5. DAR
  6. Incidents (IR)
  7. Live Map
  8. Reports & Downloads ✅
  9. Settings (if allowed)
- **Top Bar (sticky):**
  - Left: Company selector / Site filter dropdown
  - Center: Global search input (placeholder: “Search guards, incidents, tasks”)
  - Right: Notifications bell, Profile menu avatar
- **Main Content:** page header + filter row + data panel.

#### Dashboard
- Header left: “Operations Dashboard”
- Header right buttons: `Create Task`, `New Incident`, `Export Snapshot`
- Components:
  - KPI cards row (On Duty, Open Incidents, DAR Pending, Tasks Overdue)
  - Live incidents list (left column)
  - Shift coverage chart (right column)
  - Guard activity feed (bottom full width)

#### Sites
- Header right: `Add Site`
- Table columns: Site, Address, On-duty Guards, Open Incidents, Supervisor, Actions
- Row action buttons: `View`, `Edit`, `Geofence`, `Post Orders`

#### Guards
- Header right: `Invite Guard`
- Filters: Site, Status, Shift, Search
- Table columns: Guard, Site, Shift, Duty Status, Last GPS Ping, Actions
- Detail drawer tabs: Profile | Shifts | Activity | Documents
- Guard profile action buttons (top right):
  - `Download Guard Activity PDF`
  - `Export Activity CSV`

#### Tasks
- Header right: `Create Task`
- Kanban + table toggle (`Board View`, `Table View`)
- Task detail right panel buttons: `Assign`, `Start`, `Mark Complete`, `Reassign`

#### DAR list and detail
- List filters: Date range, Site, Guard, Status
- Detail page top-right buttons:
  - `Download PDF`
  - `Download CSV`
  - `Print`
- Review action row (below content):
  - `Approve`
  - `Request More Info`
  - `Close`
  - `Add Internal Note`

#### Incidents (IR) list and detail
- List filters: Date range, Site, Severity, Status, Guard
- Detail page top-right buttons:
  - `Download PDF`
  - `Download CSV`
  - `Print`
- Review action row:
  - `Approve`
  - `Request More Info`
  - `Close`
  - `Add Internal Note`

#### Live Map
- Split layout:
  - Left pane: Site filter + on-duty guard list
  - Right pane: Map with guard markers and geofence overlays
- Row action in left list: `Center on Guard`
- Header buttons: `Playback (v1.1)`, `Export Location Snapshot`

#### Reports & Downloads
- Header: **Reports & Downloads**
- Filters bar (top):
  - Date range picker (required)
  - Site dropdown (all sites)
  - Guard dropdown (optional)
  - Report type dropdown
  - Status filter
- Right side buttons:
  - `Generate Report`
  - `Download PDF`
  - `Download CSV`
  - `Email Report` (optional v1.1)
- Below: report preview table + pagination.

### B. Site Supervisor UI (site-scoped)

#### Left sidebar
1. Dashboard
2. My Site
3. Guards On Duty
4. Tasks
5. DAR
6. Incidents (IR)
7. Live Map (My Site)
8. Downloads (My Site) ✅
9. Profile menu

#### Differences from Manager
- All pages auto-filtered to assigned site(s), no cross-site visibility.
- Downloads page same layout as Reports & Downloads but site dropdown limited to assigned site(s).
- Close button on DAR/IR visible only if `can_supervisor_close=true`.

### C. Guard UI (mobile-first tabs)

#### Bottom tabs
- `Home` | `Clock` | `DAR` | `Tasks` | `More`

#### Home
- Top card: current shift status + site name
- Quick action buttons:
  - `Clock In` / `Clock Out`
  - `New DAR Entry`
  - `Report Incident`
- Feed: today’s assigned tasks + latest supervisor notes.

#### Clock
- Primary centered button:
  - `Clock In` (before shift / off-duty)
  - `Clock Out` (on-duty)
- Secondary button: `View Shift History`
- Geofence status badge under primary button.

#### DAR
- List of own DAR entries with status chips.
- FAB bottom-right: `+ New DAR`
- Detail actions: `Edit Draft`, `Submit`, `View Feedback`

#### Tasks
- Toggle: `Assigned` / `Completed`
- Task card buttons: `Start Task`, `Complete Task`

#### More
- Menu items:
  - `Incidents`
  - `Post Orders`
  - `Activity History`
  - `Settings`

---

## 6) Form fields (required/optional + validation)

### Clock In form
- Required:
  - `shiftId` (UUID)
  - `lat`, `lng` (numeric)
  - `capturedAt` (ISO datetime)
- Validation:
  - Reject if no active scheduled shift window unless supervisor override.
  - Validate geofence status and mark exception if outside.

### DAR form
- Required:
  - `title` (3–120 chars)
  - `body` (min 20 chars)
  - `siteId`, `shiftId`
- Optional:
  - attachments (max 10 files, each <= 15MB)
- Validation:
  - Draft can save partial.
  - Submit requires required fields + at least one entry body section.

### Incident Report form
- Required:
  - `incidentType`
  - `severity`
  - `occurredAt`
  - `summary` (10–240 chars)
  - `detailedReport` (min 40 chars)
  - `siteId`, `shiftId`
- Optional:
  - `locationDescription`
  - attachments (photos/video/docs, max 10, <= 25MB each)
- Validation:
  - `occurredAt` cannot be >15 min in future.
  - If severity is critical, prompt immediate escalation modal.

### Task form
- Required:
  - `title` (3–120 chars)
  - `siteId`
  - `assignedToUserId`
  - `dueAt`
- Optional:
  - `description`
  - `priority` (default medium)
- Validation:
  - `dueAt` must be after current time.

### Report generation form (Reports & Downloads)
- Required:
  - `dateRange`
  - `reportType`
- Optional:
  - `siteId`
  - `guardUserId`
  - `status[]`
- Validation:
  - Max date span for synchronous preview: 31 days (else async generation).

### Site/geofence form
- Required:
  - `name`, `code`, address fields
  - geofence shape and coordinates
- Validation:
  - circle radius 30m–5000m
  - polygon min 3 points, max 100 points

---

## 7) Core workflows (step-by-step + edge cases)

### Workflow A: Guard clock-in/out with geofence and live tracking
1. Guard opens `Clock` tab.
2. App requests location permission and retrieves GPS.
3. Guard taps `Clock In`.
4. API validates shift, site assignment, and geofence.
5. Shift status set to `on_duty`; live location ping job starts (e.g., every 60s).
6. Guard performs duties; periodic pings saved to `location_events`.
7. Guard taps `Clock Out`; API stores clock-out and stops tracking.

Edge cases:
- GPS off: allow clock with exception flag + supervisor alert.
- Outside geofence: allow with warning + exception log, based on policy toggle.
- Offline mode: queue clock event locally with signed payload and retry.

### Workflow B: DAR submission and approval
1. Guard creates DAR draft during/after shift.
2. Guard taps `Submit`; status becomes `submitted`.
3. Supervisor/Manager reviews and chooses:
   - `Approve` -> status `approved`
   - `Request More Info` -> status `needs_info`, comment required
   - `Close` -> status `closed` (manager default)
4. Guard receives notification for needs-info decisions.

Edge cases:
- Guard edits after submit: create revision entry, keep audit trail.
- Supervisor tries to approve non-site DAR: reject with 403 and audit.

### Workflow C: Incident report lifecycle
1. Guard opens `More > Incidents > New Incident`.
2. Guard fills severity, summary, detailed narrative, attachments.
3. Submit triggers alert to supervisor and manager.
4. Supervisor/manager reviews evidence and applies workflow state actions.
5. Manager closes case after final resolution.

Edge cases:
- Critical incident: immediate push/SMS escalation to manager.
- Duplicate report detection based on time+site+type heuristics.

### Workflow D: Reports & Downloads (bulk)
1. Manager/Supervisor opens Reports screen.
2. Selects date range (required), report type, filters.
3. Clicks `Generate Report`.
4. Backend generates preview + async files.
5. User clicks `Download PDF` or `Download CSV`.
6. Audit log captures generate/download actions.

Edge cases:
- Very large export: async only + email link (v1.1).
- Supervisor attempts unassigned site filter: reject and log.

### Workflow E: Guard Activity timeline
1. User opens guard profile/activity.
2. API fetches `guard_activity_events` by guard + date + type filters.
3. Timeline renders icon-based chronological stream.
4. User exports via `Download Activity PDF` or `Export CSV`.

Edge cases:
- Missing source record: show fallback payload from `event_payload`.
- High volume: use cursor pagination + date partitioning.

---

## 8) Security & compliance (auth/RBAC/audit logs/privacy/location rules)

### Authentication
- Supabase Auth (email/password + magic link optional).
- Short-lived JWT + refresh token rotation.
- Optional MFA for Owner/Admin and Manager.

### Authorization / RBAC
- Policy engine checks:
  - tenant (`company_id`)
  - role
  - site membership
  - resource ownership
- Row-level security at DB layer (Supabase RLS) mirrors API checks.

### Audit logging (mandatory)
Log these actions at minimum:
- report generated/downloaded
- guard location viewed
- DAR/IR approved/requested-info/closed
- role changes and site membership changes

### Privacy & location rules
- Track live location only while shift status is `on_duty`.
- Explicit consent screen for location and policy explanation.
- Data minimization: no background location off-duty.
- Retention policy configurable (e.g., 90/180/365 days by plan).
- Encrypt data in transit (TLS 1.2+) and at rest.

### Compliance controls
- PII access logging.
- Signed URL for private attachments (short expiry).
- Optional regional data residency by project region.
- DSR-ready endpoints for export/delete user data (admin only).

---

## 9) Tech stack + deployment steps

### Stack
- Frontend: Next.js (App Router) + TypeScript + Tailwind + shadcn/ui.
- Backend: Next.js Route Handlers + service layer.
- Database: PostgreSQL (Supabase or Neon).
- Auth: Supabase Auth (or NextAuth + Postgres adapter).
- Storage: S3-compatible bucket (Supabase Storage / Cloudflare R2 / AWS S3).
- Realtime: Supabase Realtime / WebSocket channel for map and notifications.
- Maps: Mapbox GL JS.
- PDF generation: server-side React-PDF or Playwright HTML-to-PDF worker.
- Queues/background jobs: Upstash Redis + QStash (or Supabase cron + edge function).

### Deployment steps (Vercel + managed DB)
1. Create Supabase/Neon project and run migrations.
2. Configure storage bucket and CORS rules.
3. Set environment variables in Vercel:
   - `NEXT_PUBLIC_SUPABASE_URL`
   - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
   - `SUPABASE_SERVICE_ROLE_KEY`
   - `DATABASE_URL`
   - `MAPBOX_ACCESS_TOKEN`
   - `S3_*` keys
4. Deploy Next.js app to Vercel.
5. Configure custom domain and HTTPS.
6. Set cron for exception scans/report generation cleanup.
7. Seed default roles, demo company, and permission templates.
8. Run smoke tests and RBAC integration tests before go-live.

### Test plan (including role-based access tests)
- Unit tests:
  - RBAC policy evaluator
  - state transition guards (DAR/IR)
  - geofence calculation utility
- Integration/API tests:
  - Supervisor cannot access other site DAR/IR/tasks (expect 403)
  - Guard cannot fetch another guard activity (expect 403)
  - Manager can export company-wide reports (expect 200)
  - Audit log created after every download and approval action
- E2E tests (Playwright):
  - Guard mobile flow: clock in -> task complete -> DAR submit
  - Supervisor review flow: request info -> approve
  - Manager reports flow: generate -> download PDF/CSV
- Non-functional:
  - Load test live map for 500 concurrent on-duty guards
  - PDF generation under 5s for <= 2k rows
  - Security tests for IDOR and broken access control

---

## 10) MVP vs v1.1 roadmap

### MVP (launchable)
- Auth + RBAC for all four roles.
- Site, guard, shift, clock-in/out with geofence checks.
- DAR + IR creation/submission/review states.
- Tasks assignment and completion.
- Live map with on-duty location only.
- Guard Activity timeline (basic filters + exports).
- Reports & Downloads with required report types and PDF/CSV export.
- Audit logs for sensitive actions.
- Mobile-first guard UI and desktop manager/supervisor UIs.

### v1.1
- Email Report button and scheduled recurring reports.
- Playback trail on map.
- Advanced analytics dashboards and SLA metrics.
- OCR ingestion from attachments.
- Multi-company selector expansion and SSO (SAML/OIDC).
- Supervisor signature and digital sign-off workflows.

---

## 11) PDF templates structure

### Shared PDF layout
1. Header:
   - Company logo (left)
   - Company name + report title (center-left)
   - Generated timestamp + timezone (right)
2. Metadata row:
   - Date range
   - Site filter
   - Guard filter
   - Status filter
3. Body:
   - Report-specific table or narrative sections
4. Attachments block (DAR/IR):
   - attachment filename
   - MIME type
   - link or thumbnail
5. Footer:
   - page number (`Page X of Y`)
   - generated by user name
   - optional signature lines:
     - `Supervisor Signature`
     - `Manager Signature`

### DAR detail PDF
- Sections:
  - DAR summary (title, site, guard, shift)
  - narrative body
  - status timeline (draft/submitted/approved/closed)
  - reviewer notes/internal notes visibility marker
  - attachments list

### IR detail PDF
- Sections:
  - incident metadata (type, severity, occurred_at)
  - summary + detailed narrative
  - action timeline (submit/review/close)
  - attachments list with links/thumbnails

### Guard Activity PDF
- Sections:
  - guard profile and date range
  - chronological timeline table:
    - timestamp
    - event type icon label
    - site
    - detail payload snippet
  - exception summary totals

### Bulk report PDF variants
- DAR Report
- Incident Summary
- Task Completion
- Shifts / Time & Attendance
- Guard Activity Timeline
- Exception Report

Each variant uses shared header/footer and a report-specific data table with consistent column keys for easy CSV parity.
