# Human Resources

## Staff Management Platform

Marka’s internal **Staff Management** application is the system of record for people, roles, capability tracking, project staffing, time tracking, absences, company holidays, and internal technical interviews.

- **Access:** [Staff Management System](https://staff.marka-development.com) (source: `StaffManagement`)
- **Sign-in:** Use **Sign in with Microsoft** with your Marka work account (your Microsoft email must match the email on your staff record). Legacy Staff Management login and password (Firebase) remain supported where configured. Obtain access from Management or the System Administrator.
- **Interface & help:** Supports English and Ukrainian (`English` / `Українська`), dark and light mode, account-synced **Favorites**, built-in **Quick tours**, an in-app **User Manual** (English and Ukrainian), **Changelog**, and **Monitoring** (90-day service uptime and production pipeline status).
- **Teams companion:** Staff can also use the internal **Marka Agent** personal Microsoft Teams bot for single-turn Staff Management lookups, own-time booking, monthly time analytics, and absence reads. See [AI/LLM in Development — Teams Assistant](ai-development.md#teams-assistant-internal).

### Roles and Access Control

`StaffService` enforces permissions server-side based on active group membership, person type, and project assignments:

| Role | Who holds it | Access scope |
| --- | --- | --- |
| **Management (Admin)** | Active members of a Management-type group whose person type is not `Archived` | Full access: staff and catalog maintenance, positions/tracks/requirements, customers and projects, team allocations, all time entries, final absence approvals, explicit leave-to-time-entry sync, dashboard, staffing requests, interview questions, AI prompts, and settings |
| **Team Lead** | The single designated team lead on an active Project | Step 1 review of absence requests on led Projects; view, book, and edit manual time entries for team members on led Projects; export timesheets for led Projects |
| **Chief Accountant** | Active holder of the `Chief Accountant` position | Read-only access to all absence requests; copied on absence approval emails |
| **Regular Staff** | `Staff` users outside Management | Read-only browsing of people, positions, catalogs, customers, projects, and companies; edit own phone, messenger, and avatar; manage own time entries, own absence requests, and own interviews; view Tasks and attach files on assigned projects |
| **Subcontractor** | `Subcontractor` person type | Restricted to the Subcontractor persons list, person details, interviews (`New Interview`, `History`), and the `User Manual` |

---

## Onboarding

### New Employees

When onboarding a new employee, complete the following steps:

1. **Identity and mailbox:** Create a Microsoft Entra ID account and configure the corporate mailbox (`@marka-software.company` and/or `@marka-development.com`).
2. **Staff Management profile:** Create the Person record in [Staff Management](https://staff.marka-development.com) with the matching work email (so Microsoft sign-in links automatically), and set:
   - Person type (`Staff` or `Subcontractor`) and Group memberships
   - Assigned Position(s)
   - Linked Project(s), **Default project**, and monthly **Occupation**
   - Annual vacation allowance (20 working days by default; juniors/trainees may have individual terms)
3. **Time tracking:** Time tracking runs directly in Staff Management (`Time Management > Time entries` and sidebar **Log time**). Do **not** create a Kimai account for new bookings—Kimai is retired for new work and kept only as a historical read-only reference.
4. **Corporate tools and accesses:**
   - **Microsoft Teams** (official company messenger; optional **Marka Agent** app under *Apps > Built for your org*)
   - **Zoom** (calls)
   - **Mattermost** (optional, where used by a project)
   - **OpenVPN** profile from the System Administrator (when access to domain resources is required)
   - **Visual Studio Enterprise (MPN)** subscription access where applicable
5. **Introductory call:** Walk through credentials, project expectations, and the in-app **Quick tours** (profile and projects, vacation and sick leave, time booking, Favorites, and Teams assistant).

Post-onboarding, employees can find essential company information—**Important contacts** (Management, Accounting, System Admin), **Available benefits**, **Links**, and **Tools**—on the **Info** tab of their personal page in Staff Management, alongside the in-app **User Manual**.

### Candidate Onboarding (Outstaffing)

Outstaffing candidates are tracked in Staff Management with person type `Candidate`, linked to target positions and mastered requirements, with both the original CV and the Marka-formatted CV uploaded as person documents. See `StaffManagement` `.agents/skills/staff-candidate-onboarding/` for the standard CV-formatting and registration procedure.

---

## Time Tracking, Project Allocation, and Reporting

### Mandatory Time Tracking

Time tracking in Staff Management is mandatory for all employees. Log work on the correct active Project with a clear work summary, preferably daily (whole-month entries are allowed where agreed). Do not record new work in Kimai.

Employees can book time from:

- **Time Management > Time entries** (full list, filters, monthly/yearly views, exports)
- The sidebar **Log time** quick form (for non-Management staff)
- The **Marka Agent** personal Microsoft Teams bot (own-time booking)

**Manual entry rules:**

- Requires an active linked Project, work date, duration in whole minutes (from 1 minute to 744 hours), and a nonblank work summary (up to 2,000 characters).
- Generated absence entries are protected and read-only for everyone, including Management.

### Project Allocation and Planned Hours

Management assigns employees to Projects (on the person’s **Projects** tab or the project’s **Team** section), designates one **Default project** per person and one **Team lead** per active Project, and sets an **Occupation** on each person–project link:

- **Hours per month (Fixed hours):** A flat monthly hour target (1–744 h). Approved absences do not reduce a fixed target; part-month periods prorate by working days.
- **Rest:** Whatever remains of the person’s monthly planned hours after fixed targets (at most one Rest link per person; approved absences reduce Rest only).
- **None:** Bookable with no monthly target expected (does not trigger overtime or missing-hours reminders).

An employee’s base monthly **Planned hours** equal `(Mon–Fri working days − company holidays) × 8 h − approved absent hours` (4 h for half-day sickness, 8 h for full working dates). A part-time employee (Fixed hours links with no Rest link) has a monthly plan equal to the sum of their fixed targets.

### Reporting Cycles, Reminders, and Exports

Each Project has a **Reporting cycle** (`Monthly`, `Weekly`, or `None`; new projects default to `Monthly`) and a **Customer pays for leave** flag (defaults to off):

- **Missing-hours reminders:** Sent automatically at **17:00–17:25 Kyiv time** on the last working day of the week (`Weekly` projects) and month (`Monthly` and `Weekly` projects) when actual-work bookings fall behind allocated `Hours per month` or `Rest` targets. Paid leave does not fill an actual-work gap.
- **Management time summaries:** Sent automatically at **09:30–09:55 Kyiv time** on the first working day of the week (`Weekly` projects, month-to-date through yesterday) and month (`Monthly` and `Weekly` projects, full previous month). Monthly summaries include project/employee totals, allocation deviations, overtime, missing hours, customer-paid leave breakdowns, and an experimental AI **Red flags** review of work comments. Management can also trigger **Send summary** on demand.
- **Timesheets and exports:** Management and Team Leads export customer-facing Excel timesheets (`Export > Timesheets for <month>`, single workbook or zip) and CSV reports. Excel timesheet exports run a pre-export shortfall check (full month for finished months; through the last Friday for the current month) and warn if allocated hours are missing.
- **Project Tasks (`Time Management > Tasks`):** Monthly list of project deliverables (created manually by Management or generated by AI from work comments for `Monthly`/`Weekly` projects), with optional external task numbers and up to 20 file attachments (≤ 5 MB each) editable by anyone with read access to the task.

---

## Absences, Leave Policies, and Holidays

Submit and track all leave in **Time Management > Absence Requests**.

### Leave Types and Allowances

| Leave type | Allowance and rules |
| --- | --- |
| **Vacation** | Default **20 working days/year** per employee (configurable in profile; newcomers/trainees may have individual terms), plus optional Management-entered **Carried-over days** from the previous year (valid for that year, secured from 1 January, do not auto-roll over again). Typical usage is two two-week periods coordinated with the team lead or customer. Average salary is retained; unused days may be compensated by agreement with Management. |
| **Sick leave** | Average salary is retained. Supports **Full day** or **Half day (4 hours)** on a single company working date (leaving 4 h for work). Inform your team lead and Management as soon as possible, and notify the Chief Accountant. |
| **Family leave** | Separate paid allowance of **3 working days per calendar year** per employee. Does not consume vacation allowance; no prorating or carryover; requests beyond 3 days are blocked. |
| **Unpaid leave** | Does not consume vacation or family leave allowances and generates no time entries. |

Weekends and configured company holidays do not consume leave days.

### Secured Vacation Days

Staff Management calculates **Secured vacation days** as the earned share of the yearly vacation allowance based on actual client-project hours worked plus approved paid leave hours (4 h per half sick day, 8 h per full vacation/sick/family working day), excluding internal Marka projects, with no daily cap, rounded down to one decimal and capped at the yearly allowance. Carried-over days are added on top and count as secured from 1 January. Members of Management and Administrators groups have their full allowance secured.

- All approved and pending vacation (Marka-paid and customer-paid) counts against the annual allowance (`Vacation days per year + Carried-over days`); exceeding that limit is blocked.
- Only **Marka-paid** vacation deducts from secured days left. Requests exceeding secured days show a goodwill warning and may still be submitted for Management approval.

### Two-Step Approval Workflow

1. **Step 1 — Team Lead review:** The project’s Team Lead receives an email and confirms that the dates are aligned with the customer. (Auto-approved when the requester is the Team Lead; skipped if the Project has no Team Lead.)
2. **Step 2 — Management decision:** Any current Management member makes the final Approve or Reject decision. A Team Lead rejection still forwards to Management for the final decision.

- **Pending-approval reminders:** Sent daily at **14:00 Kyiv time** on working days to approvers with requests waiting since an earlier day.
- **Notifications:** Approvals email Management, the requester, and the **Chief Accountant**; rejections email the requester.
- **Generated time entries and corrections:** Final approval of paid leave (vacation, sick leave, family leave) automatically creates protected **8-hour** (or **4-hour** half-sick) time entries per working date. These entries cannot be edited or deleted directly. To change approved dates or leave type, Management deletes the request (which soft-deletes its linked generated entries) and a new request is submitted and approved. Management can also use **Sync to time entries** on an approved paid request to reconcile its working-date bookings without altering the request.

### Company Holidays

Management maintains company holidays per year under **Time Management > Holidays**. Holidays are excluded from absence working days and monthly planned hours, and shift automated reminder and summary schedules to adjacent working days. Configure holidays before approving leave for a new year.

---

## Benefits

Current employee benefits are published on the **Info** tab of every profile in Staff Management:

| Benefit | Policy |
| --- | --- |
| **Vacation** | 20 working days/year by default (average salary retained); see [Absences, Leave Policies, and Holidays](#absences-leave-policies-and-holidays) |
| **Sick leave** | Average salary retained; full-day or 4-hour half-day requests |
| **Family leave** | 3 paid working days per calendar year |
| **Professional literature** | 100% reimbursement |
| **English courses** | 50% reimbursement |
| **Sport and hobby** | 50% reimbursement (requires agreement with Management) |
| **Cloud learning access** | Free access to Azure, AWS, and GCP resources for learning and experiments (by agreement with the CTO) |

---

## Qualifications, Position Tracks, and Skillmatching

Staff Management models role expectations as a connected capability graph rather than flat lists:

- **Position Tracks and inheritance:** Related positions are grouped into **Position Tracks** (e.g., React, Python, QA) with levels **Base (0)**, **Junior (1)**, **Middle (2)**, **Senior (3)**, and **Lead (4)**. Higher-level positions automatically inherit requirements from lower levels in the same track; when the same requirement appears at multiple levels, the highest level’s mandatory/optional setting wins (with mandatory winning ties at the same level). Standalone positions (no track) remain supported.
- **Requirements catalog:** Individual skills live in a shared catalog organized by **Requirement Groups** and **Requirement Categories**. Whether a skill is mandatory or optional is defined on its link to a Position.
- **Position Market Summaries:** Positions include an AI-generated **Market Summary** tab synthesized from linked staffing Requests (reconciled weekly and refreshable on demand by Management). Summaries are informational aids and never modify curated or inherited requirements.
- **Mastered skills and Skillmatching:** A person’s mastered skills (**Skills** tab) are compared against the effective (direct + inherited) requirements of their assigned positions. Two percentage rings—**Mandatory** and **Optional**—appear in the profile header (Management can click a ring to recalculate; UI ring colors show green ≥ 70%, yellow 40–69%, red < 40%).

### Qualification Thresholds and Assessment Cadence

- **Mandatory qualifications:** Minimum **70%** match required for qualification.
- **Optional qualifications:** Minimum **50%** match required for qualification.
- **Interns and Juniors:** Conduct skill checks in Staff Management every **two weeks**.
- **Other roles:** Assessment schedules follow individual Personal Development Plans (PDPs) and feedback sessions.

### Viewing Matched and Missing Skills

1. Open the employee’s profile in Staff Management and select the **Skillmatching** tab.
2. Switch the filter between **Matched requirements** (mastered skills) and **Missing requirements** (gaps to close). Inherited requirements display their source position with an inheritance indicator.
3. Select **View** on any row to read the requirement description, or open the **Skills** tab to browse all mastered skills linked to the person.

---

## Conducting Skill Checks and Interviews

Timed technical skill checks run inside Staff Management with AI-assisted question generation and evaluation:

1. Navigate to **Interview > New Interview** and select **Check my skills** (requires at least one assigned position on the profile).
2. Choose an assigned position and, optionally, specify target skills or topics to focus the session.
3. Select **Submit** to generate questions.
4. Answer the questions one at a time (use **Previous** / **Next** or the question list to navigate) and select **Submit my answers**.

### Session Rules

- **Questions and timer:** Each session contains **5 questions** (deduplicated against stored question history) with a **60-minute timer** (turns red in the last 5 minutes; auto-submits when time expires).
- **Hints:** Up to **2 hints** per session via **Show hint**. Hint usage is recorded in the transcript for reviewer context and does not penalize the score.
- **Tab-switch guard:** Leaving the browser tab is counted—the first two switches show a warning, and the third automatically submits the interview.

### Evaluation and Results

After submission, answers are evaluated asynchronously in the background and appear under **Interview > History** (regular users see only their own interviews; Management sees all interviews, can review the AI evaluation comment and improvement points, set or adjust scores, and manage stored questions under **Interview > Questions**). Treat AI evaluation as supporting input; human reviewers retain final assessment judgment.

---

## Reference Documentation

Detailed screen-by-screen procedures, calculation rules, and domain definitions live in the `StaffManagement` repository and inside the application:

- In-app **User Manual** (English and Ukrainian) — `StaffManagement` `docs/USER_MANUAL.md`
- Domain glossary — `StaffManagement` `docs/GLOSSARY.md`
- Product specifications — `StaffManagement` `docs/product-specs/` (capability mapping, hierarchical positions, time entries, work tasks, operations and availability, interview evaluation, position market summaries)

---
