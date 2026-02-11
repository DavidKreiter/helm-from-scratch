## Helm Lifecycle
We have a chart that contain a tamplates + value that defiened how the application will run
When the user install the release he uses the all tamplate and this defined with the name the user decided, the Helm take the all values from values.yaml file and insert them into the tamplate in order to the Kubctl could run them. The kubctl don't know what is Helm, it will "come" after the helm insert the all values in the tamplate
In addition, the Helm menage the all install/upgrade version and the user can rollback to any version he want
(Chart → Install → Upgrade → History → Rollback)

## Why helm upgrade --install is preferred
Because if the release is new- create the release, if the release exist upgrade him and this is running without we needed to check if there is realese or not

## Explanation of Each Resource
### Deployment
The deployment will run a 1 pod by the ReplicSet (deployment: replicas: 1)
### Service
The service run in port 5678 I use port 8080 for external IP (from the browser http://localhost:8080)
### ConfigMap
Global definition- say "Hello from ConfigMap"
### Secret
Global definition- say "Hello from Secret" with encription
### Job
run job that run pod, say- "Hello from Job"
### CronJob
run Cronjob that run pod, say- "Hello from CronJob" every 1 min
### DaemonSet
Run host ecery node


just a few example of output:

CronJob:
PS C:\Users\kreiter\helm-from-scratch> kubectl get cronjobs
NAME          SCHEDULE      TIMEZONE   SUSPEND   ACTIVE   LAST SCHEDULE   AGE
dev-cronjob   */1 * * * *   <none>     False     0        <none>          11s

PS C:\Users\kreiter\helm-from-scratch> kubectl get jobs
NAME                   STATUS    COMPLETIONS   DURATION   AGE
dev-cronjob-29513285   Running   0/1           82s        82s
dev-cronjob-29513286   Running   0/1           22s        22s
dev-job                Failed    0/1           14m        14m

Please pay attention the dev-job failed due to I killed him after 15 sec in the code

PS C:\Users\kreiter\helm-from-scratch> kubectl get daemonsets
NAME            DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
dev-daemonset   1         1         1       1            1           <none>          75s
PS C:\Users\kreiter\helm-from-scratch> kubectl get pods
NAME                                 READY   STATUS               RESTARTS      AGE
dev-cronjob-29513285-h6w4p           1/1     Running              0             8m49s
dev-cronjob-29513286-7p25l           1/1     Running              0             7m49s
dev-cronjob-29513287-r2rsj           1/1     Running              0             6m49s
dev-cronjob-29513288-f2rzr           1/1     Running              0             5m49s
dev-cronjob-29513289-t54n8           1/1     Running              0             4m49s
dev-cronjob-29513290-bvhss           1/1     Running              0             3m49s
dev-cronjob-29513291-dzkn9           1/1     Running              0             2m49s
dev-cronjob-29513292-4wfkf           1/1     Running              0             109s
dev-cronjob-29513293-7qg5m           1/1     Running              0             49s
dev-daemonset-kwnsv                  1/1     Running              0             87s
dev-deployment-88bc9f5b5-lwdr2       1/1     Running              0             20h
dev-job-6fxq6                        0/1     ContainerCannotRun   0             22m
dev-job-wv22r                        0/1     ContainerCannotRun   0             21m
my-release-my-app-6db96b8ccc-mdjk6   1/1     Running              1 (23h ago)   8d


PS C:\Users\kreiter\helm-from-scratch> kubectl port-forward service/dev-service 8080:5678
Forwarding from 127.0.0.1:8080 -> 5678
Forwarding from [::1]:8080 -> 5678
Handling connection for 8080
Handling connection for 8080