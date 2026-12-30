# Azure Monitor and KQL

[Back to Azure](README.md)

| Source | Tells you |
|---|---|
| Metrics | Numbers: CPU, requests |
| Log Analytics | Logs, searched with KQL |
| Application Insights | Requests, errors, slow calls, traces |
| **Activity log** | Who changed what in Azure. 90 days |
| Entra sign-in and audit logs | Who signed in, from where |

**Resources send no logs by themselves.** You must add diagnostic settings. Do it with Azure Policy, so that nobody forgets.

```bash
az monitor diagnostic-settings create --name to-law --resource RESOURCE_ID --workspace LAW_ID \
  --logs '[{"categoryGroup":"audit","enabled":true}]'
az monitor activity-log list -g RG --offset 24h \
  --query "[].{time:eventTimestamp, who:caller, what:operationName.localizedValue, state:status.value}" -o table
```

Send the activity log and the Entra logs to Log Analytics as well. Otherwise they are gone after some weeks.

## KQL

```kusto
AppRequests
| where TimeGenerated > ago(1h)
| where Success == false
| summarize errors = count() by Name, ResultCode, bin(TimeGenerated, 5m)
| order by errors desc
```

| Part | Does |
|---|---|
| `where` | Filter. Time first, it is much faster |
| `project` | Choose columns |
| `extend` | New column |
| `summarize ... by` | Count, average, percentile |
| `join` | Combine tables |
| `top 10 by X` | The highest |
| `has` | Finds a whole word, faster than `contains` |

Which outside call is slow?

```kusto
AppDependencies
| where TimeGenerated > ago(1h)
| summarize calls = count(), p95 = percentile(DurationMs, 95) by Target, Name
| order by p95 desc
```

Who deleted something?

```kusto
AzureActivity
| where TimeGenerated > ago(7d)
| where OperationNameValue endswith "/DELETE" and ActivityStatusValue == "Success"
| project TimeGenerated, Caller, CallerIpAddress, OperationNameValue, ResourceGroup
```

Who got new rights?

```kusto
AzureActivity
| where OperationNameValue =~ "Microsoft.Authorization/roleAssignments/write"
| where ActivityStatusValue == "Success"
| project TimeGenerated, Caller, CallerIpAddress, ResourceGroup, Properties
```

Sign-ins that fail for many accounts from one address (password spraying):

```kusto
SigninLogs
| where TimeGenerated > ago(1d) and ResultType in ("50126", "50053")
| summarize users = dcount(UserPrincipalName), tries = count() by IPAddress
| where users > 10
| order by users desc
```

## Alerts

```bash
az monitor action-group create -g RG -n oncall --action email ops ops@example.com
az monitor metrics alert create -g RG -n slow-app --scopes APP_ID \
  --condition "avg HttpResponseTime > 2" --window-size 5m --evaluation-frequency 1m --action oncall
```

An alert without an action group reaches nobody.

| Alert on | Why |
|---|---|
| Role assignment, policy deleted, lock deleted | More rights, less protection |
| Diagnostic setting deleted | Someone hides tracks |
| NSG rule changed | Opened |
| Key Vault: many reads | Secrets taken |
| Emergency account used | Should never happen |
| Resource health, service health | Is it Azure or you? |

Logs cost money by GB. Use the cheaper "Basic" plan for noisy tables, and set a daily cap on test workspaces only. A cap on production makes you blind during an attack.
