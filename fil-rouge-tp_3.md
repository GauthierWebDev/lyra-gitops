# Fil rouge personnel

> **Étudiant :** Gauthier DANIELS

## TP 3

### Partie A

#### Étape 1

```
vagrant@lyra-master:/vagrant$ cp apps/checkout/raw/deployment.yaml apps/checkout/base/deployment.yaml

vagrant@lyra-master:/vagrant$ cp apps/checkout/raw/service.yaml apps/checkout/base/service.yaml

vagrant@lyra-master:/vagrant$ ls -lh apps/checkout/raw apps/checkout/base
apps/checkout/base:
total 8.0K
-rw-r--r-- 1 vagrant vagrant 366 Dec 17 14:36 deployment.yaml
-rw-r--r-- 1 vagrant vagrant 137 Dec 17 14:36 service.yaml

apps/checkout/raw:
total 8.0K
-rw-r--r-- 1 vagrant vagrant 366 Dec 17 11:36 deployment.yaml
-rw-r--r-- 1 vagrant vagrant 137 Dec 17 11:37 service.yaml
```

#### Étape 2

```
➜  lyra-gitops git:(main) vim apps/checkout/base/kustomization.yaml

➜  lyra-gitops git:(main) ✗ tail $_
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
```

#### Étape 3

```
➜  lyra-gitops git:(main) ✗ vim apps/checkout/overlays/dev/kustomization.yaml

➜  lyra-gitops git:(main) ✗ tail $_
resources:
  - ../../base
patches:
  - target:
      kind: Deployment
      name: checkout
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 1
```

#### Étape 4

```
vagrant@lyra-master:/vagrant$ kubectl kustomize apps/checkout/overlays/dev
apiVersion: v1
kind: Service
metadata:
  name: checkout
spec:
  ports:
  - port: 80
    targetPort: 80
  selector:
    app: checkout
---
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    app: checkout
  name: checkout
spec:
  replicas: 1
  ...
```

#### Étape 5

```
➜  lyra-gitops git:(main) ✗ vim apps/checkout/overlays/staging/kustomization.yaml

➜  lyra-gitops git:(main) ✗ tail $_
  - ../../base
patches:
  - target:
      kind: Deployment
      name: checkout
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 2
        # value: 6     # remplace : value: 2 — décision documentée au TP2
```

```
➜  lyra-gitops git:(main) ✗ vim apps/checkout/overlays/prod/kustomization.yaml

➜  lyra-gitops git:(main) ✗ tail $_
resources:
  - ../../base
patches:
  - target:
      kind: Deployment
      name: checkout
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 4
```

#### Étape 6

```
vagrant@lyra-master:/vagrant$ kubectl kustomize apps/checkout/overlays/dev | grep replicas
  replicas: 1
  
vagrant@lyra-master:/vagrant$ kubectl kustomize apps/checkout/overlays/staging | grep replicas
  replicas: 2
  
vagrant@lyra-master:/vagrant$ kubectl kustomize apps/checkout/overlays/prod | grep replicas
  replicas: 4
```

#### Étape 7

```
➜  lyra-gitops git:(main) ✗ vim argocd/applications/checkout.yaml

➜  lyra-gitops git:(main) ✗ tail $_
    targetRevision: main
    # path: apps/checkout/raw
    path: apps/checkout/overlays/staging
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

```
➜  lyra-gitops git:(main) ✗ git add apps/checkout/ argocd/applications/checkout.yaml

➜  lyra-gitops git:(main) ✗ gcmsg "TP3 : structuration Kustomize (base + overlays dev/staging/prod)"
[main 2de1edb] TP3 : structuration Kustomize (base + overlays dev/staging/prod)
 7 files changed, 75 insertions(+), 2 deletions(-)
 create mode 100644 apps/checkout/base/deployment.yaml
 create mode 100644 apps/checkout/base/kustomization.yaml
 create mode 100644 apps/checkout/base/service.yaml
 create mode 100644 apps/checkout/overlays/dev/kustomization.yaml
 create mode 100644 apps/checkout/overlays/prod/kustomization.yaml
 
➜  lyra-gitops git:(main) ✗ gp
Enumerating objects: 26, done.
Counting objects: 100% (26/26), done.
Delta compression using up to 14 threads
Compressing objects: 100% (12/12), done.
Writing objects: 100% (18/18), 1.66 KiB | 1.67 MiB/s, done.
Total 18 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), completed with 2 local objects.
To github.com:GauthierWebDev/lyra-gitops.git
   38dae02..2de1edb  main -> main
```

```
vagrant@lyra-master:/vagrant$ kubectl apply -f argocd/applications/checkout.yaml
application.argoproj.io/checkout configured

vagrant@lyra-master:/vagrant$ argocd app sync checkout
TIMESTAMP                  GROUP        KIND   NAMESPACE                  NAME    STATUS   HEALTH        HOOK  MESSAGE
2026-12-17T14:48:00+00:00            Service     default              checkout    Synced  Healthy
2026-12-17T14:48:00+00:00   apps  Deployment     default              checkout    Synced  Healthy

vagrant@lyra-master:/vagrant$ argocd app get checkout
Name:               argocd/checkout
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          default
URL:                https://localhost:8080/applications/checkout
Source:
- Repo:             https://github.com/GauthierWebDev/lyra-gitops
  Target:           main
  Path:             apps/checkout/overlays/staging
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (2de1edb)
Health Status:      Healthy

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy        service/checkout unchanged
apps   Deployment  default    checkout  Synced  Healthy        deployment.apps/checkout unchanged

vagrant@lyra-master:/vagrant$ kubectl get pods -l app=checkout
NAME                       READY   STATUS    RESTARTS   AGE
checkout-6b7995499-lvthb   1/1     Running   0          105m
checkout-6b7995499-v7qqq   1/1     Running   0          105m
```
