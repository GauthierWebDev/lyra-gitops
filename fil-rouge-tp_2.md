# Fil rouge personnel

> **Étudiant :** Gauthier DANIELS

## TP 2

### Étape 1

```
vagrant@lyra-master:/vagrant$ argocd app get checkout
Name:               argocd/checkout
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          default
URL:                https://localhost:8080/applications/checkout
Source:
- Repo:             https://github.com/GauthierWebDev/lyra-gitops
  Target:           main
  Path:             apps/checkout/raw
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (4fd93a9)
Health Status:      Healthy

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy        service/checkout unchanged
apps   Deployment  default    checkout  Synced  Healthy        deployment.apps/checkout unchanged

vagrant@lyra-master:/vagrant$ kubectl get deployment checkout
NAME       READY   UP-TO-DATE   AVAILABLE   AGE
checkout   2/2     2            2           26m
```

### Étape 2

```
vagrant@lyra-master:/vagrant$ vim argocd/applications/checkout.yaml

vagrant@lyra-master:/vagrant$ tail $_
    repoURL: https://github.com/GauthierWebDev/lyra-gitops
    targetRevision: main
    path: apps/checkout/raw
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: false
```
