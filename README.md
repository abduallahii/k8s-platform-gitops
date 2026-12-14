# k8s-platform-gitops

Onboard a team to a shared cluster by adding one file. Argo CD creates an isolated namespace with quota, default limits, network policies and access rights.

1. Replace `YOUR_ORG` in `argocd/` with your GitHub account.
2. `kubectl apply -f argocd/`
3. Add `tenants/<team>.yaml` and push.
