# Argo CD GitOps Auto-Sync Flow

## Scenario
An Argo CD `Application` watches manifests in Git. A commit changes the desired state. Auto-sync is enabled.

## End-to-end flow
1. A user pushes a change to the Git server.
2. Argo CD detects the application may need refresh.
3. `argocd-application-controller` reconciles the `Application`.
4. The controller asks `argocd-repo-server` to fetch/render the desired manifests.
5. `repo-server` pulls from Git and renders manifests.
   - Plain YAML is read directly.
   - Kustomize is built with `kustomize build`.
   - Helm is rendered with `helm template`.
6. The rendered desired state is returned to the application controller.
7. The application controller compares desired state from Git with live state from the Kubernetes API server.
8. If different, the app becomes `OutOfSync`.
9. Because auto-sync is enabled, the application controller applies the desired manifests to the Kubernetes API server.
10. The Kubernetes API server stores the new objects in etcd.
11. Kubernetes controllers act on the updated objects.
12. The application controller keeps watching until live state matches desired state.
13. The app returns to `Synced`.
14. Health checks run and the app becomes `Healthy` if workloads are ready.

## Component roles

### Git server
Source of truth for desired state.

### argocd-server
API/UI/CLI entrypoint. It does not perform the sync itself. It exposes app status, auth, API calls, and UI operations.

### application-controller
Main reconciliation engine. It compares desired state to live state and applies changes when sync is requested or auto-sync is enabled.

### repo-server
Manifest generation service. It fetches Git content and renders Helm/Kustomize/manifests for the controller.

### Kubernetes API server
Receives applied manifests, validates them, persists them, and exposes live state back to Argo CD.
