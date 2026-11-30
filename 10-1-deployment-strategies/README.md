# Lesson 10.1 — Kubernetes Deployment Strategies

## Objectives

Understand how Kubernetes manages application updates, availability, resource consumption and rollback operations.

## Concepts covered

- RollingUpdate and Recreate strategies.
- maxSurge and maxUnavailable.
- Percentage rounding rules.
- ReplicaSet lifecycle.
- Rollout history and revision management.
- Manual rollback.
- Zero-downtime deployment principles.

## Practical experiments

- Deploying Nginx 1.26 with two replicas.
- Updating Nginx to version 1.27.
- Observing old and new ReplicaSets.
- Simulating a failed rollout using an invalid container image.
- Studying rollback and ReplicaSet reuse.
- Comparing RollingUpdate and Recreate.
- Analyzing rollouts under resource constraints.

## Key takeaways

- RollingUpdate is the default Deployment strategy.
- maxSurge controls additional Pods during an update.
- maxUnavailable controls the permitted reduction in availability.
- maxSurge percentages round up.
- maxUnavailable percentages round down.
- Both parameters cannot be explicitly set to zero.
- Kubernetes retains old ReplicaSets to support rollback.
- Kubernetes does not automatically roll back failed Deployments.
- Recreate terminates old Pods before creating new ones during an update.
- Zero-downtime deployments require appropriate scheduling capacity, health checks and application compatibility.

## Useful commands

```bash
kubectl get deployments
kubectl get rs
kubectl set image deployment/rollout-demo nginx=nginx:1.27
kubectl rollout status deployment/rollout-demo
kubectl rollout history deployment/rollout-demo
kubectl rollout undo deployment/rollout-demo
kubectl rollout undo deployment/rollout-demo --to-revision=1
```

## Environment

Kubernetes, Minikube, kubectl and Nginx.
