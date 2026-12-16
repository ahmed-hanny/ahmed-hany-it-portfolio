# Practical Lab — Design a Simple Algorithm

> **Supplementary practice — not an official Coursera lab.**  
> **Scenario:** Resetting a password for a fictional test account.  
> **Execution type:** Algorithm and Flowchart design simulation. No application, account, or password-reset service was built or executed.

## Lab Overview

| Item | Details |
|---|---|
| Course | Google IT Support Professional Certificate — Course 1: Technical Support Fundamentals |
| Unit | Unit 01 — Introduction to Information Technology |
| Lesson | Lesson 03 — From the Abacus to the Analytical Engine |
| Category | Algorithm Design / Logical Thinking / Flowcharts |
| Scenario | Secure password recovery for a fictional account |
| Deliverables | 8-step algorithm, success and failure paths, Flowchart, and verification cases |
| Simulation status | Design completed in guided practice |
| Real software implementation | Not performed |

## Objective

Design a simple, logical, and secure password-recovery algorithm with 6–8 steps. The algorithm must:

- Identify the required inputs.
- Verify the user through a pre-registered recovery channel.
- Handle valid and invalid verification codes.
- Prevent password changes before successful verification.
- Validate the new password and its confirmation.
- Securely save the new password and invalidate the used recovery code.
- Display a clear success message and finish the process.

## Scenario

A fictional user selects **Forgot Password** for a test account. The system must allow a password reset only after the user proves control of a recovery method that was already registered and verified for the account.

No real account, personal phone number, email address, OTP, or password is used.

## 1. Inputs

| Input | Purpose | Important rule |
|---|---|---|
| Username or email | Identify the account | The identifier is not proof of identity by itself. |
| Phone number (if used) | Identify the account or recovery method | The system must use the recovery number already registered and verified for the account. |
| CAPTCHA / anti-bot check | Help reduce automated abuse | CAPTCHA is an anti-automation control, not identity verification. |
| OTP | Verify control of the recovery channel | It must be valid, time-limited, single-use, and rate-limited. |
| New password | Set the replacement credential | Must satisfy the service's password policy. |
| Confirm password | Detect typing mistakes | Must match the new password exactly. |

## 2. Identity Verification

The system sends an OTP only to a recovery email address or phone number that was previously registered and verified for the account.

The system must not treat a new email address or phone number typed into the reset form as proof of account ownership.

The code is checked for:
- Correctness.
- Expiration.
- Previous use.
- Attempt limits.

A successful CAPTCHA does not replace this identity-verification step.

## 3. Final Algorithm — 8 Steps

1. **Collect Inputs:** The user enters a username, email address, or phone number. The system may apply an anti-bot check such as CAPTCHA.
2. **Locate Account and Send OTP:** The system locates the account and sends a one-time verification code to the account's previously registered and verified recovery channel.
3. **Receive OTP:** The user enters the received OTP in the recovery form.
4. **Verify OTP:** The system checks whether the code is correct, unexpired, unused, and within the allowed attempt limit.
5. **Handle the Decision:** If the OTP is invalid or expired, deny access to password reset, show a safe error message, and allow a retry or a new code subject to rate limits. If the attempt limit is reached, temporarily rate-limit the flow. If the OTP is valid, continue.
6. **Grant Temporary Reset Access:** Create a short-lived, one-time password-reset session and display the new-password form. Do not allow this form to be reached before verification succeeds.
7. **Validate and Save:** The user enters a new password and confirms it. The system checks the password policy and exact match. If validation fails, show an appropriate message and request correction. If it succeeds, save the password using a secure password-hashing method, then invalidate the OTP and reset session.
8. **Confirm and End:** Display a success message and direct the user to the normal login page. Do not display or pre-fill the newly created password.

## 4. Decision Logic

### Path A — Valid OTP

- The system accepts the OTP only if it is correct, unused, and not expired.
- It creates a short-lived reset session.
- The new-password form becomes available.
- The password is saved only after policy and confirmation checks pass.
- The OTP and reset session are invalidated after successful completion.

### Path B — Invalid OTP

- The system denies access to the password-reset form.
- It displays a safe message that the code could not be verified.
- It allows another attempt only within configured limits.
- A newly issued OTP invalidates the previous OTP.
- After the attempt limit is reached, the flow is temporarily rate-limited.

## 5. Password Validation Rules

The exercise discussed user-friendly validation features:

- A password-strength indicator.
- A show/hide password control.
- A confirmation field.
- A clear mismatch message below the confirmation field.
- A clear message explaining any password-policy failure.

Security design notes:

- The password policy should follow the service's approved security standard.
- Do not impose arbitrary character restrictions such as banning all symbols or brackets.
- Check new passwords against common or known-compromised password lists where supported.
- Store passwords using a suitable password-hashing method; never store them as plain text.
- The password itself should not be displayed after saving or automatically filled into the login form.

## 6. Flowchart

The Flowchart below shows the success path and failure path. It includes Start, Process, Decision, and End states.

```mermaid
flowchart TD
    A([Start]) --> B[Enter username, email or phone]
    B --> C[Apply anti-bot check when required]
    C --> D[Locate account and send OTP to a pre-verified recovery channel]
    D --> E[User enters OTP]
    E --> F{OTP correct, unused and not expired?}
    F -- No --> G[Reject reset access and show safe error]
    G --> H{Attempts remaining?}
    H -- Yes --> E
    H -- No --> I([End - Temporarily rate-limited])
    F -- Yes --> J[Create a short-lived one-time reset session]
    J --> K[Enter new password and confirmation]
    K --> L{Password policy met and values match?}
    L -- No --> M[Show validation message]
    M --> K
    L -- Yes --> N[Hash and save password securely]
    N --> O[Invalidate OTP and reset session]
    O --> P[Show success message and redirect to login]
    P --> Q([End])
```

Editable source: [flowchart.mmd](./flowchart.mmd).

## 7. Verification Test Cases

| Test case | Expected result | Pass condition |
|---|---|---|
| Correct, unused, unexpired OTP | Allow temporary reset session | Password form is available only after verification |
| Incorrect OTP | Deny reset access | User cannot reach password form |
| Expired OTP | Deny reset access | Expired code is rejected |
| Previously used OTP | Deny reset access | Code cannot be reused |
| Too many incorrect attempts | Temporarily rate-limit the flow | Further attempts are blocked for the configured period |
| New OTP requested | Issue replacement code and invalidate old one | Previous code no longer works |
| Password fields do not match | Reject save and show mismatch message | Password is not changed |
| Password fails policy | Reject save and explain the requirement | Password is not changed |
| Password and confirmation are valid | Save securely and finish | Success message appears; OTP/reset session is invalidated |
| Attempt to open reset form before OTP verification | Deny access | No password change is possible |

## 8. AI-Assisted Design Note

AI can help convert a written requirement into a structured algorithm, identify missing branches, and produce a first Flowchart draft. The designer must still inspect the logic, check security conditions, and test both success and failure paths.

For a real service, the implementation should also be reviewed against the organization's security requirements and tested for abuse cases.

## Lessons Learned

- An algorithm describes a sequence of steps; it is not itself an executable program.
- Inputs, processes, decisions, and outputs make a process easier to reason about.
- A decision point can split an algorithm into success and failure paths.
- Identity verification must happen before password-reset access is granted.
- CAPTCHA helps control automated abuse but does not prove a user's identity.
- OTPs should be time-limited, single-use, and protected by attempt limits.
- A reset session should be temporary and invalidated after use.
- Passwords must be stored securely using password hashing rather than plain text.
- A Flowchart makes missing branches and unsafe paths easier to spot.

## Reflection

I designed an eight-step password-recovery algorithm, identified its inputs, described the OTP verification decision, and covered both success and failure paths. I also created a Flowchart and verification cases to check that a user cannot change a password before successful verification.

## Execution Record

- **Status:** Design simulation completed.
- **Date:** December 17, 2026.
- **Tools:** Chat-based guided design; Mermaid Flowchart source.
- **Real application:** Not implemented.
- **Real account or credentials:** Not used.
- **Evidence:** Algorithm, Flowchart source, and verification checklist are included in this folder.
