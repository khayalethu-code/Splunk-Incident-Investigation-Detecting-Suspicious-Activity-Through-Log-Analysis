# Splunk-Incident-Investigation-Detecting-Suspicious-Activity-Through-Log-Analysis

## 1. Introduction

A Security Information and Event Management (SIEM) platform is essential in a Security Operations Center (SOC) for detecting, analyzing, and responding to threats. In this project, Splunk Enterprise is used to investigate suspicious activity from system and network logs. The investigation focuses on identifying failed authentication attempts, unusual IP behavior, suspicious process execution, and potential Indicators of Compromise (IOCs).

* This project demonstrates practical SOC analyst workflows such as log analysis, event correlation, threat hunting, and incident documentation.

## 2. Executive Summary

This investigation used Splunk Enterprise to analyze log data for suspicious events and identify indicators of malicious activity. By using SPL queries and correlating log events, anomalies such as repeated failed logins, suspicious IP addresses, unusual process execution, and abnormal user behavior were investigated. The project highlights how SIEM tools improve visibility, accelerate threat detection, and support incident response.

## 3. Objectives

1. Investigate suspicious events using Splunk
2. Identify malicious or unusual IP activity
3. Detect repeated failed login attempts
4. Search for suspicious process execution
5. Perform threat hunting using SPL
6. Correlate events across multiple logs
7. Document findings
8. Simulate SOC investigation workflow

## 4. Tools Used

* Splunk Enterprise → SIEM log analysis
* Windows 10 / Ubuntu VM → test environment
* Sysmon → endpoint visibility
* PowerShell → generate test events
* Windows Event Viewer → compare raw logs
* Kali Linux (optional) → simulate suspicious activity
* VirtualBox / VMware → lab environment
  
## 5. Skills Learned

* SIEM Monitoring
* Splunk Querying (SPL)
* Threat Hunting
* IOC Detection
* Log Correlation
* Incident Investigation
* Authentication Monitoring
* Endpoint Security Analysis
* Suspicious Process Detection
* Blue Team Workflow
* SOC Investigation Documentation
