# Lesson 08 — Mobile Devices: Interview Questions

The answers below are suggested responses for study. Practice explaining the reasoning in your own words.

## Fundamentals

### 1. What is a mobile device?
A portable computing device such as a smartphone, tablet, wearable, or handheld terminal. It combines processing, memory, persistent storage, a battery, sensors, a display/input system, and connectivity.

### 2. What is a System-on-Chip (SoC)?
An integrated package that combines several computing components, often including CPU cores, GPU, memory controllers, image processing, security, and connectivity functions.

### 3. What is the difference between RAM and flash storage?
RAM is volatile working memory used by active processes. Flash storage is non-volatile and retains the OS, apps, and files when the device is powered off.

### 4. What is the difference between Android and iOS from a support perspective?
They use different interfaces, management features, update processes, backup methods, and troubleshooting paths. A technician must confirm the exact OS and version before giving instructions.

### 5. Why is it important to identify the exact device model?
Hardware capabilities, supported bands, ports, OS support, settings, and vendor troubleshooting steps vary by model and region.

## Connectivity

### 6. What is the difference between Wi-Fi and cellular data?
Wi-Fi connects the device to a wireless local network. Cellular data uses a mobile carrier network and an active SIM/eSIM service.

### 7. A phone shows connected to Wi-Fi but cannot access the internet. What would you check?
Check whether other devices work, whether a captive portal is required, whether the issue is limited to one app, and whether the network has DHCP, DNS, or upstream connectivity problems.

### 8. What is Bluetooth used for?
Short-range wireless connections to peripherals such as headsets, keyboards, speakers, and wearables.

### 9. What is NFC?
Near Field Communication is a short-range wireless technology used for supported contactless transactions, access, pairing, and tag interactions.

### 10. What is the difference between a physical SIM and an eSIM?
A physical SIM is removable. An eSIM is a digital subscriber profile provisioned to an embedded SIM component. Support depends on device, carrier, and region.

### 11. What is tethering or a mobile hotspot?
It shares a device's internet connection with other devices over Wi-Fi, USB, or Bluetooth, depending on device support and carrier policy.

## Security and Data

### 12. What security controls should a mobile device have?
A strong passcode, automatic lock, encryption, current OS/app updates, trusted app sources, least-privilege permissions, MFA, and approved lost-device controls.

### 13. What is the difference between synchronization and backup?
Synchronization keeps selected data consistent across services/devices; deletion may synchronize too. Backup creates a recoverable copy intended for restoration.

### 14. Why should you verify a backup before factory resetting a phone?
A reset can erase local data and settings. The technician must verify what is backed up, its last successful time, account access, and any app-specific backup requirements.

### 15. What is MDM?
Mobile Device Management is an organizational system for enrolling devices, applying policies, configuring settings, deploying managed apps, checking compliance, and performing approved remote actions.

### 16. What is BYOD?
Bring Your Own Device is a policy in which employees use personally owned devices for work. IT must respect privacy boundaries and apply only authorized organizational controls.

### 17. What is the principle of least privilege for mobile apps?
Grant only the permissions an app needs to perform its legitimate function, and review or revoke unnecessary permissions according to policy.

## Troubleshooting Scenarios

### 18. A user reports that mobile data is not working. What do you ask and check?
Ask when it started, whether calls/texts work, whether the device shows signal, and whether other users are affected. Check Airplane Mode, mobile data, SIM/eSIM status, plan/service status, network selection, and carrier outage information. Avoid deleting an eSIM profile without a recovery plan.

### 19. A Bluetooth headset will not pair. How do you troubleshoot?
Confirm charge and pairing mode, ensure it is not connected elsewhere, check Bluetooth state, review compatibility, and follow vendor pairing steps. Remove an old pairing only if the user can re-pair it.

### 20. A phone is running out of storage. What is your approach?
Review the storage breakdown with the user, identify large categories, verify backups, and obtain approval before deleting files or app data.

### 21. A user's battery drains quickly. What would you investigate?
Review battery usage, screen brightness, signal quality, background activity, recent app/OS changes, and manufacturer battery diagnostics. Do not assume the battery must be replaced without evidence.

### 22. An app repeatedly crashes. What steps would you take?
Determine whether one app is affected, record its version and errors, check service status and updates, restart the app/device, and consider cache or reinstall steps only after checking data and sign-in implications.

### 23. What information belongs in a mobile-device support ticket?
Device model and OS version, symptom and time, affected app/network, error text, troubleshooting steps, results, data/security impact, and escalation. Do not record passwords or authentication codes.

### 24. When should you escalate a mobile issue?
Escalate when it involves carrier provisioning, suspected compromise, hardware damage, warranty repair, MDM policy, account recovery, or a fault outside the support team's permissions.

### 25. Why should factory reset be a last resort?
It can erase local data, remove settings, and create account/recovery challenges. Use it only when justified, authorized, and supported by a verified backup and recovery plan.

## Interview Practice Scenario

**Scenario:** An employee's personally owned Android phone can browse the internet over Wi-Fi, but the company email app cannot sync.

A strong response should:
1. Confirm device model, Android version, email app, and exact error.
2. Determine whether the issue affects only corporate email.
3. Check internet access, app status, date/time, account authentication, and required permissions or organizational policies.
4. Check whether the account requires MFA, a compliant device, VPN, or MDM enrollment.
5. Avoid asking for or recording the user's password or MFA code.
6. Escalate identity, mail-service, or MDM policy issues to the responsible team.
7. Document the result without collecting unnecessary personal information.
