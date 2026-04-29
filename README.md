# Akuity Technical Support Engineer Take-Home

## Goal
This repo bootstraps Argo CD, then has Argo CD manage:
1. Its own lifecycle/configuration
2. Prometheus/Grafana monitoring for Argo CD
3. A custom Helm binary mounted into `argocd-repo-server`

## Prerequisites
- Kubernetes cluster
- kubectl
- Helm
- Access to this Git repo from the cluster

## Bootstrap
```bash
kubectl create namespace argocd
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm upgrade --install argocd argo/argo-cd \
  --namespace argocd \
  --values argocd/values.yaml
kubectl apply -f bootstrap/root-app.yaml
```

## Verify
```bash
kubectl get applications -n argocd
kubectl get pods -n argocd
kubectl get pods -n monitoring
```

Verify custom Helm:
```bash
kubectl exec -n argocd deploy/argocd-repo-server -- helm version
```

Verify Prometheus targets:
```bash
kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090
```
Open:
http://localhost:9090/targets
Look for Argo CD targets.

## Assumptions

- The cluster allows creating CRDs.
- Argo CD manages apps in the same cluster where it runs.
- The repo is public or Argo CD has repo credentials configured.
- The challenge does not require production SSO, external ingress, HA Redis, or multi-cluster deployment.
- Helm replacement is scoped to argocd-repo-server, because that is the component that renders Helm charts.

## Troubleshooting

**Argo CD app is OutOfSync**
- Check:
  - `kubectl describe application <app> -n argocd`
  - `kubectl logs -n argocd deploy/argocd-application-controller`

**Repo cannot be read**
- Check repo URL, branch, credentials, and network access from argocd-repo-server.
  - `kubectl logs -n argocd deploy/argocd-repo-server`

**Helm render fails**
- Check the mounted Helm binary:
  - `kubectl exec -n argocd deploy/argocd-repo-server -- which helm`
  - `kubectl exec -n argocd deploy/argocd-repo-server -- helm version`

**Prometheus does not scrape Argo CD**
- Check ServiceMonitors:
  - `kubectl get servicemonitor -A | grep argocd`
- Check Prometheus target discovery:
  - `kubectl port-forward -n monitoring svc/monitoring-kube-prometheus-prometheus 9090:9090`

**Alerts do not load**
- Check PrometheusRule:
  - `kubectl get prometheusrule -A`
  - `kubectl describe prometheusrule argocd-alerts -n monitoring`
