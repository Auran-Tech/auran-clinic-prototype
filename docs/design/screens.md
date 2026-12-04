# V1 Screen Contracts

## Global shell
Authenticated clinic shell: branded sidebar/topbar, current user/roles, clinic name, logout, permission-filtered navigation. Navigation: Dashboard, Patients, Live Queue, Visits, Pending Docs, Follow-ups, Reports, Employees, Roles & Permissions, Configuration, Settings, System Guide as permitted. The clinic audit log has no user-facing page; backend audit recording continues. Every screen defines loading, empty, validation, forbidden and server-error states.

**Startup and connection interruption:** Show the branded Auran loading screen immediately while the frontend bundle and initial `/health/ready` check complete. After readiness succeeds, open the requested screen. Check readiness periodically. On failure, keep the current Clinic or Platform screen in memory and show a compact amber “Retrying Connection (Ns)” banner for three timed retries, then show “Disconnected” with a manual retry button. Continue slower background readiness checks and retry immediately when the browser reports a possible reconnection. Return to the same page only after readiness succeeds; refetch reads. A failed or queued write must never be represented as saved.

## Platform
**Platform Login:** email/password, validation, rate-limit error. **Clinics List:** name/code/status/timezone/admin summary, open/provision. **Provision:** clinic Name, CodePrefix, timezone, patient prefix, phone/email/address/website/locale + initial admin fields. **Clinic Detail/Edit:** immutable code, editable operational metadata. **Suspend/Reactivate:** explicit confirmation and warning that suspension invalidates clinic sessions.

## Clinic auth/welcome
Email/password login. On success show configurable welcome page: logo/clinic mark, WelcomeTitle, WelcomeMessage, WelcomeButtonText, then enter workspace. Production does not use prototype demo-user picker.

## Dashboard
Today's activity/queue/documentation/follow-up/doctor metrics constrained by permissions.

## Patients
Search/filter/list + Register. Table shows patient number, name, phone, gender, age. Patient detail header + sections: Overview, Medical Profile, Measurements, Visits, Prescriptions/Orders, Investigations/Attachments, Follow-ups, Timeline when enabled/permitted.

The implemented patient profile groups currently available features into Overview, Medical profile, Visits, and Files tabs. Visit-specific measurements, orders, and follow-up actions live inside the active visit workspace under Visits. Avoid presenting empty standalone tabs until patient-wide data contracts exist. A failed active-visit lookup must show an error and must not expose check-in as though the patient had no active visit.

## Live Queue
Columns/groups by configured workflow status. Queue card: patient, number, doctor, entry/wait time, next allowed transitions, exit. Check-in flow starts from patient search and doctor selection when required.

## Visits
List filters date/doctor/status/documentation. Visit workspace: patient context, session history/start-end, complaint/examination/diagnosis/notes/treatment plan, measurements, orders, follow-up, Save Draft/Complete Documentation. Pending Docs is a focused list of NotStarted/Draft/Pending visits.

## Follow-ups
Filters + table patient/doctor/recommended date/recommendation/status; edit status/recommendation if Manage.

## Reports
Report list → report-specific Filters dialog → Preview dialog with table and PDF/Excel/CSV actions. Export actions require Reports_Export. The current PDF action uses browser Print / Save as PDF; branded server-generated PDF remains target work.

## Employees
List user, email, phone, roles, Super User, active status. Create/edit; roles multi-select; activate/deactivate; protected Super User messaging.

## Roles & Permissions
Separate Roles & Permissions page with a selectable role list, permission counts, search, group filters and localized permission details. Built-in grants are visibly read-only in V1 unless a later catalog/product decision changes.

## Configuration
Tabs: Workflow; Patient Profile; Clinical Fields; Clinical Order Sections. CRUD/reorder/enable-disable with reference-safe behavior.

## Settings
Clinic identity/contact, branding, locale/timezone/date/time, welcome content, prescription header/footer, documentation reminder.

## Audit
Recent tenant events, capped/query-backed; time/actor/action/entity/safe metadata.

## System Guide
Explains product workflows/roles; no privileged data/actions.
