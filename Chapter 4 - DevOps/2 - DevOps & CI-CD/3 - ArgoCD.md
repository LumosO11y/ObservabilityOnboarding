# ArgoCD

## Overview

ArgoCD is our GitOps continuous delivery tool for Kubernetes, the pull-based half of the CI/CD picture alongside the push-based GitlabCI from the previous part. This part goes deep on how it's built and how to operate it.

## Goals

Subjects we will cover:

**Core Architectural Components**

- API Server
- Repository Server
- Application Controller
- Application
- AppProject
- ApplicationSet

**General Lifecycle**

- Reconciliation Loop
- Manual Sync Policy
- Automated Sync Policy
- Drifting

**Orchestration**

- Sync Waves
- Resource Hooks

**Observability Tools**

- Health Checks

## Outcome

1. **The Pull Model**: In the CI/CD part you saw the security argument for pull-based deployment. Concretely, where do the cluster credentials live when you deploy with ArgoCD, compared to a GitlabCI job that runs `kubectl apply` from a runner? Why do we use both tools rather than just one?
2. **The Application CRD**: What is an Application, and what does its manifest need to say to connect a Git repository to a cluster? How does ArgoCD keep track of which resources in the cluster belong to which Application?
3. **The Reconciliation Loop**: How does ArgoCD notice a change in Git, by default and with a webhook? Which ArgoCD components take part from there until the cluster is updated?
4. **Sync Policies**: What is the difference between a manual and an automated sync policy? What do `prune`, `selfHeal`, and `allowEmpty` each change in an automated one, and what could go wrong with `prune` on a production database?
5. **Desired vs. Live State**: A developer manually changes a replica count in the cluster using `kubectl edit`. What happens in ArgoCD if `selfHeal` is disabled? What if it is enabled?
6. **Health Statuses**: What is the difference between an application being `OutOfSync` and being `Degraded`? Can an app be `Synced` but `Degraded`?
7. **Diffing Logic**: When would you want ArgoCD to ignore a field that differs between Git and the cluster? How do you configure that?
8. **Helm Integration**: What does ArgoCD use Helm for, and would `helm list` show the release? How do you pass multiple value files to a single Application, and how would you handle sensitive values?
9. **Sync Waves**: How do you put a resource in a sync wave, and what does that have in common with the annotations you met in the Kubernetes part? If Resource A has a sync-wave of `-1` and Resource B has a sync-wave of `5`, which one is applied first? What happens if Resource A fails to reach a `Healthy` state?
10. **Sync Hooks**: How would you use a hook to notify an external API only after a deployment is successful? What happens to a chart's Helm hooks when ArgoCD deploys it?
11. **AppProjects**: What is an AppProject, and which project does an Application belong to if you don't pick one? How would you restrict a team so it can only deploy `Service` and `Deployment` resources, and not `Namespace` or `ClusterRole`?
12. **The App-of-Apps Pattern**: What is a "Root" application? How do you prevent a deletion of the Root app from accidentally deleting every child application in the cluster?
13. **ApplicationSets**: What is an ApplicationSet, and what are its "Generators"? Explain how a `Git Generator` differs from a `Cluster Generator`.

### Exercise

Do part 4 of MCK, which turns what you built in the earlier parts into aaS (as-a-service) with an ApplicationSet. Go over it with your mentor when you're done.

### Links

- <https://argo-cd.readthedocs.io/en/stable/>
- <https://argo-cd.readthedocs.io/en/stable/core_concepts/>
- <https://medium.com/@veerababu.narni232/a-complete-overview-of-argocd-with-a-practical-example-f4a9a8488cf9>
- <https://argo-cd.readthedocs.io/en/stable/getting_started/>
- <https://argo-cd.readthedocs.io/en/stable/user-guide/projects/>
- <https://argo-cd.readthedocs.io/en/stable/user-guide/resource_tracking/>
- <https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/>
- <https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/>
