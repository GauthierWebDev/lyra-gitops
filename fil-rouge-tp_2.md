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

```
➜  lyra-gitops git:(main) ✗ ga .

➜  lyra-gitops git:(main) ✗ gcmsg "TP2 : désactivation temporaire du self-heal (exercice)"
[main 29a704d] TP2 : désactivation temporaire du self-heal (exercice)
 2 files changed, 51 insertions(+), 1 deletion(-)
 create mode 100644 fil-rouge-tp_2.md
 
➜  lyra-gitops git:(main) gp
Enumerating objects: 10, done.
Counting objects: 100% (10/10), done.
Delta compression using up to 14 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (6/6), 1.08 KiB | 1.08 MiB/s, done.
Total 6 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To github.com:GauthierWebDev/lyra-gitops.git
   4fd93a9..29a704d  main -> main
```

```
vagrant@lyra-master:/vagrant$ kubectl apply -f argocd/applications/checkout.yaml
application.argoproj.io/checkout configured
```

### Étape 3

```
vagrant@lyra-master:/vagrant$ kubectl scale deployment checkout --replicas=6
deployment.apps/checkout scaled

vagrant@lyra-master:/vagrant$ kubectl get deployment checkout
NAME       READY   UP-TO-DATE   AVAILABLE   AGE
checkout   6/6     6            6           29m
```

### Étape 4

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
Sync Status:        OutOfSync from main (29a704d)
Health Status:      Healthy

GROUP  KIND        NAMESPACE  NAME      STATUS     HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced     Healthy        service/checkout unchanged
apps   Deployment  default    checkout  OutOfSync  Healthy        deployment.apps/checkout unchanged

vagrant@lyra-master:/vagrant$ argocd app diff checkout

===== apps/Deployment default/checkout ======
112c112
<   replicas: 6
---
>   replicas: 2

vagrant@lyra-master:/vagrant$ kubectl get events --sort-by=.lastTimestamp | tail -5
62s         Normal    Started                             pod/checkout-6b7995499-v5qzb     Container started
62s         Normal    Created                             pod/checkout-6b7995499-v5qzb     Container created
62s         Normal    Created                             pod/checkout-6b7995499-rbx95     Container created
62s         Normal    Pulled                              pod/checkout-6b7995499-v5qzb     Successfully pulled image "nginxdemos/hello:latest" in 665ms (665ms including waiting). Image size: 22951289 bytes.
62s         Normal    Started                             pod/checkout-6b7995499-rbx95     Container started
```

### Étape 6

```
vagrant@lyra-master:/vagrant$ vim apps/checkout/overlays/staging/kustomization.yaml
vagrant@lyra-master:/vagrant$ tail $_
        value: 6     # remplace : value: 2 — décision documentée au TP2
```

```
➜  lyra-gitops git:(main) ga apps/checkout/overlays/staging/

➜  lyra-gitops git:(main) ✗ gcmsg "TP2 : adoption du pic de charge — staging à 6 réplicas"
[main 6c71f28] TP2 : adoption du pic de charge — staging à 6 réplicas
 1 file changed, 1 insertion(+)
 create mode 100644 apps/checkout/overlays/staging/kustomization.yaml
```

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
      selfHeal: true
```

```
➜  lyra-gitops git:(main) ✗ ga argocd/applications/checkout.yaml

➜  lyra-gitops git:(main) ✗ gcmsg "TP2 : réactivation du self-heal"
[main cf1efe8] TP2 : réactivation du self-heal
 1 file changed, 1 insertion(+), 1 deletion(-)
 
➜  lyra-gitops git:(main) ✗ gp
Enumerating objects: 18, done.
Counting objects: 100% (18/18), done.
Delta compression using up to 14 threads
Compressing objects: 100% (7/7), done.
Writing objects: 100% (12/12), 1006 bytes | 1006.00 KiB/s, done.
Total 12 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (3/3), completed with 2 local objects.
To github.com:GauthierWebDev/lyra-gitops.git
   29a704d..cf1efe8  main -> main
```

```
vagrant@lyra-master:/vagrant$ argocd app sync checkout
TIMESTAMP                  GROUP        KIND   NAMESPACE                  NAME    STATUS   HEALTH        HOOK  MESSAGE
2026-12-17T13:38:52+00:00   apps  Deployment     default              checkout    Synced  Healthy
2026-12-17T13:38:52+00:00            Service     default              checkout    Synced  Healthy
2026-12-17T13:38:52+00:00            Service     default              checkout    Synced  Healthy              service/checkout unchanged
2026-12-17T13:38:52+00:00   apps  Deployment     default              checkout    Synced  Healthy              deployment.apps/checkout unchanged
...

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
Sync Status:        Synced to main (cf1efe8)
Health Status:      Healthy

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy        service/checkout unchanged
apps   Deployment  default    checkout  Synced  Healthy        deployment.apps/checkout unchanged
```

### Étape 7

| Élément de preuve                     | Valeur de la preuve                       |
| ------------------------------------- | ----------------------------------------- |
| Commit du changement manuel détecté   | Voir annexe 1                             |
| Différentiel observé avant correction | Voir annexe 2                             |
| Décision prise et sa justification    | Option B (Adopter le changement dans Git) |
| État final de convergence             | Voir annexe 3                             |

#### Annexe 1

```
* cf1efe8 - (HEAD -> main, origin/main) TP2 : réactivation du self-heal (4 minutes ago) <GauthierWebDev>
* 6c71f28 - TP2 : adoption du pic de charge — staging à 6 réplicas (6 minutes ago) <GauthierWebDev>
* 29a704d - TP2 : désactivation temporaire du self-heal (exercice) (10 minutes ago) <GauthierWebDev>
* 4fd93a9 - TP1 : fichiers du labo et fil rouge (29 minutes ago) <GauthierWebDev>
* 33f88d7 - TP1 : déclaration ArgoCD de checkout (68 minutes ago) <GauthierWebDev>
* f0a09a0 - TP1 : manifests bruts de checkout (2 hours ago) <GauthierWebDev>
```

#### Annexe 2

```
===== apps/Deployment default/checkout ======
112c112
<   replicas: 6
---
>   replicas: 2
```

#### Annexe 3

```
GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy        service/checkout unchanged
apps   Deployment  default    checkout  Synced  Healthy        deployment.apps/checkout unchanged
```
