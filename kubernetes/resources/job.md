# Job and CronJob

[Back to Kubernetes resources](README.md)

A Job runs until the work is done. A CronJob starts Jobs on a schedule. Short name: `cj`.

## Example

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: backup
spec:
  schedule: "0 2 * * *"
  timeZone: Etc/UTC
  concurrencyPolicy: Forbid
  startingDeadlineSeconds: 600
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 3600
      ttlSecondsAfterFinished: 86400
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: backup
              image: registry.example.com/backup:1.2.0
```

## Settings

| Setting | Does |
|---|---|
| `backoffLimit` | Tries before it gives up. The default is 6 |
| `activeDeadlineSeconds` | Stops a job that hangs |
| `ttlSecondsAfterFinished` | Deletes finished jobs by itself |
| `concurrencyPolicy: Forbid` | Does not start while the last one still runs |
| `startingDeadlineSeconds` | How late it may start. After 100 missed starts without this, the CronJob **stops for good** |
| `timeZone` | Without it, the schedule uses the time zone of the control plane |
| `completions`, `parallelism` | Several pods for one job |

## Commands

| Command | Use |
|---|---|
| `kubectl create job --from=cronjob/backup backup-now` | Run it now |
| `kubectl patch cronjob backup -p '{"spec":{"suspend":true}}'` | Pause it |
| `kubectl get jobs --sort-by=.status.startTime` | History |
| `kubectl wait --for=condition=complete job/migrate --timeout=10m` | Wait in a pipeline |
| `kubectl logs job/migrate` | The log |

## Write jobs that can run twice

A Job runs **at least** once, not exactly once. After a node failure it may run again, so a second run must do no harm.

Alert when a CronJob has **not** succeeded for a day. A job that never starts gives no error.
