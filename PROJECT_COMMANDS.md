# Project 2 — Azure Monitoring & Alerting: Command Reference

> **Live walkthrough companion** — Commands, KQL queries, Azure Portal actions, validation, troubleshooting, and cleanup for a **standalone** monitoring project. No Azure resources from other projects are required.
>
> **How to use:** Open **Git Bash on Windows** (or Azure Cloud Shell in Bash mode). Run each code block **in order**. The `PORTAL STEP` sections are intentionally manual: they configure the Logic App email connector, its Action Group, and visualizations. **Do not paste this entire Markdown file into a terminal.**

## 0. Requirements and costs

- Azure subscription with permissions for resource groups, VMs, Monitor, and Logic Apps.
- Azure CLI (`az --version`), an authenticated account, and a Microsoft 365/compatible email connector account for notifications.
- An empty, dedicated resource group created below; **nothing from Project 1 is reused**.
- **Charges may apply** for the VM, managed disk, public IP, log ingestion, log alerts, and Logic App runs. Delete the lab when finished.
- The VM has a public IP for straightforward outbound connectivity, **but no inbound SSH rules** are created. Run Command is used for management. This is a lab pattern, not a recommended production network design.

## 1. Log in and set variables

```bash
# Azure CLI authentication (MFA may require a browser)
az login
az account show --query '{Subscription:name,Id:id,Tenant:tenantId}' --output table

# If necessary, change subscriptions:
# az account set --subscription '<YOUR-SUBSCRIPTION-ID>'

# Git Bash on Windows: prevent /subscriptions/... from becoming a Windows path
export MSYS_NO_PATHCONV=1

# Project-specific variables (do not reuse any prior project's resources)
RG='rg-automonitor-project2'
LOCATION='canadacentral'
VNET='vnet-automonitor-p2'
SUBNET='subnet-monitoring'
NSG='nsg-automonitor-p2'
PIP='pip-automonitor-p2'
VM='vm-automonitor-p2'
VM_SIZE='Standard_B2s'
LAW='law-automonitor-p2'
DCR='dcr-automonitor-p2'
LOGIC_APP='la-automonitor-p2'
ACTION_GROUP='ag-automonitor-p2'
```

**Note:** If the `Standard_B2s` size is unavailable in Canada Central, choose an available SKU (for example, `Standard_D2s_v5`, if your subscription has capacity) before creating the VM. A larger SKU may cost more.

## 2. Create the resource group

```bash
az group create \
  --name "$RG" \
  --location "$LOCATION" \
  --tags Project=AutomationMonitoring Environment=Lab

az group show --name "$RG" \
  --query '{Name:name,Location:location}' --output table
```

## 3. Create the network and public IP

```bash
# Dedicated virtual network and subnet
az network vnet create \
  --resource-group "$RG" \
  --location "$LOCATION" \
  --name "$VNET" \
  --address-prefixes 10.20.0.0/16 \
  --subnet-name "$SUBNET" \
  --subnet-prefixes 10.20.1.0/24

# NSG: keep the default denial of unsolicited inbound Internet traffic
az network nsg create \
  --resource-group "$RG" \
  --location "$LOCATION" \
  --name "$NSG"

# Standard static public IP for this isolated VM lab
az network public-ip create \
  --resource-group "$RG" \
  --location "$LOCATION" \
  --name "$PIP" \
  --sku Standard \
  --allocation-method Static

# Verify network resources
az network vnet show -g "$RG" -n "$VNET" \
  --query '{Name:name,Location:location}' --output table
az network nsg show -g "$RG" -n "$NSG" \
  --query '{Name:name,Location:location}' --output table
```

## 4. Create the Log Analytics workspace

```bash
az monitor log-analytics workspace create \
  --resource-group "$RG" \
  --workspace-name "$LAW" \
  --location "$LOCATION" \
  --sku PerGB2018

az monitor log-analytics workspace show \
  --resource-group "$RG" \
  --workspace-name "$LAW" \
  --query '{Name:name,State:provisioningState,Location:location}' \
  --output table

# Resource ID is used to scope log alerts
LAW_ID="$(az monitor log-analytics workspace show \
  -g "$RG" -n "$LAW" --query id --output tsv)"

# Workspace ID (GUID) is used by the Logs query command
WORKSPACE_GUID="$(az monitor log-analytics workspace show \
  -g "$RG" -n "$LAW" --query customerId --output tsv)"
```

**Why:** The workspace stores `Heartbeat`, `Perf`, and `Syslog` records that your KQL queries analyze.

## 5. Create a Linux VM with managed identity

```bash
az vm create \
  --resource-group "$RG" \
  --name "$VM" \
  --location "$LOCATION" \
  --image Ubuntu2204 \
  --size "$VM_SIZE" \
  --admin-username azureuser \
  --generate-ssh-keys \
  --assign-identity \
  --vnet-name "$VNET" \
  --subnet "$SUBNET" \
  --nsg "$NSG" \
  --public-ip-address "$PIP" \
  --os-disk-size-gb 30 \
  --tags Project=AutomationMonitoring Environment=Lab

VM_ID="$(az vm show -g "$RG" -n "$VM" --query id --output tsv)"

az vm show -g "$RG" -n "$VM" --show-details \
  --query '{Name:name,PowerState:powerState,Size:hardwareProfile.vmSize}' \
  --output table

# Verify the VM has a system-assigned managed identity
az vm identity show -g "$RG" -n "$VM" \
  --query '{Type:type,PrincipalId:principalId}' --output jsonc

# Run diagnostics without opening port 22
az vm run-command invoke \
  --resource-group "$RG" \
  --name "$VM" \
  --command-id RunShellScript \
  --scripts 'hostname; uptime; df -h /' \
  --output jsonc
```

**Why:** Managed identity is used by Azure Monitor Agent to authenticate without a stored username/password. The VM is not dependent on an earlier project.

## 6. Install Azure Monitor Agent (AMA)

```bash
az vm extension set \
  --name AzureMonitorLinuxAgent \
  --publisher Microsoft.Azure.Monitor \
  --ids "$VM_ID" \
  --enable-auto-upgrade true

az vm extension list \
  --resource-group "$RG" \
  --vm-name "$VM" \
  --query '[].{Name:name,State:provisioningState}' \
  --output table
```

Expect `AzureMonitorLinuxAgent` to have a succeeded provisioning state. **Installing the agent is not sufficient:** a Data Collection Rule (DCR) must instruct it which performance counters and Syslog facilities to forward.

## 7. PORTAL STEP — Create and associate the DCR

Azure Portal → **Monitor → Data Collection Rules → Create**.

| Setting | Value |
|---|---|
| Name | `dcr-automonitor-p2` |
| Resource group | `rg-automonitor-project2` |
| Region | Canada Central (same as workspace) |
| Platform | Linux |
| Resource | `vm-automonitor-p2` |
| Destination | Azure Monitor Logs → `law-automonitor-p2` |

Under **Collect and deliver**, add these data sources:

1. **Performance counters**, 60-second collection: `\Processor(*)\% Processor Time`, `\Logical Disk(*)\Free Megabytes`, and `\Logical Disk(*)\% Free Space`. Select a **Log Analytics** destination. In the portal, enter counter paths with **single** backslashes as shown.
2. **Linux Syslog**, select facilities **`auth`** and **`authpriv`**, with **Informational** as the minimum log level (includes warnings/errors). Send to the same workspace.

Create the DCR and associate the VM. Confirm the data sources have **Azure Monitor Logs** as their destination, not only Azure Monitor Metrics.

### Verify with Azure CLI

```bash
DCR_ID="$(az monitor data-collection rule show \
  --resource-group "$RG" --name "$DCR" \
  --query id --output tsv)"

echo "DCR resource ID: $DCR_ID"

az monitor data-collection rule association list-by-resource \
  --resource "$VM_ID" --output table
```

If the DCR is *not* associated with the VM, associate it **once**:

```bash
az monitor data-collection rule association create \
  --name 'assoc-automonitor-vm-p2' \
  --rule-id "$DCR_ID" \
  --resource "$VM_ID"
```

Do not run this association command again if the Portal already created an association. Collection and ingestion can take several minutes.

## 8. Verify log ingestion from the CLI

```bash
# Show agent heartbeat data
az monitor log-analytics query \
  --workspace "$WORKSPACE_GUID" \
  --analytics-query 'Heartbeat | where TimeGenerated > ago(30m) | take 10' \
  --output table

# Discover available CPU/disk counters and instances
az monitor log-analytics query \
  --workspace "$WORKSPACE_GUID" \
  --analytics-query 'Perf | where TimeGenerated > ago(1h) | summarize Samples=count() by ObjectName, CounterName, InstanceName' \
  --output table

# Review recent system authentication logs
az monitor log-analytics query \
  --workspace "$WORKSPACE_GUID" \
  --analytics-query 'Syslog | where TimeGenerated > ago(30m) | project TimeGenerated, Computer, Facility, SyslogMessage | take 20' \
  --output table
```

**If results are empty:** inspect the extension, DCR association, selected counters/facilities, network connectivity, and query time range. `Heartbeat` may arrive even when `Perf` or `Syslog` is misconfigured. Use Azure Portal → **Log Analytics workspace → Logs** for further troubleshooting.

## 9. KQL queries (saved separately under `kql/`)

Use the included GitHub query files for Log Analytics and alert rules:

| File | What it checks | Alert behavior |
|---|---|---|
| [`kql/cpu-monitoring.kql`](kql/cpu-monitoring.kql) | Five-minute average CPU above 80% | Returns a row for a violation |
| [`kql/disk-monitoring.kql`](kql/disk-monitoring.kql) | Root filesystem free space below 1,024 MB | Returns a row for a violation |
| [`kql/failed-logins.kql`](kql/failed-logins.kql) | Five or more failed SSH password events in five minutes | Returns a row for a violation |
| [`kql/heartbeat.kql`](kql/heartbeat.kql) | Most recent agent heartbeat | **Diagnostic only; not a missing-heartbeat alert** |

Run any file directly from **Git Bash at the repository root** (after `$WORKSPACE_GUID` is set):

```bash
az monitor log-analytics query \
  --workspace "$WORKSPACE_GUID" \
  --analytics-query "$(cat kql/cpu-monitoring.kql)" \
  --output table
```

If your CPU or disk query does not match data, first run the counter-discovery query in Step 8. For example, verify the Linux disk instance really is `/` before filtering by `InstanceName == '/'`.

## 10. PORTAL STEP — Create the Logic App notification

Azure Portal → **Logic Apps → Create → Consumption (Multi-tenant)**:

- Name: `la-automonitor-p2`
- Resource group: `rg-automonitor-project2`
- Region: Canada Central
- Trigger: **When an HTTP request is received**
- Action: **Office 365 Outlook → Send an email (V2)** (or another supported email connector)

For the request trigger, use **Use sample payload to generate schema** or supply a schema supporting `data.essentials`. A minimal example of the Azure Monitor Common Alert Schema body is:

```json
{
  "data": {
    "essentials": {
      "alertRule": "alert-high-cpu-p2",
      "severity": "Sev2",
      "monitorCondition": "Fired",
      "firedDateTime": "2026-01-01T12:00:00Z",
      "description": "CPU utilization exceeded its threshold"
    }
  }
}
```

The example timestamp is **sample data**, not a real alert. In the email subject, you can use the expression:

```text
concat('Azure Monitor Alert - ', triggerBody()?['data']?['essentials']?['alertRule'])
```

Other email-body expressions:

```text
triggerBody()?['data']?['essentials']?['severity']
triggerBody()?['data']?['essentials']?['monitorCondition']
triggerBody()?['data']?['essentials']?['firedDateTime']
triggerBody()?['data']?['essentials']?['description']
```

Save the workflow. **Never commit its HTTP trigger callback URL or email credentials to GitHub.**

## 11. PORTAL STEP — Create the Action Group

Azure Portal → **Monitor → Alerts → Action groups → Create**.

- Action group: `ag-automonitor-p2`
- Resource group: `rg-automonitor-project2`
- Display name: `AutoMonitor`
- Action type: **Logic App**
- Workflow: `la-automonitor-p2`
- Enable **Common alert schema**

After saving, use the Action Group's **Test** feature. Check **Logic App → Run history** and confirm that the email arrives before moving on to real alert tests.

```bash
# Obtain the Action Group ID after creation
AG_ID="$(az monitor action-group show \
  --resource-group "$RG" \
  --name "$ACTION_GROUP" \
  --query id --output tsv)"

echo "Action Group found: $AG_ID"
```

## 12. Create KQL-based alert rules (Azure CLI)

**Prerequisites:** The DCR is collecting logs; the `kql/` files exist in the repository; and Step 11 has created the Action Group. Run from the **repository root** so `cat kql/...` succeeds.

Azure Monitor's scheduled-query CLI uses a **query placeholder** in `--condition`, mapped to KQL using `--condition-query`. Each query below already filters for violations, so the rule fires when its **table row count is greater than zero**.

```bash
# Pull in the existing project-specific KQL files
CPU_QUERY="$(cat kql/cpu-monitoring.kql)"
LOGIN_QUERY="$(cat kql/failed-logins.kql)"
DISK_QUERY="$(cat kql/disk-monitoring.kql)"

# 12.1 High CPU alert (>80% over five minutes)
az monitor scheduled-query create \
  --resource-group "$RG" \
  --name 'alert-high-cpu-p2' \
  --location "$LOCATION" \
  --scopes "$LAW_ID" \
  --condition "count 'CPUQuery' > 0" \
  --condition-query "CPUQuery=$CPU_QUERY" \
  --evaluation-frequency 5m \
  --window-size 5m \
  --severity 2 \
  --action-groups "$AG_ID" \
  --description 'Average CPU usage exceeds 80 percent'

# 12.2 Failed SSH password alert (>=5 events in 5 minutes)
az monitor scheduled-query create \
  --resource-group "$RG" \
  --name 'alert-failed-logins-p2' \
  --location "$LOCATION" \
  --scopes "$LAW_ID" \
  --condition "count 'LoginQuery' > 0" \
  --condition-query "LoginQuery=$LOGIN_QUERY" \
  --evaluation-frequency 5m \
  --window-size 5m \
  --severity 2 \
  --action-groups "$AG_ID" \
  --description 'At least five failed SSH password attempts in five minutes'

# 12.3 Low disk space alert (<1024 MB on /)
az monitor scheduled-query create \
  --resource-group "$RG" \
  --name 'alert-low-disk-p2' \
  --location "$LOCATION" \
  --scopes "$LAW_ID" \
  --condition "count 'DiskQuery' > 0" \
  --condition-query "DiskQuery=$DISK_QUERY" \
  --evaluation-frequency 5m \
  --window-size 10m \
  --severity 2 \
  --action-groups "$AG_ID" \
  --description 'Root filesystem has less than 1 GiB available'

# Confirm all scheduled log alert rules exist
az monitor scheduled-query list \
  --resource-group "$RG" \
  --query '[].{Name:name,Enabled:enabled,Severity:severity}' \
  --output table
```

**Portal alternative:** Create each rule under **Monitor → Alerts → Create → Alert rule**, with the Log Analytics workspace as scope, **Custom log search**, KQL copied from `kql/`, **Measurement = Table rows**, **Operator = Greater than**, **Threshold = 0**, **Frequency = 5 minutes**, and the Action Group above. **Choose either CLI or Portal creation, not both.**

## 13. Simulate and validate alerts

### A. Generate controlled high CPU usage

```bash
# Install the test utility
az vm run-command invoke \
  -g "$RG" -n "$VM" \
  --command-id RunShellScript \
  --scripts 'sudo apt-get update -qq && sudo apt-get install -y stress-ng' \
  --output jsonc

# Run a temporary high CPU workload on the dedicated LAB VM
az vm run-command invoke \
  -g "$RG" -n "$VM" \
  --command-id RunShellScript \
  --scripts 'stress-ng --cpu 2 --cpu-load 95 --timeout 360s' \
  --output jsonc
```

Check **Log Analytics → Logs** for rising CPU values and **Monitor → Alerts** for a fired alert. The five-minute average must exceed 80% during an evaluation; a short spike may not be sufficient.

### B. Generate synthetic SSH failure logs (no SSH port opened)

```bash
az vm run-command invoke \
  -g "$RG" -n "$VM" \
  --command-id RunShellScript \
  --scripts 'for i in $(seq 1 8); do logger -p authpriv.warning -t sshd "[LAB TEST] Failed password for invalid user testuser from 203.0.113.10 port 2222 ssh2"; sleep 1; done' \
  --output jsonc
```

Check that messages appear in **Log Analytics → Syslog**:

```kusto
Syslog
| where TimeGenerated > ago(15m)
| where SyslogMessage contains "[LAB TEST]"
| project TimeGenerated, Computer, SyslogMessage
| order by TimeGenerated desc
```

If the five-minute alert evaluation misses the short burst due to ingestion delay, temporarily widen the query and evaluation window to 10 minutes, repeat the test, then restore the planned values.

### C. Safely test the disk alert

**Do not intentionally fill the OS disk.** In the Portal, edit the `alert-low-disk-p2` query and temporarily replace:

```kusto
| where CounterValue < 1024
```

with:

```kusto
| where CounterValue < 1000000
```

Save, verify the alert and Logic App notification, then **restore the original `1024` threshold immediately**. This tests rule wiring; it is not evidence of a genuine disk-full condition.

### D. Inspect Logic App execution

Azure Portal → **Logic Apps → la-automonitor-p2 → Run history**. Confirm the HTTP trigger and **Send an email (V2)** action succeeded. Also inspect the actual Azure Monitor alert instance; a Logic App run alone does not prove the monitoring rule fired.

## 14. PORTAL STEP — Create the monitoring Workbook

Azure Portal → **Monitor → Workbooks → New**. Add query tiles using `Perf` CPU, `Perf` disk and `Syslog` failed-login data; choose time charts or bars and save as `wb-automonitor-p2` in the project's resource group.

Save screenshots under `screenshots/` and add a walkthrough video URL to the repository README. Redact private data and callback URLs.

## 15. Final verification commands

```bash
# All project resources (the list may include managed VM subresources)
az resource list --resource-group "$RG" \
  --query '[].{Name:name,Type:type}' --output table

# VM power state
az vm get-instance-view -g "$RG" -n "$VM" \
  --query 'instanceView.statuses[].displayStatus' --output tsv

# Azure Monitor Agent extension
az vm extension list -g "$RG" --vm-name "$VM" \
  --query '[].{Name:name,State:provisioningState}' --output table

# DCR association with VM
az monitor data-collection rule association list-by-resource \
  --resource "$VM_ID" --output table

# Alert rules
az monitor scheduled-query list -g "$RG" \
  --query '[].{Name:name,Enabled:enabled}' --output table
```

### Troubleshooting shortcuts

- **Heartbeat missing:** Check Azure Monitor Agent, managed identity, connectivity, and DCR association.
- **Heartbeat works but Perf is empty:** Check Linux performance-counter data source and Log Analytics destination.
- **Syslog empty:** Check `auth` / `authpriv` collection and the `logger` test.
- **No Logic App run:** Test Action Group independently; verify the rule actually fired and uses the correct Action Group.
- **Logic App ran but no email:** Inspect the Send email action and email connector authentication.
- **SKU unavailable:** Choose a different VM size available in Canada Central and rerun the failed VM-creation command.

## 16. Cleanup — delete this standalone lab

> **DESTRUCTIVE.** This deletes *all* resources inside `rg-automonitor-project2`. Verify the resource group name first and save your screenshots/video/KQL before removing anything.

```bash
# Verify the exact resources to be deleted
printf 'Resource group to delete: %s\n' "$RG"
az resource list --resource-group "$RG" --output table

# Run ONLY when finished with the lab
az group delete --name "$RG" --yes
```

## 17. Commit this command guide to GitHub

From the root of your GitHub repository:

```bash
git add PROJECT_COMMANDS.md
git commit -m 'Document Azure monitoring project commands and execution order'
git push origin main
```

Add a link from your main `README.md`:

```markdown
[Project setup, commands, and validation guide](PROJECT_COMMANDS.md)
```

---

### Official Microsoft references

- [Install Azure Monitor Agent](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-manage)
- [Data collection rules](https://learn.microsoft.com/en-us/azure/azure-monitor/data-collection/data-collection-rule-associations)
- [Performance-counter collection](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection-performance)
- [Azure Monitor scheduled log alerts CLI](https://learn.microsoft.com/en-us/cli/azure/monitor/scheduled-query)
- [Azure Monitor action groups](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)
- [Logic App alert integration](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-logic-apps)

**Lab note:** Commands were checked against Microsoft documentation but have **not been executed against your Azure subscription**. Confirm permissions, service availability, and live query results when you run them.
