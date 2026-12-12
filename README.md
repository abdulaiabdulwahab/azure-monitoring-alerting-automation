# Azure Automated Monitoring & Alerting | Azure Monitor, KQL & Logic Apps


## Project overview

A company cannot rely on engineers checking its servers around the clock. In this project, I built an Azure monitoring and alerting pipeline that collects Linux VM telemetry, analyzes it using Kusto Query Language (KQL), evaluates alert thresholds, and sends an automated email through Azure Logic Apps when an alert is triggered.


## Walkthrough video

**[▶ Watch the project walkthrough] (https://youtu.be/sQKwmIfcic0)**


## Architecture

```text
Azure Linux VM
    |
    v
Azure Monitor Agent (AMA)
    |
    v
Data Collection Rule (DCR)
    |
    v
Log Analytics Workspace
    |
    v
KQL queries + Azure Monitor alert rules
    |
    v
Azure Monitor Action Group
    |
    v
Azure Logic App --> Email notification
```

| Service | Purpose |
| --- | --- |
| Azure Linux VM | Generates operating system, CPU, disk, and authentication telemetry |
| Azure Monitor Agent | Collects guest OS monitoring data |
| Data Collection Rule | Selects performance counters and Syslog facilities for collection |
| Log Analytics | Stores logs and makes them available to KQL queries |
| Azure Monitor Alerts | Evaluates conditions and detects threshold violations |
| Action Group | Routes alert notifications to the Logic App |
| Azure Logic Apps | Sends an automated email notification |
| Azure Monitor Workbook | Visualizes CPU, disk, and authentication events |

## Technologies used

- Microsoft Azure, Azure CLI, and Azure Portal
- Azure Virtual Machines (Ubuntu Linux)
- Azure Monitor Agent and Data Collection Rules
- Azure Log Analytics and Kusto Query Language (KQL)
- Azure Monitor Alerts and Action Groups
- Azure Logic Apps (Consumption)
- Azure Monitor Workbooks

## Project Commands

All commands, configurations, and testing procedures
used in this project are documented here:

📘 [View Project Commands](PROJECT_COMMANDS.md)

## Monitoring scenarios

| Signal | Detection condition | Response |
| --- | --- | --- |
| High CPU | Average CPU usage above 80% over a 5-minute evaluation window | Trigger alert and notify operations |
| Failed SSH authentication | At least 5 failed-password log messages in 5 minutes | Trigger security-related alert and notify operations |
| Low root disk space | Fewer than 1,024 MB available on `/` | Trigger alert and notify operations |

These thresholds were selected for a learning environment; production values should reflect workload baselines and alert-noise requirements.

## Implementation summary

1. **Provision infrastructure:** Created a dedicated Azure resource group, Ubuntu VM, virtual network, subnet, NSG, and Log Analytics workspace.
2. **Enable telemetry:** Associated the VM with a Data Collection Rule and Azure Monitor Agent to collect CPU, root-disk, and Linux authentication events.
3. **Analyze data:** Queried `Heartbeat`, `Perf`, and `Syslog` in Log Analytics using KQL.
4. **Create alerts:** Configured log-search alert rules for CPU pressure, repeated failed SSH logins, and low disk space.
5. **Automate notification:** Connected an Azure Monitor Action Group to a Consumption Logic App that processes the Common Alert Schema and sends an email.
6. **Visualize operations:** Created an Azure Monitor Workbook to display system performance and security-related trends.
7. **Validate the workflow:** Used controlled CPU stress and synthetic Syslog events to test detection. Tested the low-disk rule by temporarily adjusting its threshold rather than filling the OS disk.

## Example KQL queries

**Average CPU utilization**

```kusto
Perf
| where TimeGenerated > ago(5m)
| where ObjectName == "Processor"
| where CounterName == "% Processor Time"
| summarize AvgCPU = avg(CounterValue) by Computer
| where AvgCPU > 80
```

**Failed SSH password attempts**

```kusto
Syslog
| where TimeGenerated > ago(5m)
| where SyslogMessage contains "Failed password"
| summarize FailedAttempts = count() by Computer
| where FailedAttempts >= 5
```

**Low root-disk capacity**

```kusto
Perf
| where TimeGenerated > ago(10m)
| where ObjectName in ("Logical Disk", "LogicalDisk")
| where CounterName == "Free Megabytes"
| where InstanceName == "/"
| summarize arg_max(TimeGenerated, CounterValue) by Computer, InstanceName
| where CounterValue < 1024
| project Computer, InstanceName, FreeMB = CounterValue
```

> Actual counter names and disk-instance values should be verified against records in the `Perf` table before using these queries in another environment.


## Testing and validation

| Test | Evidence captured |
| --- | --- |
| Data ingestion | Heartbeat, Perf, and Syslog results in Log Analytics |
| High CPU | CPU increase in telemetry and fired alert |
| Failed SSH logins | Synthetic, clearly labeled Syslog records and alert |
| Low disk threshold | Alert evaluated against temporarily adjusted test threshold; threshold restored afterward |
| End-to-end notification | Fired alert, successful Logic App run, and delivered email |

**Note:** Replace the screenshots with results from your own deployment. Do not mark any test as successful until its corresponding alert and notification have been verified.

## Troubleshooting and lessons learned

- **No data in Log Analytics:** Verify the Azure Monitor Agent extension, DCR association, data-source destinations, and VM outbound access.
- **No CPU or disk metrics:** Inspect available `ObjectName`, `CounterName`, and `InstanceName` values in the `Perf` table.
- **Failed-login query returns no data:** Verify that the DCR collects the relevant `auth`/`authpriv` Syslog facilities and that the messages reached the `Syslog` table.
- **Alert does not fire:** Confirm that data falls inside the query/evaluation windows and actually exceeds the configured threshold.
- **Logic App shows no runs:** Test the Action Group, then inspect the alert rule's action association.
- **No notification email:** Review the Logic App run history and the email connector's authentication and action outputs.

## Business value

This solution reduces the need for repetitive manual health checks by continuously evaluating operational signals and notifying engineers when configured conditions are met. It demonstrates an end-to-end approach to **monitoring, alerting, and incident notification** using managed Azure services.

## Repository structure

```text
azure-automated-monitoring-project/
├── README.md
├── media/
│   └── azure-monitoring-walkthrough.mp4
├── screenshots/
│   ├── 01-azure-resources.png
│   ├── 02-log-analytics-kql.png
│   ├── 03-alert-rules.png
│   ├── 04-logic-app-workflow.png
│   └── 05-alert-email.png
└── kql/
    ├── cpu-monitoring.kql
    ├── failed-ssh-logins.kql
    └── disk-capacity.kql
```

*The files and media shown above are the proposed repository layout. Add the corresponding assets before publishing.*

## Security and cleanup

- No SSH inbound rule was opened for the monitoring VM; testing used Azure VM Run Command.
- Avoid publishing credentials, email addresses, subscription IDs, or Logic App trigger callback URLs in screenshots or source files.
- After completing the demonstration, remove the lab resource group to avoid continued Azure charges:

```bash
az group delete --name rg-automonitor-project2 --yes
```

**Project focus:** Azure Cloud Operations | Monitoring & Observability | KQL | Automation | Incident Response


[def]: PROJECT_COMMANDS.md