# Painting Contractor Capacity Planning Template: 12-Month Crew Scheduling & Staffing Decision System

<img width="1920" height="790" alt="Painting Contractor Capacity Planning Dashboard Overview" src="https://github.com/user-attachments/assets/b504a48e-c91c-415a-ad08-fa799e4eb19e" />

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![Format](https://img.shields.io/badge/Format-Excel%20Workbook%20%2B%20Browser%20Trial-green.svg)](#)
[![Tool Type](https://img.shields.io/badge/Tool-Crew%20Capacity%20Planner-orange.svg)](#)

This **painting contractor capacity planning template** is a structured **Excel crew scheduling workbook** that turns moving project dates into a 12-month weekly view of crew demand, spare capacity, and staffing gaps. Built for painting contractors and field-service teams managing a fixed core crew across overlapping jobs, this **resource management spreadsheet** helps you catch overloaded weeks early, quantify exact painter shortages, and evaluate schedule shifts or subcontracting—without adopting enterprise ERP software.

> **Try the workflow:** [Open the interactive browser trial](https://hyvoid.github.io/crew-scheduling-excel-template/). Explore a representative crew-capacity and overlap workflow in your browser with no signup or installation. This trial demonstrates the problem-solving process; it does not include the full offline workbook structure, persistent records, or complete Excel analysis environment.
>
> **Use the Excel workbench:** [Get the Excel Crew Scheduling Workbook](https://theseusworkshop.com/l/kdeki?utm_source=github&utm_medium=GitHub%20README). Use the complete 5-sheet `.xlsx` workbook for offline operation, permanent project records, audit trails, customizable setup parameters, and recurring 12-month workforce planning.

---

## Browser Trial Experience vs. Excel Workbook at a Glance

The browser trial and the Excel workbook follow the same underlying capacity-planning logic, but they serve different purposes. The GitHub Pages trial is a guided experience layer for testing how overlapping job dates translate into weekly crew pressure. The Excel workbook is the complete operational planning tool designed for recurring weekly use on real schedules.

| Capability / Component | Browser Trial Experience (GitHub Pages) | Excel Workbook (`.xlsx`) |
| :--- | :---: | :---: |
| **Best For** | Exploring a representative capacity-planning flow before committing to a workbook | Running recurring 12-month crew scheduling and staffing decisions on live projects |
| **Privacy & Offline Use** | Runs in the browser for online walkthroughs; not intended for storing sensitive live schedules | Runs locally offline in Excel; all job records and crew data stay in your own files |
| **Save, Reuse & Audit Trails** | Session-oriented trial experience; not built for permanent operational archives | Full local file saving, reusable master templates, versioned snapshots, and audit trails |
| **Global Control Layer (`00_SETUP`)** | Representative parameter walkthrough | Complete named-parameter setup (crew size, working days, horizon, warning threshold, lead time, fill slots) |
| **Structured Job Register (`01_JOBS`)** | Sample and interactive trial inputs | Structured Excel Table (`tbl_Jobs`) with data validation, automatic duration/man-day calculations, and plan-inclusion controls |
| **Weekly Capacity Engine (`02_RESOURCE_PLAN`)** | Representative weekly calculation preview | Full 52–53 week dynamic calculation engine tracking active jobs, allocated crew, net capacity gap, utilization, status, and exact painter shortage |
| **Visual Timeline & Dashboard (`03_12M_TIMELINE`, `04_DASHBOARD`)** | Illustrative browser preview | Complete 52-week visual conflict timeline and management decision dashboard linked directly to live job data |
| **Access Route** | [Open Browser Trial](https://hyvoid.github.io/crew-scheduling-excel-template/) | [Get the Excel Workbook](https://theseusworkshop.com/l/kdeki?utm_source=github&utm_medium=GitHub%20README) |

---

## What It Helps You Track

This workbook connects day-to-day job dates and crew assignments to forward-looking staffing and dispatching decisions across a rolling 12-month window.

| User Question / Operational Problem | What the Tool Handles | Decision or Output Supported |
| :--- | :--- | :--- |
| **Are we blindly accepting jobs into an already tight period?** | Compares aggregated weekly painter demand against your configured core crew size across 52–53 rolling weeks. | Shows week-by-week utilization so you can validate capacity *before* committing to new start dates. |
| **Where are we losing billable hours to idle crew time?** | Computes positive **Net Capacity Gap** and filters usable open windows against your minimum fill-slot rule. | Highlights **OPEN** weeks so sales and dispatching teams can target suitable fill-in projects. |
| **When will an unexpected labor shortage actually hit?** | Flags any week where scheduled crew demand exceeds available headcount as **OVERLOAD** and checks timing against your staffing lead time. | Surfaces upcoming bottlenecks early enough to reschedule, hire subcontractors, or expand capacity. |
| **How many painters are we actually short?** | Calculates `Staffing Shortage = MAX(0, Allocated Crew - Available Capacity)` for every week in the horizon. | Replaces vague "we feel stretched" instincts with an exact headcount gap for each affected week. |
| **Which specific overlapping jobs are causing a conflict?** | Links active job intervals (`Start Date` to `End Date`), painter counts, and `High / Medium / Low` priorities to the 52-week timeline. | Identifies which lower-priority project can be shifted to resolve an overload without disrupting fixed commitments. |
| **How much total labor effort does each job consume?** | Automatically calculates calendar duration, standard working days, and total estimated man-days per job inside `tbl_Jobs`. | Gives project managers a consistent view of job workload alongside weekly headcount pressure. |

---

## Quick Start Workflow

Follow these four steps to build and maintain a rolling 12-month crew capacity forecast.

### 1. Set Your Baseline Operating Parameters (`00_SETUP`)
Configure your standard workforce assumptions once in the control layer: core crew size (e.g., 11 painters), standard working days per week (e.g., 5 days), planning start date (a Monday), planning horizon (e.g., 12 months), near-capacity warning threshold (e.g., 90%), staffing lead time (e.g., 4 weeks), and minimum useful fill slot (e.g., 1 week). All downstream formulas read from these named parameters automatically.

### 2. Input Your Active & Planned Job Schedule (`01_JOBS`)
Enter active and upcoming jobs into the structured operational table (`tbl_Jobs`). Whenever a customer moves a start date or a site runs long, update the job row directly:
- **Job ID & Job Name**
- **Start Date & End Date**
- **Painters Required**
- **Status** (`Planned`, `Active`, `On Hold`, `Completed`) & **Priority** (`High`, `Medium`, `Low`)

The workbook automatically calculates calendar days, standard working days, total man-days, and whether each job should be included in the active capacity plan.

### 3. Review Automated Capacity Signals (`02_RESOURCE_PLAN`, `03_12M_TIMELINE`, `04_DASHBOARD`)
The calculation engine translates your job dates into weekly demand and flags each week using three explicit operational states:
- **OPEN** — Utilization is below your warning threshold; usable spare capacity exists.
- **FULL** — Utilization has reached your near-capacity threshold without exceeding available headcount; protect the schedule before inserting extra work.
- **OVERLOAD** — Scheduled crew demand exceeds available painters; a quantifiable staffing shortage is detected.

<img width="1920" height="790" alt="Weekly Capacity Forecast Signals: OPEN, FULL, and OVERLOAD" src="https://github.com/user-attachments/assets/609c3417-b29a-472c-a5e8-7a801251bf09" />

### 4. Refresh Dates and Act on Conflicts
Painting schedules shift constantly due to weather, general contractor delays, and site readiness. Update the affected dates in `01_JOBS` and review the recalculated timeline and dashboard immediately—without manually redrawing a static Gantt chart. Use the priority tags and shortage counts to decide whether to move a low-priority job into an **OPEN** week, bring in temporary subcontract painters, or begin permanent hiring ahead of your lead-time window.

> **Trial vs. Full Workflow Note:** You can explore how changing job dates affects weekly crew demand and `OPEN / FULL / OVERLOAD` signals inside the [Browser Trial Experience](https://hyvoid.github.io/crew-scheduling-excel-template/). To maintain live multi-month job registers, customize validation and setup rules, save historical schedule snapshots, and run the complete 5-sheet Excel model offline, use the [Excel Crew Scheduling Workbook](https://theseusworkshop.com/l/kdeki?utm_source=github&utm_medium=GitHub%20README).

---

## The Business Logic & Methodology

### The Industry Logic Behind Crew Capacity Planning (and 3 Costly Blind Spots)

> **Core operating principle:** Crew capacity decisions must be evaluated against the *combined concurrent workload of overlapping jobs in each specific week*, not against isolated project estimates or monthly averages.

For painting and field-service contractors, the real scheduling problem is rarely the absence of a job list or a basic calendar. Most owners can easily list that Job A starts Monday, Job B starts two weeks later, and Job C wraps by month-end. The breakdown happens when weather pushes one project out, a client accelerates another, and a third runs long. Each individual adjustment looks small—until their crew requirements collide in the same week.

Three recurring blind spots catch even experienced contractors when relying on informal schedules:

#### 1. The Project-by-Project Illusion
- **What happens in practice:** Three projects requiring 4, 5, and 3 painters are accepted because each project easily fits inside an 11-painter team on its own.
- **Why the common approach fails:** Reviewing jobs individually ignores simultaneous resource consumption across shared calendar weeks.
- **The consequence:** Management assumes no extra labor is needed—until the overlapping week hits 12 painters required against 11 available (`109.1%` utilization), creating an unplanned 1-painter shortage.
- **How this workbook addresses it:** `02_RESOURCE_PLAN` tests every active job interval against every weekly window (`Job Start <= Week End` and `Job End >= Week Start`) and sums concurrent painter demand automatically.

#### 2. The Full-Equals-Overload Fallacy
- **What happens in practice:** A scheduler sees a week running at `100%` utilization (11 painters assigned out of 11 available) and treats it the same as an overloaded crisis.
- **Why the common approach fails:** Treating "fully booked" and "over capacity" as the same state blurs the line between protecting a tight schedule and incurring actual subcontracting or hiring costs.
- **The consequence:** Contractors may bring in external labor too early or reject well-timed work when the true staffing shortage is still zero.
- **How this workbook addresses it:** The engine separates warning-level **FULL** weeks (zero mathematical shortage, schedule protection needed) from **OVERLOAD** weeks (demand strictly exceeds headcount, explicit painter shortage quantified).

#### 3. Phantom Spare Capacity
- **What happens in practice:** A sales lead notices a month averaging 40–50% utilization and promises a new 3-painter job without checking exact weekly placement.
- **Why the common approach fails:** Monthly averages hide sharp weekly spikes. Spare capacity in Week 1 cannot absorb an overload in Week 3.
- **The consequence:** New fill-in work gets booked directly onto an already constrained week, turning an avoidable scheduling puzzle into a field conflict.
- **How this workbook addresses it:** Capacity is measured as a week-by-week **Net Capacity Gap** (`Available Capacity - Allocated Crew`) paired with a configurable minimum fill-slot threshold, turning idle time into verifiable booking windows.

### Why Understanding Crew Overlap Is Easy — But Managing It Manually Breaks Down

Summing crew counts for three jobs on paper takes seconds. Keeping that math accurate across a rolling 12-month pipeline with moving dates, changing statuses, and multiple priorities is where manual calendars and ad-hoc spreadsheets break down:

| Interacting Factor | What Goes Wrong in a Manual Calendar / DIY Spreadsheet | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Multi-week date overlaps** | Counting jobs only by start date misses projects that began earlier and carry into future weeks. | Interval overlap logic checks both start and end boundaries against every week in the 52–53 week sequence. |
| **Frequent schedule shifts** | Moving one customer date forces manual edits to colored Gantt bars and fragile summary rows, leaving stale totals behind. | Updating a date in `01_JOBS` automatically recalculates weekly demand, timeline bars, and dashboard alerts through one-way sheet dependencies. |
| **Changing job statuses** | Completed, paused (`On Hold`), or mis-typed date rows silently inflate or distort manual headcount totals. | The `Include in Plan` control column automatically excludes `Completed`, `On Hold`, reversed-date, or out-of-horizon records from capacity math. |
| **Changing core crew size** | Hard-coded headcounts (like `11`) and thresholds (like `90%`) buried in formulas create silent errors when a painter joins or leaves. | Global parameters live exclusively in `00_SETUP` as named references (`Param_CrewSize`, `Param_NearCapRate`, etc.) that update the entire workbook at once. |
| **Lead-time blindness** | Discovering an overload the Friday before mobilization leaves no time to hire or coordinate vetted subcontractors. | Rolling 12-month weekly forecasting paired with `Param_LeadTimeWeeks` highlights shortages early enough to act. |
| **Priority conflicts during overloads** | Knowing a week is overbooked does not reveal which specific job can safely move. | `03_12M_TIMELINE` maps overlapping jobs alongside `High / Medium / Low` priority ratings so low-priority work can be shifted into **OPEN** weeks. |

### Manual Schedule Tracking vs. This Workbook

| Real-World Challenge | Common Manual / DIY Approach | How This Workbook Handles It |
| :--- | :--- | :--- |
| **Moving project dates** | Manually shifting bars on a static calendar or whiteboard, often missing downstream ripple effects on crew totals. | Editing `Start Date` or `End Date` in `tbl_Jobs` immediately recalculates weekly allocated crew, utilization, and gaps across all downstream tabs. |
| **Evaluating new bids** | Estimating job feasibility in isolation and hoping the crew can squeeze it in. | Lets you test a proposed job's dates and painter count against existing commitments to preview **OPEN / FULL / OVERLOAD** impact before promising a start date. |
| **Deciding when to hire or subcontract** | Making reactive hiring decisions after a stressful week, without knowing if the spike is temporary or recurring. | Quantifies the exact painter shortage per week and shows whether the gap is an isolated 1-week overlap or a multi-week capacity deficit. |
| **Filling idle crew periods** | Guessing where gaps exist inside a flat project list or email thread. | Surfaces **OPEN** weeks and positive net capacity gaps explicitly so sales can pursue appropriately sized fill-in jobs. |
| **Resolving overlapping commitments** | Knowing two or three jobs collide, then guessing which one to push back. | Displays concurrent jobs on the 52-week timeline with priority tags, clarifying whether rescheduling a low-priority job eliminates the overload entirely. |

---

## Who This Is For & Supported Scenarios

This workbook is built for small-to-medium painting contractors, trade subcontractors, and field-service operators managing a relatively stable core crew against a shifting pipeline of multi-day or multi-week projects.

### Primary Users
- **Painting Business Owners** forecasting when to hire subcontractors, adjust crew headcount, or actively sell fill-in work for slow weeks.
- **Construction & Painting Project Managers** balancing concurrent commercial or residential jobs without overcommitting field crews.
- **Field Service Schedulers & Dispatch Coordinators** evaluating start-date feasibility and locating usable **OPEN** windows for short-duration repair or touch-up jobs.

### Ideal Operating Conditions
- Your core team is sized such that adding, losing, or shifting 1–2 painters materially changes weekly capacity.
- Project start and completion dates move regularly due to weather, site readiness, or upstream trade delays.
- You need structured 12-month capacity visibility without the setup cost and administrative overhead of enterprise ERP or workforce-management suites.

### Scope & Limitations
This tool focuses strictly on **macro-level weekly crew capacity planning over a rolling 12-month horizon**. It is **not** designed to replace:
- Granular daily task dispatching or individual worker shift rostering.
- Payroll processing, time-clock tracking, or HR compliance records.
- Detailed job-cost estimating, material takeoffs, or client invoicing.

---

## Technical Details

<details>
<summary>Expand for workbook architecture, sheet structure, worked example, formula reference, validation rules, and browser-trial technical scope</summary>

### Workbook Architecture

The Excel workbook uses a deliberate **four-layer architecture across five worksheets** with strictly one-way data dependencies—users never need to manually copy calculated figures between sheets.

```text
00_SETUP (Control Layer)
    |
    | Global named parameters
    v
01_JOBS (Operational Input Layer)
    |
    | Structured job register (tbl_Jobs)
    v
02_RESOURCE_PLAN (Weekly Calculation Engine)
    |
    +----------------> 03_12M_TIMELINE (Visual Scheduling / Conflict Layer)
    |
    +----------------> 04_DASHBOARD (Management Decision Layer)
```

| Sheet | Role | Primary Responsibility |
| :--- | :--- | :--- |
| `00_SETUP` | Control layer | Maintains crew size, working days, planning horizon, thresholds, lead time, minimum fill slots, and validation lists. |
| `01_JOBS` | Input layer | Stores active and planned painting jobs in structured Excel Table `tbl_Jobs` (manual inputs in `A:G`, automatic calculations in `H:K`). |
| `02_RESOURCE_PLAN` | Calculation engine | Generates the 52–53 week rolling axis and computes active jobs, allocated crew, available capacity, net capacity gap, utilization, status, and staffing shortage. |
| `03_12M_TIMELINE` | Visual scheduling layer | Displays the 52-week project timeline and highlights overlapping capacity conflicts alongside priority levels. |
| `04_DASHBOARD` | Decision layer | Summarizes key capacity indicators, upcoming shortages, open booking windows, and management alerts. |

### Browser Trial Implementation Scope

The GitHub Pages trial experience (`https://hyvoid.github.io/crew-scheduling-excel-template/`) is a lightweight browser walkthrough built to demonstrate the core input-to-capacity feedback loop (job dates -> weekly demand -> `OPEN / FULL / OVERLOAD` signals). It intentionally omits the multi-sheet Excel architecture, Excel Table governance (`tbl_Jobs`), local offline storage, audit-ready file persistence, and full workbook customization available in the `.xlsx` file.

---

### `00_SETUP` — Control Layer

`00_SETUP` serves as the single source of truth for planning assumptions so downstream formulas never hard-code numbers like `11`, `90%`, or `12`.

| Parameter | Example | Named Reference | Purpose |
| :--- | :---: | :--- | :--- |
| Crew Size | `11` | `Param_CrewSize` | Available core painters |
| Working Days | `5` | `Param_WorkDays` | Standard working days per painter per week |
| Planning Start | `2026-09-07` | `Param_StartDate` | First Monday in the planning horizon |
| Horizon | `12 months` | `Param_HorizonM` | Rolling planning period |
| Near Capacity Threshold | `90%` | `Param_NearCapRate` | Warning threshold separating `OPEN` from `FULL` |
| Staffing Lead Time | `4 weeks` | `Param_LeadTimeWeeks` | Advance preparation window for staffing action |
| Minimum Fill Slot | `1 week` | `Param_MinFillSlot` | Minimum useful open capacity window |
| Currency | `$` | `Param_Currency` | Localization symbol |
| Unit Label | `Painters` | `Param_UnitLabel` | Workforce display label |

Derived control references: `Setup_EndDate`, `Setup_TotalWeeks`, and `Setup_WeeklyManDays`.

---

### `01_JOBS` — Operational Input Layer

`01_JOBS` is the sole day-to-day data entry sheet, implemented as an Excel Table named `tbl_Jobs`.

- **Manual Input Columns (`A:G`):** `Job ID` (Text), `Job Name` (Text), `Start Date` (Date), `End Date` (Date), `Painters Required` (Integer), `Status` (`Planned` / `Active` / `On Hold` / `Completed`), `Priority` (`High` / `Medium` / `Low`).
- **Automatic Analysis Columns (`H:K`):** `Calendar Days`, `Work Days`, `Total Man-Days`, `Include in Plan`. These `[Auto]` columns should not be manually overwritten.

---

### `02_RESOURCE_PLAN` — Weekly Capacity Engine

Generates a continuous weekly sequence (approximately 52–53 weeks for a 12-month horizon) tracking:
`Week Index`, `Week Start`, `Week End`, `Month`, `Active Jobs`, `Allocated Crew`, `Available Capacity`, `Net Capacity Gap`, `Utilization`, `Capacity Status`, and `Staffing Shortage`.

```text
Allocated Crew vs. Available Capacity
    |-- Utilization < Near Capacity Threshold  --> OPEN
    |-- Threshold <= Utilization <= 100%       --> FULL
    +-- Allocated Crew > Available Capacity    --> OVERLOAD (Shortage > 0)
```

---

### Worked Example Scenario

Assume a core crew of **11 painters** working a standard 5-day week with three scheduled jobs:

| Job | Start | End | Painters | Priority |
| :--- | :--- | :--- | :---: | :--- |
| `J-26-001` | Sep 7 | Sep 25 | 4 | High |
| `J-26-002` | Sep 14 | Oct 9 | 5 | Medium |
| `J-26-003` | Sep 21 | Sep 25 | 3 | Low |

Weekly capacity engine output:

| Week | Allocated Crew | Capacity | Utilization | Status | Shortage |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Sep 7–13 | 4 | 11 | 36.4% | OPEN | 0 |
| Sep 14–20 | 9 | 11 | 81.8% | OPEN | 0 |
| **Sep 21–27** | **12** | **11** | **109.1%** | **OVERLOAD** | **1** |
| Sep 28–Oct 4 | 5 | 11 | 45.5% | OPEN | 0 |
| Oct 5–11 | 5 | 11 | 45.5% | OPEN | 0 |

**Decision outcome:** During **Sep 21–27**, concurrent demand reaches 12 painters (`4 + 5 + 3`), creating a 1-painter shortage. Because `J-26-003` is marked **Low** priority, shifting it into a later **OPEN** week drops Sep 21–27 demand from 12 to 9 painters (`81.8%`, **OPEN**), removing the need for external labor. If all three dates are contractually fixed, the model quantifies the exact staffing response required: secure **1 external painter** for that single week.

---

### Formula Reference

#### Setup Formulas
- **Planning end date:**
  ```excel
  =EDATE(Param_StartDate, Param_HorizonM)-1
  ```
- **Total planning weeks:**
  ```excel
  =ROUNDUP((Setup_EndDate-Param_StartDate+1)/7,0)
  ```
- **Weekly man-day capacity:**
  ```excel
  =Param_CrewSize*Param_WorkDays
  ```

#### Job-Level Formulas (`tbl_Jobs`)
- **Calendar duration (inclusive):**
  ```excel
  =[@[计划完工日]]-[@[计划进场日]]+1
  ```
- **Standard working days (excluding standard weekends):**
  ```excel
  =NETWORKDAYS.INTL([@[计划进场日]], [@[计划完工日]], 1)
  ```
- **Total estimated man-days:**
  ```excel
  =[@[所需油漆工数]]*[@[施工工作日]]
  ```
- **Include-in-plan control:**
  ```excel
  =IF(
      AND(
          OR(
              [@[施工状态]]="Planned",
              [@[施工状态]]="Active"
          ),
          [@[计划完工日]]>=Param_StartDate,
          [@[计划进场日]]<=Setup_EndDate,
          [@[计划完工日]]>=[@[计划进场日]]
      ),
      "Y",
      "N"
  )
  ```

#### Weekly Resource Formulas (`02_RESOURCE_PLAN`)
- **Week start sequence:** `=Param_StartDate+7*(SEQUENCE(Setup_TotalWeeks,,0))`
- **Week end (inclusive Sunday):** `=Plan_WeekStart+6`
- **Overlap condition:** `Job Start Date <= Week End Date` AND `Job End Date >= Week Start Date`
- **Allocated crew:** Sum of `Painters Required` across all valid (`Include in Plan = "Y"`) overlapping jobs
- **Net capacity gap:** `Available Capacity - Allocated Crew` (positive = spare capacity; negative = deficit)
- **Utilization:** `Allocated Crew / Available Capacity`
- **Staffing shortage:** `MAX(0, Allocated Crew - Available Capacity)`

---

### Validation Rules

| Field | Rule | Purpose / Protection |
| :--- | :--- | :--- |
| Crew Size | Positive integer within configured validation range | Rejects invalid headcount inputs. |
| Working Days | Integer from `1` to `7` | Prevents impossible weekly work-day assumptions. |
| Planning Start Date | Must be a Monday | Keeps weekly timeline alignment consistent. |
| Planning Horizon | Integer from `1` to `24` months | Prevents invalid planning spans. |
| Near Capacity Threshold | `50%`–`100%` | Maintains meaningful warning levels. |
| Staffing Lead Time | Non-negative value | Distinguishes normal planning from urgent staffing gaps. |
| Minimum Fill Slot | Positive value | Filters out impractical micro-gaps from sales capacity. |
| Job ID | Unique identifier | Preserves project-level traceability. |
| Job Start / End Dates | Valid dates; `End Date >= Start Date` | Prevents negative or reversed durations. |
| Painters Required | Positive integer | Prevents zero or negative crew demand. |
| Job Status | `Planned` / `Active` / `On Hold` / `Completed` | Enforces consistent lifecycle filtering. |
| Job Priority | `High` / `Medium` / `Low` | Enables structured conflict resolution. |
| Automatic Columns & Resource Plan | Formula-driven; do not manually overwrite | Protects structured references and dynamic array continuity. |

</details>

---

## Questions, Feedback & Ongoing Product Updates

This toolkit is maintained and refined through real-world painting contractor scheduling, overlap resolution, and staffing workflows. If you use the browser trial or Excel workbook, you can ask questions, suggest improvements, report issues, or follow updates below:

- **Questions & workflow fit:** [Ask about moving job dates, crew sizing, OPEN/FULL/OVERLOAD thresholds, lead time, or conflict resolution](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/questions)
- **Ideas & improvements:** [Suggest new job statuses, holiday/weather assumptions, subcontractor tracking, or staffing views](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/ideas)
- **Report a bug or issue:** [Open the crew-scheduling-excel-template issue form](https://github.com/HyVoid/crew-scheduling-excel-template/issues/new?template=bug-report.yml)
- **Product updates & changelog:** [Follow maintenance notes and product updates](https://github.com/HyVoid/business-decision-toolbox/discussions/categories/product-updates)

_Privacy & reporting reminder: Share anonymized or synthetic sample data only. Do not upload employee names, personal contact details, payroll or HR records, customer names, private site addresses, contract documents, or unpublished project schedules. Use synthetic job IDs, dates, and crew counts, and note clearly whether your report applies to the browser trial experience or the Excel workbook._

---

## About Theseus Workshop

**Practical Tools for Clearer Business Decisions.**

Theseus Workshop turns recurring operational and industry logic into editable, unlocked Excel workbooks and operational guides. We build focused spreadsheet systems for teams and independent operators who need traceable calculations in familiar tools.

- **Get this workbook:** [View Crew Scheduling & Capacity Planner in the Workshop](https://theseusworkshop.com/l/kdeki?utm_source=github&utm_medium=GitHub%20README)
- **Explore all nine domains on GitHub:** [Business Decision Toolbox](https://github.com/HyVoid/business-decision-toolbox)
- **Publisher standards and background:** [About Theseus Workshop](https://github.com/HyVoid/HyVoid)

### Companion Tools

These related toolkits support adjacent stages of contractor estimating, project scheduling, labor costing, and workforce planning:

- **[commercial-plumbing-estimating](https://github.com/HyVoid/commercial-plumbing-estimating)** — Estimate and audit commercial MEP bid pricing from takeoff to final submission before scheduling awarded work.
- **[Construction-Cash-Flow-schedule](https://github.com/HyVoid/Construction-Cash-Flow-schedule)** — Convert construction schedules and bid-item registers into automated S-curves, time-phased cost forecasts, and planned progress trackers.
- **[project-timesheet-cost-calculator-excel](https://github.com/HyVoid/project-timesheet-cost-calculator-excel)** — Analyze project labor hours, cost allocation, and margin drift across active jobs once work is underway.
- **[workforce-payroll-planning-](https://github.com/HyVoid/workforce-payroll-planning-)** — Consolidate annual payroll spending, contracted hours, overtime ratios, and team utilization into one cross-department workforce capacity framework.
- **[manufacturing-capacity-planning-template](https://github.com/HyVoid/manufacturing-capacity-planning-template)** — Apply a related labor-capacity and staffing decision model to production schedules and shift-based operations.

---

## License

The documentation and repository assets hosted in this GitHub repository are released under the **Apache License 2.0**. See the [LICENSE](LICENSE) file for the complete license text.

The downloadable Excel workbook distributed via Theseus Workshop is provided under the access and usage terms specified on its [product page](https://theseusworkshop.com/l/kdeki?utm_source=github&utm_medium=GitHub%20README).

---

## Keep Thinking with Theseus Workshop

Every repository in Theseus Workshop documents the logic behind a recurring operational decision. Pick up where it helps most:

1. **Put this method to work:** [View Crew Scheduling & Capacity Planner in the Workshop](https://theseusworkshop.com/l/kdeki?utm_source=github&utm_medium=GitHub%20README) to inspect workbook previews and download the editable Excel workbook.
2. **Read the logic behind the numbers:** [Explore the Journal](https://blog.theseusworkshop.com/) for operational guides on calculation rules, assumptions, and decision trade-offs.
3. **Look through other operational domains:** [Browse the Workshop](https://theseusworkshop.com/) to inspect editable workbooks and free starter sheets across nine domains. Buying is optional.
4. **Follow for the long term:** [Subscribe by email](https://theseusworkshop.com/subscribe) or follow the [RSS feed](https://blog.theseusworkshop.com/feed.xml) for quiet notes on new operational guides, free starter sheets, and domain workbooks.

---

**Theseus Workshop**  
*Stay Curious. Choose Thoughtfully. Deliver Reliably.*

Build the judgment everyday work rarely teaches.  
**Keep thinking with Theseus Workshop.**
