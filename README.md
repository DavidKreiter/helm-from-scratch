# Helm From Scratch

## Overview
Helm chart that deploys multiple Kubernetes workloads using a single chart.

## Resources
Deployment – This resource manages the desired state of the application. It creates and maintains Pods through a ReplicaSet and ensures that the defined number of replicas are always running. If a Pod crashes, the ReplicaSet recreates it automatically.

Service – This resource provides stable access to the Pods. Since Pods have dynamic IP addresses, the Service gives a fixed internal endpoint and can also perform load balancing between multiple Pods.

ConfigMap – This resource stores non-sensitive configuration data outside of the container image. It allows separating configuration from the application code, so values can be changed without rebuilding the image.

Secret – This resource stores sensitive data such as API keys or passwords separately from the application code. It is similar to a ConfigMap but intended for confidential information.

Job – A Job is used to run a task once. It creates a Pod that runs a specific task and is expected to finish. Unlike a Deployment, it does not keep the application running continuously. In our case, the Job was configured to run temporarily and then stop, and once it finished (or failed), it did not automatically recreate itself.

CronJob – A CronJob is similar to a Job but runs on a defined schedule. It creates Jobs automatically at the specified time interval. In our case, it was configured to create a new Job every minute.

DaemonSet – A DaemonSet ensures that a copy of a Pod runs on every Node in the cluster. Since we are using Minikube with a single Node, one Pod is created, but in a multi-node cluster, one Pod would run on each Node.

## Commands Used
- helm template - check the templates that exis in this chart (you can verify this before created the release)
- helm upgrade --install- if the release is new- create the release, if the release exist upgrade him
- helm history - give me the all releases version
- helm rollback - rollback to other release version
- kubectl get- get what you want (job, pod etc)

## Verification Steps
1. helm upgrade --install dev ./charts/myapp
2. kubectl get all- get the resorces in this namespace
3. kubectl get cronjobs - get the cronjobs that exist in this release
4. kubectl get daemonsets - get the daemonSets that exist in this release
