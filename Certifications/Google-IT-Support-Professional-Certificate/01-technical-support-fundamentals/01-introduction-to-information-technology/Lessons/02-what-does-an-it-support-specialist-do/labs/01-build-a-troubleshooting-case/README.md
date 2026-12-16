# Practical Lab — Build a Troubleshooting Case

> **Supplementary practice — not an official Coursera lab.**  
> **Scenario type:** Fictional, guided troubleshooting simulation.  
> **Important:** No physical printer or Windows workstation was accessed during this chat-based exercise. The findings and successful fix below are simulated training results, not evidence of a real device repair.

## Lab Overview

| Item | Details |
|---|---|
| Course | Google IT Support Professional Certificate — Course 1: Technical Support Fundamentals |
| Unit | Unit 01 — Introduction to Information Technology |
| Lesson | Lesson 02 — What Does an IT Support Specialist Do? |
| Category | Windows / Printer Troubleshooting / Service Desk |
| Scenario | One employee cannot print while colleagues can use the same shared printer |
| Printer model | HP LaserJet M404 (fictional training environment) |
| Printer IP | 192.168.1.50 (fictional training address) |
| Tools discussed | Windows Settings, Print Queue, Services, Event Viewer, Printer Properties, Command Prompt, PowerShell |
| Simulation result | Resolved in the simulated case |
| Real-world execution | Not performed — screenshots from a real Windows environment are still required |

## Objective

Apply a structured troubleshooting methodology to an individual printer incident:

1. Record the user's report without assuming the cause.
2. Ask clarifying questions and establish the incident scope.
3. Inspect printer status, the print queue, connectivity, the Print Spooler service, Event Viewer, the driver, and port configuration.
4. Form and test hypotheses one at a time.
5. Apply only the approved configuration change supported by the findings.
6. Verify printing with a test page and the user's original document.
7. Draft a clear ticket and recommend a preventive action.

## Scenario

A fictional employee in the Accounting department reports:

> "I cannot print any of my work documents. My colleague sitting next to me can print to the same printer without any problem."

The employee's issue was limited to one workstation. Other employees could use the shared printer.

## 1. Identify the Problem

### Neutral problem description

A user is unable to print documents from their Windows workstation to the shared HP LaserJet M404 printer. Another employee can successfully print to the same printer. The user reports that printing worked on the previous business day, but print jobs now remain in the queue and do not complete.

### Questions asked

| Question | Simulated user response | Why it matters |
|---|---|---|
| When did the issue start? | Printing worked yesterday; the issue appeared today. | Establishes the time the symptom began. |
| Is an error displayed? | No clear pop-up; jobs remain in the queue. | Captures the visible symptom. |
| Is paper and toner available? | Yes; the printer shows no warning lights. | Checks basic physical conditions. |
| Are other employees affected? | No; two colleagues can print. | Narrows the scope to one workstation. |
| Is the correct printer selected? | Yes; HP LaserJet M404 is selected. | Checks for an incorrect printer selection. |

**Initial scope:** One user/workstation. The printer is shared and is working for other users.

## 2. Analyze Possible Causes

| Hypothesis | Reason for considering it | Initial assessment |
|---|---|---|
| Printer connectivity issue | A workstation may show a printer but still fail to submit print jobs. | Needs testing |
| Print Spooler or queued-job issue | Jobs remain pending in the Print Queue. | Needs testing |
| Printer driver issue | A damaged, unsuitable, or inconsistent driver can affect printing. | Needs testing |
| Printer port/protocol mismatch | The affected workstation may use a different port configuration from a working workstation. | Needs testing |

No cause was assumed from the presence of a stuck print job alone.

## 3. Test the Hypotheses

### 3.1 Inspect the Print Queue

The employee opened:

**Settings → Bluetooth & devices → Printers & scanners → HP LaserJet M404 → Open print queue**

Simulated findings:

| Document | Queue status |
|---|---|
| Invoice_001.pdf | Error - Printing |
| Report_March.docx | Printing |

The queue showed pending jobs. This was a symptom, not proof of a specific root cause.

### 3.2 Check printer status and network reachability

The printer status showed **Ready**.

The Standard TCP/IP Port was configured with the address 192.168.1.50. A ping test succeeded:

    ping 192.168.1.50

**Interpretation:** The workstation could reach the printer's IP address using ICMP. This did not prove that the print protocol or print service was configured correctly.

### 3.3 Check the Print Spooler and event log

The Print Spooler service showed:

| Property | Finding |
|---|---|
| Status | Running |
| Startup type | Automatic |

The PrintService Operational log was reviewed for events around the time of the incident. No relevant error was found in the simulated case.

**Interpretation:** These findings made a general service-startup failure less likely, but did not conclusively rule out every spooler or print-processing issue.

### 3.4 Compare the printer driver

The affected workstation and the working workstation showed the same driver name and version:

| Property | Affected workstation | Working workstation |
|---|---|---|
| Printer model | HP LaserJet M404 | HP LaserJet M404 |
| Driver name | HP LaserJet M404 Class Driver | HP LaserJet M404 Class Driver |
| Driver version | 1.0 | 1.0 |

**Interpretation:** No driver-name or version mismatch was identified. This did not prove that every driver file or setting was healthy, but it weakened the hypothesis of a simple driver mismatch.

### 3.5 Compare printer port configuration

The Standard TCP/IP Port settings were compared on the affected workstation and the working workstation.

| Setting | Affected workstation | Working workstation |
|---|---|---|
| Printer IP | 192.168.1.50 | 192.168.1.50 |
| Protocol | LPR | RAW |
| RAW TCP port | Not selected | 9100 |

The following PowerShell connectivity checks were run in the simulated environment:

    Test-NetConnection 192.168.1.50 -Port 9100
    Test-NetConnection 192.168.1.50 -Port 515

Both TCP connectivity tests returned <code>TcpTestSucceeded = True</code>.

The printer administrator confirmed that the approved configuration for this printer in the training scenario was **RAW on TCP port 9100**.

**Interpretation:** The affected workstation did not match the approved print-port configuration. The mismatch became the strongest hypothesis. Port reachability alone did not identify the root cause; the controlled configuration change and successful retest provided the confirming evidence in this simulation.

## 4. Implement the Solution

Before changing anything, the previous port settings were recorded so they could be restored if necessary.

The existing Standard TCP/IP Port was then updated using the approved configuration:

| Setting | Before | Approved configuration |
|---|---|---|
| Printer IP | 192.168.1.50 | 192.168.1.50 |
| Protocol | LPR | RAW |
| RAW TCP port | Not selected | 9100 |

The change was limited to the existing port configuration. The printer IP address was not changed.

**Change-control note:** In a real organization, confirm the printer's supported protocol and the organization's approved settings with the printer/network administrator before changing a port. Do not copy a colleague's settings blindly.

## 5. Verify Success

The simulated post-change checks were successful:

- A Windows test page printed successfully.
- The employee's original invoice printed successfully.
- The employee confirmed that normal printing had resumed.

**Simulated outcome:** Resolved.

A successful ping by itself would not have been sufficient verification. The test page and the user's original print job verified the actual printing workflow.

## 6. Document — AI-Assisted Ticket Draft

An AI assistant can turn sanitized technician notes into a structured ticket and improve clarity. The technician must validate every field against the actual investigation before saving or submitting it. AI must not invent symptoms, test results, a root cause, or a resolution.

### Ticket Summary

| Field | Entry |
|---|---|
| Ticket ID | TRAINING-PRN-001 |
| Category | Hardware / Printing |
| Affected user | Fictional Accounting employee |
| Device | Windows workstation |
| Printer | HP LaserJet M404 |
| Printer address | 192.168.1.50 |
| Scope | One workstation; other users can print |
| Status | Resolved in simulation |
| Priority | Not assigned; determine from business impact and urgency |

### Problem Description

The user is unable to print documents from their Windows workstation to the shared HP LaserJet M404 printer. Print jobs remain in the queue and do not complete. Other employees can print successfully to the same printer. The user reports that printing worked on the previous business day.

### Troubleshooting Performed

1. Confirmed that the issue was limited to one workstation.
2. Checked the Print Queue and observed jobs with pending/error statuses.
3. Confirmed that the printer showed Ready.
4. Confirmed IP reachability to 192.168.1.50.
5. Checked that Print Spooler was Running with Automatic startup.
6. Reviewed the PrintService Operational log; no relevant event was identified in the simulated case.
7. Compared driver name and version with a working workstation; they matched.
8. Compared Standard TCP/IP Port settings and found LPR on the affected workstation versus the approved RAW / TCP 9100 configuration.
9. Confirmed the approved configuration with the printer administrator.
10. Recorded the original port configuration before making the change.

### Root Cause

In the simulated case, the affected workstation used an LPR port configuration while the approved configuration for this printer was RAW over TCP port 9100. Updating the existing port to the approved configuration restored printing during the controlled retest.

### Resolution

Changed the existing Standard TCP/IP Port configuration to **RAW / TCP 9100**, retaining the printer IP address 192.168.1.50.

### Verification

A Windows test page printed successfully. The employee's invoice also printed successfully, and the user confirmed that printing was restored.

### Preventive Action

- Standardize printer deployment using the organization's approved printer configuration.
- Document the correct printer IP, protocol, and port settings in the internal knowledge base.
- Compare port settings with the approved standard when a single workstation cannot print but other users can.
- Review printer deployment methods or managed configuration policies to reduce workstation-to-workstation drift.
- Keep a record of configuration changes and rollback values.

### AI and Data-Handling Note

Only sanitized information should be sent to an AI assistant. Do not include passwords, access tokens, personal data, confidential documents, or sensitive company details. The technician remains accountable for verifying the final ticket.

## 7. Prevent Recurrence

The preventive recommendation is to maintain a standard, approved printer configuration and deploy it consistently. If the issue appears again on one workstation, compare its printer port settings with the approved configuration early in the investigation, while still completing the required checks rather than assuming the same cause.

## Visual Aids

The diagrams below were created for this portfolio record. They are **illustrative diagrams**, not screenshots captured from Windows or from a real printer.

![Simplified print-job path](./visuals/print-job-path.svg)

![Printer port configuration comparison](./visuals/printer-port-comparison.svg)

## Evidence and Execution Record

| Evidence item | Current state |
|---|---|
| Guided user interview and troubleshooting discussion | Completed in chat simulation |
| Simulated test results | Recorded above |
| Illustrative SVG diagrams | Included in this repository |
| Real Windows Print Queue screenshot | Pending real execution |
| Real Services / Event Viewer screenshot | Pending real execution |
| Real Printer Properties → Ports screenshot | Pending real execution |
| Real test-page output | Pending real execution |

### Execution Status

- **Simulation:** Completed.
- **Real device execution:** Not performed.
- **Portfolio completion status:** In Progress — do not mark as a real-world completed lab until the steps are performed on a test workstation/printer and genuine evidence is captured.

## Lessons Learned

- A print job remaining in the queue is a symptom, not a root-cause diagnosis.
- A successful ping confirms IP reachability but does not verify the complete printing workflow.
- A service showing Running does not guarantee that every operation it manages is functioning correctly.
- Driver names and versions should be compared before assuming a driver issue.
- A printer-port mismatch should be verified against the approved configuration before making a change.
- Change one relevant setting at a time, record the original configuration, and keep a rollback path.
- Verify the fix using both a test page and the user's original task.
- AI can help format and polish a ticket, but the technician must supply and validate the facts.

## Reflection

This exercise strengthened my ability to collect user information, determine incident scope, test possible causes, compare a working workstation with an affected workstation, and document a controlled fix. It also reinforced the difference between a simulated troubleshooting success and a real, evidence-backed lab execution.
