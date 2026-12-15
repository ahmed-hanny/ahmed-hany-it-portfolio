**Portfolio path:** Google IT Support Professional Certificate → Course 1 → Unit 01 → Lesson 01.  

# Practical Lab — IT Support Intake and Data-to-Information

> **Supplementary practice — not an official Coursera lab.**  
> This exercise uses fictional ticket records and a fictional user scenario for learning purposes only.

## Lab Overview

| Item | Details |
|---|---|
| Status | Completed |
| Completion date | December 15, 2026 |
| Category | IT Support / Service Desk Fundamentals |
| Tools | Microsoft Excel, Notepad |
| Dataset | 6 fictional IT support tickets |
| Main skills | Ticket intake, data organization, filtering, basic analysis, user-centered support |

## Objective

Practice two foundational IT support skills:

1. Understand a user's goal, document symptoms, establish the known scope of an incident, and ask clarifying questions before troubleshooting.
2. Turn raw ticket records into useful information by organizing and analyzing them in Microsoft Excel.

## Environment

- Windows PC or laptop
- Microsoft Excel
- Notepad
- Fictional training data only

## Part A — Create and Organize Data

### 1. Ticket dataset

The following six records were entered into Excel and formatted as an Excel Table.

| Ticket ID | Department | Device | Issue | Status |
|---|---|---|---|---|
| T-001 | HR | Laptop | Cannot sign in | Open |
| T-002 | Finance | Desktop | Printer not responding | Open |
| T-003 | Sales | Laptop | Cannot sign in | Resolved |
| T-004 | HR | Desktop | Application is slow | Open |
| T-005 | Finance | Laptop | Cannot sign in | Open |
| T-006 | Sales | Desktop | Printer not responding | Resolved |

### 2. Excel table and filtering

- Converted the source range `A1:E7` into an Excel Table using **Ctrl + T**.
- Used the **Issue** column filter to display only `Cannot sign in` tickets.
- Confirmed that the filter displayed three matching records.
- Cleared the filter and confirmed that all six records were visible again.

### 3. Analysis formulas

**Count tickets by issue**

In the analysis table, the issue labels were entered in column G. The formula in H2 was:

```excel
=COUNTIF($D$2:$D$7,G2)
```

The formula was filled down for the remaining issue types.

**Count tickets by department**

Department labels were entered in column J. The formula in K2 was:

```excel
=COUNTIF($B$2:$B$7,J2)
```

The formula was filled down for HR, Finance, and Sales.

**Count tickets by status**

Status labels were entered in column M. The formula in N2 was:

```excel
=COUNTIF($E$2:$E$7,M2)
```

The formula was filled down for Open and Resolved.

**Verify totals**

The `SUM` function was used to add each analysis table's category counts and compare the result with the six source records. For example:

```excel
=SUM(H2:H4)
```

## Part B — Results and Interpretation

### Tickets by issue

| Issue | Ticket count |
|---|---:|
| Cannot sign in | 3 |
| Printer not responding | 2 |
| Application is slow | 1 |
| **Total** | **6** |

`Cannot sign in` was the most frequently reported issue, representing 50% of the six sample tickets.

### Tickets by department

| Department | Ticket count |
|---|---:|
| HR | 2 |
| Finance | 2 |
| Sales | 2 |
| **Total** | **6** |

All three departments had the same number of tickets. No department had a higher ticket count than the others.

### Tickets by status

| Status | Ticket count |
|---|---:|
| Open | 4 |
| Resolved | 2 |
| **Total** | **6** |

Four tickets remained open in the sample dataset.

### Key finding and recommended triage

Two of the three `Cannot sign in` tickets were still open. This makes the issue worth investigating, but **frequency alone does not determine priority**.

Before deciding the order of work, the IT Support team should assess each open ticket using:

- **Impact:** How much work is affected, and how many users or business services are affected?
- **Urgency:** How quickly does the issue need to be addressed?
- **Scope:** Is the issue limited to one user/device, or does it affect multiple users or systems?

The team can then prioritize the open login tickets alongside the open printer and application-performance tickets based on business impact and urgency.

## Part C — User-Centered Support Intake

The following is a fictional incident scenario created for practice. It is not a real employee report.

### Incident details

| Field | Recorded information |
|---|---|
| Ticket ID | T-001 |
| User | Mona Hassan (fictional) |
| Department | HR |
| Device | Laptop |
| Issue | Cannot sign in |
| Status | Open — intake and initial assessment only |

### User's goal

The user needs to access the company's HR system to review and update employee records as part of her daily work.

### Reported symptoms

After entering her login credentials, the user cannot access the system and is returned to the sign-in screen.

### Known scope

The issue has been reported on one HR employee's laptop. It has not yet been confirmed whether other users or devices are affected.

### First clarifying questions

1. What exact error message appears when you try to sign in?
2. When did the issue start, and were you able to access the HR system successfully before?
3. Can you sign in to Windows and access other company applications, or is the problem limited to the HR system?

### Initial safe action

Verify that the laptop is connected to the company network or the approved VPN, if required.

Do not ask the user for their password, reset credentials, or change account settings before gathering enough information to identify the likely cause.

> **Scope note:** This exercise stops at incident intake and initial assessment. No root cause was confirmed and no technical fix was performed. The fictional ticket therefore remains **Open**.

## Verification

The following checks were completed:

- [x] Confirmed that the source dataset contains six ticket records.
- [x] Filtered `Cannot sign in` and confirmed that three records matched.
- [x] Confirmed that issue-category counts add up to six.
- [x] Confirmed that department counts add up to six.
- [x] Confirmed that status counts add up to six.
- [x] Confirmed the status breakdown: four Open and two Resolved.
- [x] Reviewed the fictional incident ticket for a clear user goal, symptoms, known scope, clarifying questions, and a safe initial action.

## Troubleshooting Notes

During formula entry, I initially had some confusion about selecting the correct cell and entering the `COUNTIF` formula in the appropriate row. I resolved this by checking the cell references and entering the formula in the corresponding result cell before filling it down.

General checks when formula results do not match:

1. Confirm that the formula range includes all six data rows.
2. Check that category names are spelled consistently and do not contain extra spaces.
3. Clear active filters before reviewing the full dataset.
4. Compare the sum of each category table with the six source records.

## Execution Record

| Field | Result |
|---|---|
| Status | Completed |
| Date | December 15, 2026 |
| Tools used | Microsoft Excel, Notepad |
| Actual results | 6 total tickets; 3 login issues; 2 printer issues; 1 slow-application issue; 4 Open; 2 Resolved |
| Evidence | One combined screenshot is included below and stored in this lab folder. |

## Evidence

![Combined lab evidence showing the Excel ticket dataset, analysis results, and fictional incident ticket](./Evidence-01-03-Complete-Lab.png)

## Lessons Learned

- Learned the basic workflow of receiving and documenting an IT support ticket.
- Understood the difference between raw data and useful information extracted through organization and analysis.
- Practiced Excel Tables, filters, `COUNTIF`, and `SUM`.
- Learned to identify a user's goal, document symptoms, establish the known scope, and ask clarifying questions before troubleshooting.
- Learned that the most frequently reported issue is not automatically the highest-priority issue. Impact, urgency, and scope must also be considered.
- Practiced recording a safe initial action without making unverified changes to a user's account or device.

## Reflection

The six ticket records were raw data. By organizing them in an Excel Table, filtering them, and counting categories, I turned those records into information about issue frequency, department distribution, and ticket status.

The user-centered intake exercise showed why a support technician should understand what the user is trying to accomplish, document what is actually happening, and ask clarifying questions before attempting a fix. This helps avoid assumptions and supports a more accurate troubleshooting process.

---

*Training exercise completed using fictional data. No real employee information, credentials, or company systems were used.*
