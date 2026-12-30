# Orchestration

## Overview

In the Docker part you ran containers on a single machine. This part covers Kubernetes (K8s for short), which runs them across many: how it works internally, how to run different kinds of apps on it, and how to investigate when something goes wrong.

## Goals

- Understand what problems an orchestrator solves, and when you don't need one.
- Understand the declarative model, and which components of a cluster make it work.
- Know the main workload types and which kind of app each one fits.
- Understand how traffic, configuration, and storage reach a Pod.
- Understand how Pods are placed on nodes, and how they scale.
- Know how to investigate a Pod that isn't working.
- Understand who can do what in a cluster, and what a Pod is allowed to do on its node.
- Understand how Kubernetes is extended, and what OpenShift adds to it.

## Outcome

The questions build on each other, so go through them in order.

### Why Orchestration

1. You run an app with Docker Compose on one server. What do you have to do by hand when the server dies, when traffic triples, and when a new version ships? Which of these does a container orchestrator take over, and when would Compose or a managed PaaS still be the better choice?

### Running an App

1. What is a Pod? Why does Kubernetes run Pods instead of running containers directly?
2. If you create a Pod on its own and its node dies, what happens to the Pod? What does a Deployment change about that?
    - What is a ReplicaSet, and where does it sit between the Deployment and the Pods? How do labels and selectors tell each of them which Pods are theirs?
3. What is the difference between a declarative and an imperative API, and which one is Kubernetes? What is a controller, and how does its reconciliation loop get the cluster to match what you asked for?
    - You delete a field from your manifest and run `kubectl apply` again. How does `kubectl` know that the field used to be there? What is an annotation, how is it different from a label, and what else do tools use annotations for?
4. You change the image of a Deployment. What happens to the old Pods and the new ones, step by step? How do you go back if the new version is bad?

### Inside the Cluster

1. The controllers from the previous section have to run somewhere. What is the control plane, and what are the API server, etcd, the Scheduler, and the Controller Manager each responsible for? Which of them reads and writes etcd directly, and why does that matter? What is a worker node, and what runs on every one of them?
2. Walk through what happens between running `kubectl apply -f deployment.yaml` and a container actually starting on a node. Which components take part, and in what order?
    - Now the control plane becomes unavailable. What happens to the apps that are already running, and what stops working?
3. Someone has to install and operate all of these components. What is OpenShift, and how does it relate to upstream Kubernetes? What does a cloud provider's managed offering (EKS, GKE, AKS) take over for you, and what do you give up? Ask your mentor why we don't use one.

### Reaching the App

1. What happens to a Pod's IP address when the Pod is replaced? What is a Service, and how does it know which Pods to send traffic to?
    - Which types of Service are there, and when would you use each?
2. How does a Pod turn the name of a Service, like `my-service`, into an address? Which component answers that DNS query, and what happens to the cluster if it goes down?
3. How does a request from a user outside the cluster reach your app? What is an Ingress, how does it work together with a Service, and what does it need in the cluster in order to work? What is the Gateway API, which limitations of Ingress was it designed to address, and which Kubernetes SIG maintains it?
    - What is an OpenShift Route, and how does it compare to those two? What happens on OpenShift when you create an Ingress object?
4. In Chapter 2 you learned about gRPC. Walk through how code running outside the cluster makes a gRPC call to a Pod inside it.
    - What does gRPC need from everything between the client and the Pod? The cluster you'll practice on runs OpenShift 4.16, and its Routes don't support HTTP/2. What does that mean for gRPC? What other ways are there to get OTLP from outside the cluster to a Collector inside it, and what are the trade-offs?
    - How does a Service spread gRPC requests between Pods inside the cluster, and why is the result different from short-lived HTTP/1.1 connections? What other disadvantages does gRPC have for internal communication?

### Configuring the App

1. The same image has to run in dev and in production with different settings. What is a ConfigMap, how can its values reach a container, and what happens to a running Pod when you change it?
    - What is the Downward API, and what can a container learn from it that you couldn't write in a ConfigMap ahead of time?
2. What is a Secret, and how is it different from a ConfigMap? How is it stored, is it encrypted, and who can read it? What are the risks of putting a password in the image instead?

### Beyond Stateless Apps

1. What happens to the files a container wrote when its Pod is replaced? What are a PersistentVolume, a PersistentVolumeClaim, and a StorageClass, and who creates each one?
    - What are access modes? Based on the storage types from Chapter 0, which kind of storage can Pods on several nodes write to at the same time, and why?
2. What would go wrong if you ran a replicated database, like the ClickHouse cluster from Chapter 3, as a Deployment? What does a StatefulSet do differently? What is a headless Service, and why does a StatefulSet need one?
3. Not every app is supposed to run forever. What are a Job and a CronJob, and how does Kubernetes know that a Job's Pod completed rather than crashed? (Hint: think back to how Linux processes end.)
4. What are a DaemonSet, an init container, and a sidecar container? Give a use case for each. Which of them would you use to run an OpenTelemetry Collector close to your apps, and what are the trade-offs?

### Sharing the Nodes

1. What is the difference between a container's resource request and its limit? Which one does the Scheduler look at, and which one is enforced while the container runs? What happens when a container goes over its memory limit, and why is that different from going over its CPU limit?
2. Several teams run their apps on the same nodes. What is a Namespace, and what does it separate? How does it change the name you use to reach a Service? How does a ResourceQuota limit a team, and what does it have to do with requests and limits?
3. What is an Infra Node in OpenShift, and what is meant to run on it? What do taints, tolerations, node affinity, and `nodeSelector` each do, and which of them would you need so that monitoring workloads run only on the Infra Nodes and nothing else does?
4. Traffic to your app grows. Walk through what the Horizontal Pod Autoscaler (HPA) does, from the moment CPU usage goes up until new Pods are serving traffic. Where does it get its numbers from, and how does it decide how many Pods to run? What happens if there's no room left on the nodes?
    - What is KEDA, and which scaling needs is it built for? What does it add on top of the HPA, and how do the two work together?

### When Something Goes Wrong

1. What are liveness, readiness, and startup probes? What does Kubernetes do when each one fails, and what happens if you mix them up? How do they affect the rolling update and the Service you learned about above?
2. A Pod is `Pending`, in `ImagePullBackOff`, in `CrashLoopBackOff`, or was `OOMKilled`. What does each of these tell you, and what would you look at first? What are Events, when are they more useful than logs, and how long are they kept?
    - How do you see the logs of a container's previous run, after it crashed and restarted?
    - The image has no shell and no debugging tools. How can you still investigate the running container?

### Access Control

1. What is the difference between authentication and authorization in the Kubernetes API? How does the API server know who you are, and is there a "User" object? What is a ServiceAccount, and where does a Pod get its credentials from?
2. Once the API server knows who is asking, how does it decide what they may do? What are a Role, a ClusterRole, a RoleBinding, and a ClusterRoleBinding, and how do you give a Pod permission to list the Pods in its namespace? What happens when you bind a ClusterRole using a RoleBinding?
3. What is in a kubeconfig file, and what is a context? What is the danger of having several clusters in one file, and how do you avoid running a command against the wrong cluster?

### Pod Security

1. RBAC controls what a Pod can do in the Kubernetes API, but not what its containers can do on the node. In the Docker part you learned about the risks of running as root. What can you restrict with a Pod's `securityContext`, and what do `runAsNonRoot`, `readOnlyRootFilesystem`, and dropping Linux capabilities each protect against?
2. A `securityContext` is written by whoever writes the manifest. How can a cluster enforce a minimum? What is Pod Security Admission, which levels can it enforce, and how is it turned on for a namespace?
3. What are OpenShift's Security Context Constraints (SCCs), and how do they differ from Pod Security Admission? How does OpenShift decide which SCC a Pod gets, and what do ServiceAccounts and RBAC have to do with it? What does the default SCC prevent a Pod from doing that upstream Kubernetes allows, and why might an image that runs fine on upstream Kubernetes fail on OpenShift?

### Extending Kubernetes

1. What is a Custom Resource Definition (CRD)? If you create a CRD and a resource of that new type, what happens in the cluster? What is an operator, what part does its controller play, and what does the OpenTelemetry Operator manage?
2. The OpenTelemetry Operator can add auto-instrumentation (from Chapter 2) to your Pods without you editing their manifests. How do you tell it which Pods to instrument? What does it change in the Pod, and at which point between `kubectl apply` and etcd does that happen? What are admission webhooks, how do the different kinds compare, and which kind makes this possible?
3. What are owner references, and how does garbage collection use them? Trace the owners from a Pod up to its Deployment: what happens to each of them when you delete the Deployment, and how does an orphan deletion change that?
    - How does an operator use owner references on the objects it creates? What happens to those objects when you delete the custom resource, and when you delete or edit one of them by hand?
    - What is a finalizer, and why do operators use them? Why can a namespace get stuck in `Terminating`, and what is the risk of removing its finalizers by force?

### Links

<details>
<summary><strong>Curated reading, grouped by topic (click to expand)</strong></summary>

**Intro**

- <https://kubernetes.io/docs/concepts/overview/>
- <https://www.baeldung.com/ops/kubernetes-series>
- [Kubernetes Crash Course (video)](https://www.youtube.com/watch?v=X48VuDVv0do)

**Running an App**

- <https://kubernetes.io/docs/concepts/workloads/pods/>
- <https://kubernetes.io/docs/concepts/workloads/controllers/deployment/>
- <https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/>
- <https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/>
- <https://kubernetes.io/docs/concepts/architecture/controller/>
- <https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/>

**Inside the Cluster**

- <https://kubernetes.io/docs/concepts/overview/components/>
- <https://kubernetes.io/docs/concepts/architecture/>
- <https://www.redhat.com/en/technologies/cloud-computing/openshift>
- [Kubernetes architecture (video)](https://www.youtube.com/watch?v=T4Z7visMM4E)
- [Kubernetes components (video)](https://www.youtube.com/watch?v=xj_GjnD4uyI)

**Reaching the App**

- <https://kubernetes.io/docs/concepts/services-networking/service/>
- <https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/>
- <https://kubernetes.io/docs/concepts/services-networking/ingress/>
- <https://kubernetes.io/docs/concepts/services-networking/gateway/>
- <https://gateway-api.sigs.k8s.io/>
- [HTTP/2 on OpenShift 4.16 Ingress Controllers](https://docs.okd.io/4.16/networking/networking_operators/ingress-operator.html#nw-http2-haproxy_configuring-ingress)
- <https://kubernetes.io/blog/2018/11/07/grpc-load-balancing-on-kubernetes-without-tears/>

**Configuring the App**

- <https://kubernetes.io/docs/concepts/configuration/configmap/>
- <https://kubernetes.io/docs/concepts/workloads/pods/downward-api/>
- <https://kubernetes.io/docs/concepts/configuration/secret/>
- <https://kubernetes.io/docs/concepts/security/secrets-good-practices/>

**Beyond Stateless Apps**

- <https://kubernetes.io/docs/concepts/storage/persistent-volumes/>
- <https://kubernetes.io/docs/concepts/storage/storage-classes/>
- <https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/>
- <https://kubernetes.io/docs/concepts/workloads/controllers/job/>
- <https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/>
- <https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/>
- <https://kubernetes.io/docs/concepts/workloads/pods/init-containers/>
- <https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/>

**Sharing the Nodes**

- <https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/>
- <https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/>
- <https://kubernetes.io/docs/concepts/policy/resource-quotas/>
- <https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/>
- <https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/>
- <https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/>
- <https://keda.sh/docs/latest/concepts/>
- <https://keda.sh/docs/latest/concepts/scaling-deployments/>

**When Something Goes Wrong**

- <https://kubernetes.io/docs/concepts/workloads/pods/probes/>
- <https://kubernetes.io/docs/tasks/debug/debug-application/debug-pods/>
- <https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/>

**Access Control**

- <https://kubernetes.io/docs/concepts/security/controlling-access/>
- <https://kubernetes.io/docs/concepts/security/service-accounts/>
- <https://kubernetes.io/docs/reference/access-authn-authz/rbac/>
- <https://kubernetes.io/docs/concepts/security/rbac-good-practices/>
- <https://kubernetes.io/docs/concepts/configuration/organize-cluster-access-kubeconfig/>

**Pod Security**

- <https://kubernetes.io/docs/tasks/configure-pod-container/security-context/>
- <https://kubernetes.io/docs/concepts/security/pod-security-standards/>
- <https://kubernetes.io/docs/concepts/security/pod-security-admission/>
- <https://docs.redhat.com/en/documentation/openshift_container_platform/4.20/html/authentication_and_authorization/managing-pod-security-policies>

**Extending Kubernetes**

- <https://kubernetes.io/docs/concepts/extend-kubernetes/operator/>
- <https://opentelemetry.io/docs/platforms/kubernetes/operator/>
- <https://kubernetes.io/docs/reference/access-authn-authz/extensible-admission-controllers/>
- <https://kubernetes.io/docs/concepts/overview/working-with-objects/owners-dependents/>
- <https://kubernetes.io/docs/concepts/architecture/garbage-collection/>
- <https://kubernetes.io/docs/concepts/overview/working-with-objects/finalizers/>

</details>
