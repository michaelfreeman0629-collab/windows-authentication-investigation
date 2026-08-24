# Windows Authentication Investigation

## Overview
This project simulates a basic Windows authentication investigation. I generated multiple failed login attempts in a controlled Windows 10 lab environment and used Windows Event Viewer to investigate the resulting security events.

I analyzed failed logon Event ID 4625 and correlated the activity with successful logon Event ID 4624. I reviewed the targeted account, failure reason, logon type, source network address, and timestamps to determine what occurred and whether the activity appeared suspicious.

The goal of this project was to practice the basic investigation process a cybersecurity analyst may use when reviewing authentication activity: gather evidence, identify patterns, correlate related events, determine a likely explanation, and recommend next steps.

## Objective

Investigate a series of failed Windows authentication attempts and determine:

- Which account was targeted
- Why the authentication attempts failed
- How the login attempts were performed
- Where the attempts originated
- Whether a successful login followed the failures
- Whether the activity appeared malicious or consistent with normal user behavior

 ## Lab Environment

- Oracle VirtualBox
- Windows 10 Pro Virtual Machine
- Windows Event Viewer
- Windows Security Event Logs
- Local test account: `mfreeman`

## Investigation

### 1. Accessed Windows Security Logs

I opened Windows Event Viewer and navigated to **Windows Logs > Security** to review authentication-related events recorded by the Windows operating system.

![Windows Security Event Log](images/01-security-event-log.png)

### 2. Identified Failed Logon Events

I filtered the Security log for **Event ID 4625**, which represents a failed Windows logon. The filtered results showed multiple failed authentication events for investigation.

![Failed Logon Events](images/02-failed-logon-events.png)

### 3. Analyzed a Failed Logon Event

I opened one of the Event ID 4625 records and reviewed the event details to understand why the authentication attempt failed and how it occurred.

Key findings:

- **Account Name:** `mfreeman`
- **Failure Reason:** Unknown user name or bad password
- **Logon Type:** 2 (Interactive)

### 4. Identified a Pattern of Failed Authentication Attempts

I reviewed the timestamps of the failed authentication events and identified five failed logon attempts within a 49-second period.

The failed attempts occurred at:

- 12:06:30 PM
- 12:06:38 PM
- 12:06:41 PM
- 12:07:09 PM
- 12:07:19 PM

Five failures occurring in a short period created a pattern worth investigating. However, the number of failed attempts alone was not enough to conclude that the activity was malicious.

![Failed Login Timeline](images/04-failed-login-timeline.png)

### 5. Correlated the Failures With a Successful Logon

I filtered the Security log for **Event ID 4624**, which represents a successful Windows logon.

I identified a successful authentication associated with the same test account and reviewed the event details.

Key findings:

- **Account Name:** `mfreeman`
- **Event ID:** 4624
- **Logon Type:** 2 (Interactive)
- **Source Network Address:** `127.0.0.1` (local host)

The matching account, logon type, and local source provided additional context for evaluating the failed authentication activity.

![Successful Logon Account](images/05a-successful-logon-account.png)

![Successful Logon Network Information](images/05b-successful-logon-network.png)

## Analysis

The investigation identified five failed interactive logon attempts against the `mfreeman` account within a 49-second period. Each reviewed event showed Event ID 4625, Logon Type 2, and a local source address of `127.0.0.1`.

I then reviewed successful authentication activity and identified Event ID 4624 associated with the same account, interactive logon type, and local source.

The evidence was more consistent with repeated incorrect password attempts at the local workstation followed by a successful login than with an external authentication attempt. However, the authentication logs alone do not prove who was physically using the workstation.


- **Source Network Address:** `127.0.0.1` (local host)

The Logon Type 2 value indicated an interactive logon attempt, meaning the authentication attempt occurred locally at the Windows computer. The source address `127.0.0.1` also indicated the local host.

![Event 4625 Investigation](images/03-event-4625-investigation.png)

## Conclusion

Based on the available evidence, the activity was assessed as likely benign and consistent with a user entering an incorrect password multiple times before successfully authenticating.

Because this was a controlled lab, I knew the failed attempts were intentionally generated. In a real environment, I would not rely on that assumption and would validate the activity before closing the investigation.

## Recommended Next Steps

In a real-world investigation, I would:

1. Confirm with the user whether they attempted to log in at the identified time.
2. Review additional authentication activity associated with the account.
3. Check for continued or unusual failed login attempts.
4. Investigate other source systems or addresses if remote authentication attempts are present.
5. Escalate the investigation if the user does not recognize the activity or additional suspicious indicators are discovered.

## Skills Demonstrated

- Windows Security Event Log analysis
- Authentication investigation
- Event ID 4625 and 4624 analysis
- Failed and successful logon correlation
- Timeline analysis
- Basic incident investigation
- Evidence-based security analysis
- Security findings and recommendations

Windows Authentication Investigation

Overview

Objective

Lab Environment

Investigation
  1. Accessed Windows Security Logs
  2. Identified Failed Logon Events
  3. Analyzed a Failed Logon Event
  4. Identified a Pattern
  5. Correlated With a Successful Logon

Analysis

Conclusion

Recommended Next Steps

Skills Demonstrated

   
