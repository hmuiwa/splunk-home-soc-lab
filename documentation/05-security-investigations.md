# 05 – Security Investigations

## 1. Introduction

After configuring Splunk Enterprise and connecting the Windows machine, the next step is to investigate the collected security events.

This chapter demonstrates how Splunk can be used to analyse Windows Event Logs, identify suspicious authentication activity, monitor privileged accounts and investigate potential security incidents.

The investigations use Splunk Search Processing Language (SPL) and Windows Security Event IDs.

## 2. Objectives

The objectives of this stage are to:

- Search and analyse Windows Security Event Logs.
- Identify successful and failed login attempts.
- Investigate repeated authentication failures.
- Monitor privileged account activity.
- Identify unusual authentication patterns.
- Practise basic SOC investigation and reporting.

## 3. Understanding Important Windows Event IDs

Windows records security-related activities using Event IDs.

The following events are useful when investigating authentication and account activity.

| Event ID | Description | Security relevance |
|---|---|---|
| 4624 | Successful logon | Identifies successful authentication |
| 4625 | Failed logon | May indicate incorrect credentials or brute-force attempts |
| 4634 | Account logged off | Shows the end of a logon session |
| 4648 | Logon using explicit credentials | May indicate use of alternate credentials |
| 4672 | Special privileges assigned | Helps identify privileged logon sessions |
| 4720 | User account created | May indicate unauthorised account creation |
| 4722 | User account enabled | Helps monitor account changes |
| 4725 | User account disabled | Tracks account disablement |
| 4726 | User account deleted | Tracks account removal |
| 4732 | Member added to security-enabled local group | May indicate privilege changes |

## 4. Investigation 1: Identify Failed Login Attempts

Failed login attempts can indicate incorrect passwords, account misuse or possible brute-force activity.

Run the following SPL query:

```spl
index=windows_security EventCode=4625
| table _time host TargetUserName IpAddress WorkstationName EventCode
| sort - _time
```

### What to investigate

- Which account experienced the failed login?
- When did the attempt occur?
- What source IP address was involved?
- Were there repeated failures?
- Was the activity expected?

A large number of failed login attempts against one account may require further investigation.

## 5. Investigation 2: Identify Successful Logins

Successful logins help establish normal authentication activity and can be compared with suspicious events.

Run:

```spl
index=windows_security EventCode=4624
| table _time host TargetUserName LogonType IpAddress WorkstationName
| sort - _time
```

### Important logon types

| Logon Type | Meaning |
|---|---|
| 2 | Interactive logon |
| 3 | Network logon |
| 4 | Batch logon |
| 5 | Service logon |
| 7 | Unlock workstation |
| 10 | Remote interactive logon |

Investigate successful logins that occur after repeated failed attempts or originate from unexpected locations.

## 6. Investigation 3: Detect Repeated Failed Logins

Repeated authentication failures may indicate password guessing or brute-force activity.

Run:

```spl
index=windows_security EventCode=4625
| stats count by TargetUserName IpAddress
| sort - count
```

This query groups failed login attempts by username and source IP address.

To focus on accounts with at least five failures:

```spl
index=windows_security EventCode=4625
| stats count by TargetUserName IpAddress
| where count >= 5
| sort - count
```

### Investigation questions

- Which account received the most failed login attempts?
- Did multiple accounts experience failures from one IP address?
- Were the attempts followed by a successful login?
- Is the source IP address expected?

A threshold of five is a practice rule for this lab, not proof of malicious activity.

## 7. Investigation 4: Monitor Privileged Logons

Windows Event ID 4672 records special privileges assigned to a new logon session.

Run:

```spl
index=windows_security EventCode=4672
| table _time host SubjectUserName SubjectDomainName PrivilegeList
| sort - _time
```

### What to investigate

- Which user received special privileges?
- Was the account expected to have administrative privileges?
- Did the event occur at an unusual time?
- Is the activity associated with a legitimate administrator?

Not every 4672 event is suspicious. Administrators and some system accounts may generate these events during normal operation.

## 8. Investigation 5: Monitor User Account Creation

Unexpected account creation may indicate unauthorised access or persistence.

Run:

```spl
index=windows_security EventCode=4720
| table _time host SubjectUserName TargetUserName
| sort - _time
```

This query identifies account creation events and shows which account performed the action.

Investigate unfamiliar accounts and verify whether the creation was authorised.

## 9. Investigation 6: Identify Explicit Credential Usage

Event ID 4648 records an attempt to log on using explicit credentials.

Run:

```spl
index=windows_security EventCode=4648
| table _time host SubjectUserName TargetUserName TargetServerName
| sort - _time
```

This event may occur during legitimate administrative activity. Review the user, target account and destination system to determine whether the activity is expected.

## 10. Investigation 7: Compare Failed and Successful Logins

Comparing failed and successful authentication events can help identify suspicious login patterns.

Run:

```spl
index=windows_security EventCode IN (4624,4625)
| stats count by EventCode TargetUserName IpAddress
| sort - count
```

This query groups authentication events by event type, username and source IP address.

For a more focused investigation, examine the detailed events around any suspicious authentication activity.

## 11. Investigation 8: Create a Basic Authentication Summary

The following query provides an overview of successful and failed authentication events.

```spl
index=windows_security EventCode IN (4624,4625)
| eval Authentication=if(EventCode=4624,"Successful Login","Failed Login")
| stats count by Authentication
```

The resulting summary can help an analyst understand the authentication activity recorded during the selected search period.

## 12. Basic SOC Investigation Workflow

A SOC analyst should follow a structured approach when investigating suspicious events.

1. **Detection:** Identify unusual activity through searches or alerts.
2. **Triage:** Determine the affected account, host, time and source IP.
3. **Investigation:** Examine related events and authentication history.
4. **Validation:** Determine whether the activity is legitimate or suspicious.
5. **Documentation:** Record the evidence, findings and investigation timeline.
6. **Escalation:** Report confirmed or unresolved suspicious activity according to the organisation's procedures.

## 13. Sample Investigation Report

### Incident Title
Repeated Failed Windows Login Attempts

### Objective
To investigate repeated failed authentication attempts recorded in Windows Security Event Logs.

### Data Source
Windows Security Event Logs collected through Splunk Universal Forwarder.

### Event ID
4625 – An account failed to log on.

### Investigation Query

```spl
index=windows_security EventCode=4625
| stats count by TargetUserName IpAddress
| sort - count
```

### Findings
Record the actual usernames, source IP addresses, timestamps and number of failed attempts returned by the query.

### Conclusion
Based on the collected evidence, determine whether the failed authentication attempts represent normal user activity, configuration errors or potentially suspicious behaviour.

### Recommended Actions

- Verify the affected user accounts.
- Investigate unfamiliar source IP addresses.
- Review related successful login events.
- Escalate suspicious activity for further investigation.
- Apply appropriate account security measures where necessary.


## 15. Conclusion

This stage demonstrates how Splunk can be used to investigate Windows security events and identify potentially suspicious authentication and account activity.

By analysing Event IDs, writing SPL queries and documenting findings, the lab provides practical experience with SIEM operations and fundamental SOC Analyst investigation techniques.