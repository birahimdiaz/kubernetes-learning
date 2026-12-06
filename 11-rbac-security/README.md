# Lesson 11 — Kubernetes RBAC & Security

## Objectives

Understand Kubernetes authentication, authorization and Role-Based Access Control (RBAC), while applying the principle of least privilege.

## Concepts covered

- Authentication vs Authorization.
- Users and ServiceAccounts.
- Kubeconfig and contexts.
- Roles and ClusterRoles.
- RoleBindings and ClusterRoleBindings.
- Namespaced and cluster-scoped resources.
- Additive permissions.
- API groups, resources and subresources.
- Least privilege and CI/CD security.

## Practical exercises

- Create a dedicated namespace and developer ServiceAccount.
- Configure namespace-scoped Pod read permissions.
- Explore authentication using ServiceAccount tokens and kubeconfig contexts.
- Configure cluster-wide Pod read permissions.
- Restrict ClusterRole permissions using namespaced RoleBindings.
- Grant read-only access to Nodes.
- Configure access to Pod logs without granting exec permissions.
- Verify permissions using kubectl auth can-i.

## Key takeaways

- Authentication verifies identity.
- Authorization determines allowed actions.
- Roles and ClusterRoles define permissions.
- Bindings assign permissions to identities.
- A ClusterRole combined with a RoleBinding grants namespaced access.
- RBAC permissions are additive.
- RBAC does not support explicit deny rules.
- Access to Pods does not automatically grant access to Pod logs or exec.
- Production workloads and CI/CD pipelines should follow the principle of least privilege.

## Useful commands

```bash
kubectl auth whoami
kubectl auth can-i --list
kubectl config get-contexts
kubectl config use-context minikube
kubectl get roles -A
kubectl get rolebindings -A
kubectl get clusterroles
kubectl get clusterrolebindings
kubectl api-resources
```

## Security best practices

- Avoid wildcard permissions.
- Restrict access to Secrets.
- Restrict pods/exec permissions.
- Use dedicated ServiceAccounts.
- Prefer namespace-scoped permissions.
- Use short-lived credentials.
- Never commit authentication tokens or private keys to Git.

## Environment

Minikube, Kubernetes, kubectl and GitHub.
