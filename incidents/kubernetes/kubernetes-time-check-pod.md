# Kubernetes Time Check Pod Deployment

## Overview

The DevOps team required a **time-check pod** in the `testns` namespace to log timestamps periodically for testing and monitoring purposes. The pod uses a **ConfigMap-driven environment variable** to control the logging frequency.

---

# Environment

| Component      | Value                              |
| -------------- | ---------------------------------- |
| Namespace      | `testns`                         |
| Pod Name       | `time-check`                       |
| Container Name | `time-check`                       |
| Image          | `busybox:latest`                   |
| ConfigMap      | `time-config`                      |
| Log Location   | `/opt/itadmin/time/time-check.log` |

---

# Step 1: Create Namespace

```bash
kubectl create namespace testns
```

Verify:

```bash
kubectl get namespaces
```

---

# Step 2: Create ConfigMap

Create a ConfigMap named **time-config** with key `TIME_FREQ`.

```bash
kubectl create configmap time-config \
--from-literal=TIME_FREQ=12 \
-n testns
```

Verify:

```bash
kubectl get configmap -n testns
```

---

# Step 3: Create Pod Manifest

Create a file:

```bash
vi time-check-pod.yaml
```

Add the following configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: time-check
  namespace: testns
spec:
  containers:
  - name: time-check
    image: busybox:latest
    command:
      - /bin/sh
      - -c
      - while true; do date >> /opt/itadmin/time/time-check.log; sleep $TIME_FREQ; done
    env:
      - name: TIME_FREQ
        valueFrom:
          configMapKeyRef:
            name: time-config
            key: TIME_FREQ
    volumeMounts:
      - name: log-volume
        mountPath: /opt/itadmin/time
  volumes:
    - name: log-volume
      emptyDir: {}
```

---

# Step 4: Deploy the Pod

```bash
kubectl apply -f time-check-pod.yaml
```

---

# Step 5: Verify Pod Status

```bash
kubectl get pods -n testns
```

Expected output:

```
NAME         READY   STATUS    RESTARTS   AGE
time-check   1/1     Running   0          <time>
```

---

# Step 6: Verify Log Output

Check the generated log file inside the container:

```bash
kubectl exec -n testns time-check -- cat /opt/itadmin/time/time-check.log
```

Example output:

```
Fri Mar 06 09:10:01 UTC 2026
Fri Mar 06 09:10:13 UTC 2026
Fri Mar 06 09:10:25 UTC 2026
```

The timestamps are logged every **12 seconds**, controlled by the `TIME_FREQ` value from the ConfigMap.

---

# Architecture Summary

```
ConfigMap (TIME_FREQ=12)
        │
        ▼
Pod: time-check
        │
        ▼
Container: busybox
        │
        ▼
Command Loop
while true
  date >> log
  sleep TIME_FREQ
        │
        ▼
Volume Mount
/opt/itadmin/time
        │
        ▼
time-check.log
```

---

# Key Kubernetes Concepts Used

* Namespace Isolation
* ConfigMaps for Configuration Management
* Environment Variables from ConfigMap
* Volumes (`emptyDir`)
* Pod Command Execution
* Container Logging

---

# Result

The **time-check pod** successfully logs timestamps to `/opt/itadmin/time/time-check.log` every **12 seconds**, using configuration sourced from a Kubernetes ConfigMap.

Status: **Completed**
