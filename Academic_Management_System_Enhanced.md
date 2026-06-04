# Academic Management System — Enhanced Feature Specification

> **Document scope:** Standalone desktop application for schools and training facilities.
> **Base stack assumed:** Python/SQLite backend, PyQt or Tkinter GUI, local file system for attachments, PDF/Excel export.
> **Original document:** 15 feature areas. This revision retains all original ideas, deepens each one, corrects gaps, and adds 7 new sections with an implementation roadmap at the end.

---

## Analysis of the Original Document

### Strengths
- Covers the full lifecycle of a student record (enrolment → graduation).
- Correctly identifies offline-first, standalone operation as a core requirement.
- Grade weighting engine and pass/fail rules are well-conceived.
- Role-based access and audit trail awareness shows security maturity.

### Identified Gaps
| Gap | Where it Appears |
|---|---|
| No inter-module data flow defined | Attendance should feed into grade eligibility; fee status should gate report card printing |
| Missing data validation & deduplication on import | §8 mentions import but not what happens on errors |
| No mention of RTL / right-to-left layout support | Critical if Arabic UI is planned (§12) |
| Promotion logic is not linked to grade calculation engine | §15 and §2 are disconnected |
| Backup section lacks encryption | Sensitive student data must be protected at rest |
| No scalability guidance | What happens at 5,000+ students? |
| "Optional" fee module has no integration point | Should lock report printing if fees are unpaid |

---

## Enhanced Feature Specifications

---

### 1. Student & Staff Profiles *(Enhanced)*

#### Student Card
- **Core fields:** Full legal name, date of birth, national ID/passport number, gender, nationality, religion (optional, configurable), blood type, enrollment date, unique system-generated student ID (e.g., `SCH-2024-00347`).
- **Contact hierarchy:** Primary guardian → Secondary guardian → Emergency contact, each with relationship label, phone (primary + secondary), email, and preferred contact time.
- **Medical & accessibility notes:** Chronic conditions, allergies with severity rating (mild / moderate / severe / life-threatening), required accommodations (e.g., extra time in exams), current medications. This field is restricted to Nurse and Administrator roles only.
- **Photo capture:** Webcam capture button inside the profile form, or file upload with auto-resize to passport dimensions (35×45 mm at 300 dpi). Stored as a compressed JPEG blob in the database.
- **Enrollment history:** Track transfers between classes or departments; each transfer is timestamped and tagged with a reason.
- **Status flag:** Active / Transferred-out / Withdrawn / Graduated / Deceased — each triggers different archiving behaviour.

#### Staff & Teacher Directory
- **Core fields:** Staff ID, full name, date of joining, role(s) — a teacher can hold multiple roles (e.g., Teacher + Department Head).
- **Qualifications:** Degree, institution, year — stored as a repeating sub-table, not a single text field.
- **Subject–class assignment matrix:** A visual grid showing which subjects a teacher is assigned to across which grades/classes — editable from the timetable module.
- **Leave balance tracker:** Annual leave days, sick leave used, remaining balance. Integrates with attendance substitute-teacher assignment.
- **Contract type:** Permanent / Part-time / Contractor, with contract start and end dates; system alerts administrator 30 days before a contract expiry.

#### Document Attachment Subsystem
- All uploads compressed and stored in a dedicated `/attachments/` subfolder alongside the database, organized as `attachments/students/{student_id}/` and `attachments/staff/{staff_id}/`.
- Supported types: PDF, JPEG, PNG, DOCX, XLSX. Max size per file: configurable (default 10 MB).
- Each attachment record stores: file name, upload date, uploaded by (user ID), document type label (Birth Certificate / ID / Medical Report / Other), and a SHA-256 checksum for integrity verification.
- **Drag-and-drop upload** support in the profile window.
- **Preview pane** for images and PDFs inline without opening an external application.

---

### 2. Automatic Grade Calculation & Weighting Engine *(Enhanced)*

#### Assessment Structure
- Per-subject, per-semester assessment plan: define N assessment components, each with a name, type (Quiz / Assignment / Midterm / Practical / Project / Final), maximum score, and percentage weight.
- **Validation rule:** weights must sum to exactly 100% before the plan can be saved. Partial plans can be saved as drafts.
- **Template plans:** save a weighting scheme as a reusable template (e.g., "Sciences Practical Template") and apply it across multiple subjects in one action.

#### Score Entry
- Grid-style entry form: rows = students, columns = assessment components. Tab key navigates cells. Color-code cells: green if above pass mark, red if below, grey if not yet entered.
- **Bulk entry shortcuts:** fill a column with a constant value, paste from clipboard (Excel-copied range).
- **Score locking:** once a semester is closed by the administrator, scores become read-only; an unlock request with a reason is required to re-open.

#### Grade Computation
- **Weighted semester score** = Σ(component_score / component_max × component_weight).
- **Practical–theoretical split enforcement:** if a subject has both types, each must independently pass its minimum threshold before the combined score is used. Failing either results in a special status code (e.g., `F-P` = failed practical, `F-T` = failed theoretical) rather than just a numeric fail, so the reason is visible on the transcript.
- **Compensation between subjects (optional, configurable):** some school systems allow a small deficit in one subject to be offset by excess in another within the same semester. Configurable on/off with a maximum compensation cap (e.g., ±5 points).
- **GPA scales:** support multiple parallel scales simultaneously — raw percentage (%), letter grade (A–F), and a 4.0-point GPA — all auto-derived from one configurable conversion table per school.
- **Honor roll / distinction thresholds:** define school-level thresholds (e.g., Distinction ≥ 90%, Merit ≥ 80%) that appear as badges on the report card.
- **Yearly cumulative calculation:** each year's final grade is stored and retrievable; cumulative average is calculated as a weighted mean, with option to weight later years more heavily.

#### Grade Curve (Optional)
- Administrator can apply a curve to an entire assessment component: add N points flat, or multiply by a factor, or replace with `max(original, curved)`. All adjustments are logged with justification text.

---

### 3. Attendance & Behaviour Tracking *(Enhanced)*

#### Attendance Entry
- **Modes:** (a) Class-period attendance — track presence per lesson period, per teacher; (b) Daily attendance — a single entry per student per day, managed by a form teacher.
- **Statuses:** Present (P), Absent (A), Late with Excuse (LE), Late without Excuse (LU), Absent with Excuse (AE), Absent without Excuse (AU), Suspended (S), Medical Leave (ML).
- **Bulk mark:** "Mark all present" button, then individually change exceptions — much faster than marking each student.
- **Substitute teacher support:** if a teacher is absent, the system allows a substitute to be assigned for that period; attendance that period is still logged normally.

#### Absence Pattern Detection
- Auto-flag students who are always absent on the same weekday — possible truancy signal.
- Auto-flag students whose absence rate in any rolling 30-day window exceeds the configured threshold.
- Weekly summary email/report for the administrator listing all threshold-breach cases.

#### Behavior / Conduct Log
- **Entry fields:** Date, student, reporter (staff member), incident type (Positive / Negative / Neutral), category (Academic Integrity / Conduct / Bullying / Achievement / Leadership / Other), description (free text), action taken (Verbal Warning / Written Warning / Parent Notified / Detention / Suspension / Commendation), follow-up date.
- **Linked to report card:** a behavior summary (number of positive and negative incidents, final conduct grade) can be included in the report card.
- **Escalation chain:** repeated incidents of the same category within a configurable window automatically suggest escalation to a higher action level.
- **Confidentiality flag:** certain entries (e.g., sensitive family situations) can be marked visible to Administrator only.

---

### 4. Timetable & Class Scheduling *(Enhanced)*

#### Builder
- **Slot grid:** rows = time periods (configurable: 6–10 periods per day), columns = weekdays. Each cell holds Subject + Teacher + Room.
- **Drag-and-drop rescheduling** within the grid.
- **Period templates:** define standard period lengths (e.g., 45 min), break slots, and assembly slots — the system auto-labels them.
- **Multi-week rotation support:** some schools run A-week / B-week timetables; the builder supports toggling between rotation variants.

#### Conflict Detection
- Real-time conflict warnings on every change: teacher double-booked, room over-capacity, student group in two places simultaneously.
- Color-coded severity: yellow = soft conflict (advisory), red = hard conflict (must resolve before saving).

#### Room Management
- Room registry: name, capacity, type (Classroom / Lab / Gym / Library / Hall), equipment flags (Projector / Smartboard / Computers).
- The timetable builder filters available rooms by type when assigning.
- **Room utilization report:** show what percentage of each room's available hours is scheduled — helps identify underused or overloaded spaces.

#### Export & Print
- Printable views: per-class timetable, per-teacher timetable, per-room utilization grid.
- Export as PDF with school letterhead; also export as iCalendar (`.ics`) file so teachers can import into their personal calendar apps.

---

### 5. Report Cards & Transcripts Generator *(Enhanced)*

#### Report Card Template Designer
- WYSIWYG template editor: drag and drop layout blocks — Logo, School Name, Student Photo, Grade Table, Attendance Summary, Conduct Summary, Teacher Remarks, Principal Signature Line, School Stamp placeholder.
- **Per-school branding:** primary/secondary color, font choice (serif / sans-serif / Arabic-compatible), logo upload.
- Multiple templates saveable (e.g., "Semester Report", "Quarterly Progress", "Graduation Transcript") with a default per context.

#### Content Population
- Grade table auto-populated from the grade engine: subject, component breakdown (optional detailed view or summary view), semester total, pass/fail status.
- Attendance block: total days present / absent / late per semester.
- Teacher remarks: free text field per subject; a global remarks field for the form teacher.
- **QR verification code:** each printed report card includes a QR code encoding a cryptographic hash of the student's data at the time of printing. Scanning it in the app's verification screen confirms authenticity and shows if data has changed since printing.

#### Transcript (Full Academic Record)
- Compiled view of all years the student has been enrolled: Year → Grade → Semester → Subject → Score.
- **Graduation transcript** marks the final year with a graduation date, final overall GPA, and honours classification.
- Locked from editing once the graduation flag is set; unlock requires Administrator password + reason log.

#### Batch Operations
- **Class-wide report card generation:** select a class and semester → system generates individual PDF for every student → saves to a single output folder (named by class and semester), and optionally bundles them into one merged PDF.
- Progress indicator with estimated time and a cancel option.
- Failure log: if any student's record is incomplete (missing scores), the system skips them and lists them in a post-generation report rather than crashing.

---

### 6. Dashboard & Analytics *(Enhanced)*

#### Home Dashboard (Role-Adaptive)
- Administrator sees: total students by status, staff headcount, school-wide average grade, attendance rate today, pending score entries, expiring staff contracts, overdue fees summary.
- Teacher sees: their class list, today's attendance status, pending score entry tasks, upcoming exam dates.
- Registrar sees: enrollment stats, pending document collection, fee balances.

#### Charts & Visualizations
- Grade distribution histogram per subject (bell curve overlay optional).
- Class vs. class performance comparison bar chart (anonymized by default at student level).
- Attendance trend line chart per month.
- Subject pass-rate heatmap across all grades.
- At-risk student tracker: list of students who are failing ≥2 subjects, attendance below threshold, or have unresolved negative conduct entries — all three signals combined into a risk score.

#### Predictive Indicators
- **Grade trajectory:** for each student, plot their average score per exam — a declining slope triggers an at-risk flag.
- **Cohort comparison:** compare how the current Grade 3 class performs vs. last year's Grade 3 class at the same point in the year.

#### Filtering & Drill-Down
- All charts are filterable by Academic Year, Semester, Department, Grade, Subject, and Teacher.
- Clicking any chart element drills down to the underlying student list.
- Export any chart or table to PDF or Excel with one button.

---

### 7. User Accounts & Role-Based Access *(Enhanced)*

#### Role Definitions (Refined)
| Role | Create/Edit | View | Delete | Admin Settings |
|---|---|---|---|---|
| Super Administrator | ✅ All | ✅ All | ✅ All | ✅ |
| Administrator | ✅ All | ✅ All | ✅ (soft) | ❌ |
| Department Head | ✅ Own dept | ✅ Own dept | ❌ | ❌ |
| Teacher | ✅ Assigned classes only | ✅ Own + summary | ❌ | ❌ |
| Registrar | ✅ Enrollments, fees | ✅ Non-medical | ❌ | ❌ |
| Nurse | ✅ Medical notes only | ✅ Medical + name | ❌ | ❌ |
| Viewer / Parent | ❌ | ✅ Own child only | ❌ | ❌ |

#### Authentication
- **Password policy:** configurable minimum length, complexity, and expiry period.
- **Failed-login lockout:** lock account after N consecutive failures (configurable); unlock by Administrator.
- **Session timeout:** auto-lock screen after configurable idle minutes; password required to resume.
- **Two-factor authentication (2FA):** TOTP-based (compatible with Google Authenticator / Authy), optional per role, mandatory for Administrator.

#### Audit Trail
- Every create, update, delete, and export action logged: timestamp, user ID, module, record ID, old value → new value (for updates).
- Audit log is append-only (no delete permission exists for it, even for Super Administrator).
- Exportable as a tamper-evident CSV with SHA-256 hash of the log file appended at export time.

---

### 8. Data Import / Export Expansion *(Enhanced)*

#### Import Engine
- **Supported input formats:** XLSX, XLS, CSV, TSV, JSON, XML, DOCX (grade tables), PDF (scanned tables via OCR — with disclaimer on accuracy).
- **Column auto-mapping:** on first import from a new file, the system proposes column mappings based on header names (fuzzy matching). User confirms or corrects; confirmed mappings are saved as a named template for future imports from the same source.
- **Validation pipeline before commit:**
  1. Schema check (required columns present, data types valid).
  2. Duplicate detection (student ID or full name + DOB already exists → merge or skip options).
  3. Referential integrity (subject name must match existing subject; grade/class must exist).
  4. Range check (scores must be within 0–maximum defined for that component).
  5. Preview of all records with pass/fail colour coding before committing.
- **Atomic import:** the entire import succeeds or fails as one transaction. No partial writes that corrupt the database.
- **Rollback:** a named restore point is created automatically before every import so the user can revert with one click.

#### Export Engine
- **Formats:** PDF (formatted), XLSX (structured), CSV (raw), JSON (full relational export).
- **Scopes:** Single student record, entire class, entire grade, entire school, filtered subset.
- **Scheduled exports:** define an export task (e.g., full backup every Friday at 18:00) that runs automatically when the app is running. Saves to a configured path.
- **Full database export:** a single `.zip` file containing the SQLite database + all attachments folder — the complete portable backup.

---

### 9. Fee Management *(Enhanced & Promoted from Optional)*

> *Recommended to make this a standard module, not optional, as it unlocks important integration points.*

#### Fee Structure Definition
- Define fee categories per academic year: Tuition, Registration, Books, Transport, Lab, Activities.
- Per-student overrides: scholarship percentage, sibling discount (configurable % per additional sibling enrolled), fee waiver with justification log.

#### Payment Recording
- Record payments: date, amount, payment method (Cash / Bank Transfer / Cheque / Card), reference number, received by (staff ID).
- **Installment plans:** split a total fee into N installments with due dates; each installment tracked independently.
- **Receipt generation:** auto-generate a numbered, dated payment receipt as a printable PDF, with school logo and treasurer signature line.

#### Alerts & Integration
- **Overdue alert:** flag any installment past due date; Dashboard badge shows count.
- **Report card gating (optional, configurable):** prevent report card PDF from being printed/exported until all fees for the corresponding semester are marked paid. Shows a clear reason to the user with a link to the fee record.
- **Fee report:** summary of total expected vs. collected vs. outstanding per class, per grade, per school year.

---

### 10. Communications Center *(Enhanced)*

#### Internal Notice Board
- **Post types:** Announcement / Reminder / Urgent Alert.
- **Audience targeting:** All Staff, Specific Department, Specific Class Teacher(s).
- **Read receipts:** track which users have opened the notice within the app.
- Posts archived and searchable by date, author, and keyword.

#### External Communication Templates
- Template library: define reusable message templates with placeholder tokens (`{student_name}`, `{absence_count}`, `{fee_due}`, `{exam_date}`).
- **Output modes:**
  - **Print list:** generate formatted letters (PDF) to be handed out physically.
  - **Email draft batch:** generate `.eml` files or open the system's default email client pre-filled.
  - **SMS text file:** export a phone-number + message CSV compatible with common bulk SMS gateways.
- **Delivery log:** record when a communication was generated and by whom; manually mark as "delivered" after physical or external send.

---

### 11. Academic Calendar & Event Planner *(Enhanced)*

#### School Year Configuration
- Define multiple academic years simultaneously (useful for transition period); each year has a start date, end date, number of semesters/terms, and semester boundary dates.
- **Holiday registry:** add national holidays, school-specific closures, exam periods. These automatically block timetable slots and attendance entry on those dates.
- **Working-day calculator:** automatically computes the number of instructional days in a semester, used by the attendance module to calculate absence percentages accurately.

#### Exam Schedule Manager
- Assign each subject's exam to a date, time slot, room, and invigilator(s).
- **Conflict detection:** same student group scheduled for two exams at the same time.
- **Invigilation load balancing:** flag if one teacher is assigned to invigilate more sessions than a defined maximum per week.
- **Exam timetable export:** printable student version (shows only their exams) and staff version (shows all rooms and assignments).

#### Deadlines & Reminders
- Grade entry deadline per semester: after the deadline, an alert is sent to teachers with missing entries; escalates to Department Head after a secondary deadline.
- In-app reminder pop-ups: configurable N days before exam dates, grade entry deadlines, contract expiry dates, fee due dates.

---

### 12. Localization & Multi-Language *(Enhanced)*

#### Interface Translation
- Language files stored as external `.json` or `.po` files so new languages can be added without modifying the application code.
- **RTL (Right-to-Left) layout support:** when Arabic is selected, all UI elements mirror correctly — text fields, table columns, icon positions, scroll bars. This is a structural layout change, not just text substitution.
- Built-in languages: English (default), Arabic, French. Framework ready for any additional `.po` file.

#### Locale-Aware Formatting
- Date formats: `DD/MM/YYYY` (UK/Arab), `MM/DD/YYYY` (US), `YYYY-MM-DD` (ISO) — configurable.
- Number formats: decimal separator (`.` vs `,`), thousands separator.
- Currency symbol and position.
- **Hijri calendar support (optional):** display dates in both Gregorian and Hijri for Arabic-locale users; all internal storage remains Gregorian.

#### Multi-Language Reports
- Report cards can be generated in a different language than the UI. A student's "preferred report language" can be set per-profile so batch generation automatically uses the right language per student.

---

### 13. Dark Mode, Theming & Accessibility *(Enhanced)*

#### Theme Engine
- **Three built-in themes:** Dark (base `#15202B`), Light (off-white base), High Contrast (pure black/white with WCAG AA-compliant accent colors).
- All theme variables defined in a single config file; the community can contribute additional themes.
- Theme applies consistently to all windows, dialogs, table views, charts, and print preview windows.

#### Accessibility Features
- **Font size:** three presets (Normal / Large / Extra Large) + free slider. All layout elements scale proportionally.
- **Screen reader compatibility:** all interactive elements have accessible labels (for NVDA, JAWS on Windows; Orca on Linux).
- **Colour-blind mode:** an alternate palette that replaces red/green pass-fail indicators with shapes (✓/✗) and blue/orange — distinguishable by all common types of colour vision deficiency.
- **Dyslexia-friendly font option:** include OpenDyslexic as an optional font choice.
- **Keyboard navigation:** full Tab-order across all forms; no action requires a mouse exclusively.

#### Keyboard Shortcuts
| Action | Shortcut |
|---|---|
| New record | `Ctrl+N` |
| Save | `Ctrl+S` |
| Search / Filter | `Ctrl+F` |
| Print / Export | `Ctrl+P` |
| Open selected record | `Enter` / `Ctrl+O` |
| Delete selected | `Delete` (with confirm) |
| Switch module | `Ctrl+1` … `Ctrl+9` |
| Toggle dark/light mode | `Ctrl+Shift+T` |
| Lock screen | `Ctrl+L` |

---

### 14. Offline Backup & Restore *(Enhanced)*

#### Automated Backup
- **Scheduled backup:** configurable frequency (daily / weekly / on-app-close), time, and target folder (local path or mapped network drive).
- **Incremental option:** for performance, only changed records since the last backup are written into a delta file; a full reconstruction script merges deltas.
- **Retention policy:** keep the last N backup copies; auto-delete older ones.
- **Encryption:** all backup archives encrypted with AES-256 using a user-set passphrase. The passphrase is never stored in the application; it must be entered to restore. Store the passphrase in a safe place — the app cannot recover it.

#### Restore
- Browse a backup archive, preview its metadata (created date, record counts, app version), then restore.
- **Selective restore:** restore only the Attendance table, or only one student's record, without overwriting the rest. Requires advanced mode confirmation.
- **Pre-restore snapshot:** before applying any restore, the current live database is automatically snapshotted. Allows rolling back the restore itself if something goes wrong.

#### Startup Integrity Check
- On launch, verify the database file's checksum. If mismatch detected (file corruption or tampering), prompt user with options: repair with last good backup, continue read-only, or exit.
- Log all integrity check results to a local `system_log.txt` for diagnostics.

---

### 15. Student Promotion & Graduation Module *(Enhanced & Linked to Grade Engine)*

#### Promotion Rules Engine
- Administrator defines promotion criteria per grade level:
  - Minimum overall average to pass (e.g., 50%).
  - Maximum number of subjects a student may fail and still be promoted (e.g., 2 out of 8 with remedial).
  - Mandatory-pass subjects (e.g., Mathematics and National Language cannot be failed regardless of overall average).
  - Practical component enforcement (from §2 — directly linked, not duplicated).

#### Promotion Outcomes
| Status | Meaning |
|---|---|
| Promoted | All criteria met; moves to next grade |
| Conditionally Promoted | Failed ≤ N non-mandatory subjects; must pass remedial exams |
| Remedial Period | Enrolled in summer/make-up session; result pending |
| Held Back | Failed mandatory subjects or exceeded failure limit; repeats grade |
| Graduated | Completed final grade; record archived |

#### Remedial Session Tracking
- Students in remedial status are assigned to a remedial group, with new score entry slots created for make-up assessments.
- Remedial results feed directly back into the promotion engine, which recalculates their outcome automatically.

#### Graduation & Alumni
- On graduation, the student status is set to `Graduated` with a graduation date and graduation cohort label.
- All records move to an **Alumni Archive** — searchable and reportable but not editable without unlock.
- **Graduation list report:** filterable by year, honours classification, department.
- **Alumni transcript request workflow:** a graduated student (or administrator on their behalf) can request a re-print of their full transcript; the system generates it from the archived data, stamped with the current date and a note that it is a re-issue.

---

## New Sections (Not in Original Document)

---

### 16. Health & Wellness Records

- **Nurse visit log:** date, student, complaint, action taken, medication administered (with dosage), parent notified (Y/N).
- **Vaccination tracker:** record immunisation history per student; flag students missing required vaccinations per school health policy.
- **Allergy emergency card:** one-click printable card with student photo, known allergies, and emergency contacts — designed to be laminated and kept by the form teacher.
- Access restricted to Nurse and Administrator roles (from §7 permission matrix).

---

### 17. Library Module (Optional Expansion)

- **Book catalogue:** ISBN, title, author(s), publisher, year, genre, total copies, available copies.
- **Borrowing log:** student → book → borrow date → due date → return date. Overdue items flagged in the student profile and on the librarian dashboard.
- **Fine calculation:** configurable per-day fine for overdue returns. Integrates with Fee Management (§9) as a "Library Fine" fee category.
- **Search:** find books by title, author, ISBN, or subject keyword.

---

### 18. Data Security & Compliance Considerations

- **Data at rest:** SQLite database file and all attachments should be stored in an OS-level encrypted folder, or the application provides its own AES-256 encryption layer on the database file (using SQLCipher or equivalent).
- **Data in transit:** if any feature sends data externally (email, SMS gateway, cloud backup), use TLS 1.2+ exclusively.
- **Personally Identifiable Information (PII) handling:** all exports that are not internally routed should offer a redaction option (replace names with IDs) for use in analytics shared with third parties.
- **Right to erasure:** when a student record is deleted, all linked tables (attendance, grades, fees, behavior logs, attachments) cascade-delete. A hard-delete option with confirmation and audit log entry distinguishes it from the soft-delete (archive) default.
- **FERPA / local data-protection compliance note:** for international schools or schools in regulated jurisdictions, add a legal notice template in Settings that can be tailored to local law.

---

### 19. Performance & Scalability Guide

| School Size | Expected Records | Recommended Practice |
|---|---|---|
| < 500 students | < 100,000 rows total | Default SQLite, no special tuning needed |
| 500–2,000 students | 100K–500K rows | Enable WAL mode in SQLite; index key columns; schedule backups during off-hours |
| 2,000–5,000 students | 500K–2M rows | Consider PostgreSQL migration path; archive graduated cohorts annually |
| > 5,000 students | > 2M rows | Client-server architecture; evaluate PostgreSQL + networked clients |

- **Archival strategy:** at the end of each academic year, move graduated and withdrawn student records to an archive partition. Keeps the active database lean and fast.
- **Index recommendations:** index `student_id`, `class_id`, `academic_year`, and `subject_id` columns across all major tables.
- **Lazy loading in UI:** grade tables with hundreds of students should load paginated (50 per page) rather than all at once.

---

### 20. Notification Centre (Unified In-App)

- **Central inbox:** all system-generated alerts (absence threshold breached, score entry deadline, overdue fee, contract expiry, integrity check failure) arrive in a single notification panel — accessible from any screen via a bell icon with badge count.
- **Priority levels:** Critical (red) / Warning (amber) / Info (blue) / Success (green).
- **Dismiss and snooze:** dismiss clears; snooze resurfaces after configurable hours.
- **Notification log:** a complete scrollable history of all past notifications, even dismissed ones, with timestamps.
- **Email digest (optional):** send a daily or weekly digest of pending notifications to the Administrator's configured email address.

---

### 21. Implementation Roadmap (Suggested Phases)

#### Phase 1 — Core Foundation *(Months 1–3)*
Student & Staff Profiles (§1), Grade Calculation Engine (§2), Basic Attendance (§3), User Accounts & Roles (§7), Offline Backup (§14).

*Goal: A working, secure system that can handle the daily academic record cycle.*

#### Phase 2 — Reporting & Scheduling *(Months 4–5)*
Report Cards & Transcripts (§5), Timetable Builder (§4), Dashboard basics (§6), Notification Centre (§20).

*Goal: Administration can generate official documents and plan the school week.*

#### Phase 3 — Extended Operations *(Months 6–8)*
Fee Management (§9), Communications Centre (§10), Academic Calendar (§11), Behaviour Tracking (full, §3), Promotion Module (§15).

*Goal: End-to-end year lifecycle from enrolment to promotion/graduation.*

#### Phase 4 — Intelligence & Accessibility *(Months 9–11)*
Advanced Analytics & Predictive Indicators (§6), Localization & RTL (§12), Full Accessibility Suite (§13), Health Records (§16), Data Security hardening (§18).

*Goal: System is inclusive, analytically powerful, and compliant.*

#### Phase 5 — Scale & Optional Extensions *(Month 12+)*
Import/Export expansion (§8), Library Module (§17), Performance tuning (§19), PostgreSQL migration path, API layer for future integrations.

*Goal: Ready for large institutions and integration with external platforms.*

---

*Document version: 2.0 — Enhanced Edition*
*Prepared as a comprehensive specification for development and planning review.*
