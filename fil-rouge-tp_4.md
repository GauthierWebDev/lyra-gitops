# Fil rouge personnel

> **Étudiant :** Gauthier DANIELS

## TP 4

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
  Path:             apps/checkout/overlays/staging
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (342d8ab)
Health Status:      Healthy

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy        service/checkout unchanged
apps   Deployment  default    checkout  Synced  Healthy        deployment.apps/checkout unchanged
```

```
vagrant@lyra-master:/vagrant$ kubectl get pods -l app=checkout
NAME                       READY   STATUS    RESTARTS   AGE
checkout-6b7995499-lvthb   1/1     Running   0          20h
checkout-6b7995499-v7qqq   1/1     Running   0          20h
```

### Étape 2

```
➜  lyra-gitops git:(main) vim apps/checkout/overlays/staging/kustomization.yaml

➜  lyra-gitops git:(main) ✗ tail $_
    newTag: v9-ne-existe-pas # erreur volontaire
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
➜  lyra-gitops git:(main) ✗ ga apps/checkout/overlays/staging/

➜  lyra-gitops git:(main) ✗ gcmsg "staging : mise à jour image checkout"
[main 237df01] staging : mise à jour image checkout
 1 file changed, 3 insertions(+)
 
➜  lyra-gitops git:(main) ✗ gp
Enumerating objects: 16, done.
Counting objects: 100% (16/16), done.
Delta compression using up to 14 threads
Compressing objects: 100% (9/9), done.
Writing objects: 100% (10/10), 1.03 KiB | 1.03 MiB/s, done.
Total 10 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), completed with 3 local objects.
To github.com:GauthierWebDev/lyra-gitops.git
   342d8ab..237df01  main -> main
```

```
vagrant@lyra-master:/vagrant$ argocd app sync checkout
TIMESTAMP                  GROUP        KIND   NAMESPACE                  NAME    STATUS   HEALTH        HOOK  MESSAGE
2026-12-18T09:17:24+00:00            Service     default              checkout    Synced  Healthy
2026-12-18T09:17:24+00:00   apps  Deployment     default              checkout    Synced  Healthy
2026-12-18T09:17:24+00:00            Service     default              checkout    Synced  Healthy              service/checkout unchanged
2026-12-18T09:17:24+00:00   apps  Deployment     default              checkout    Synced  Healthy              deployment.apps/checkout configured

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
Sync Status:        Synced to main (237df01)
Health Status:      Progressing

Operation:          Sync
Sync Revision:      237df0192b6b9219917dabe8456e6dac91535d1f
Phase:              Succeeded
Start:              2026-12-18 09:17:24 +0000 UTC
Finished:           2026-12-18 09:17:24 +0000 UTC
Duration:           0s
Message:            successfully synced (all tasks run)

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH       HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy            service/checkout unchanged
apps   Deployment  default    checkout  Synced  Progressing        deployment.apps/checkout configured
```

### Étape 3

```
vagrant@lyra-master:/vagrant$ kubectl get pods -l app=checkout
NAME                        READY   STATUS             RESTARTS   AGE
checkout-6b7995499-lvthb    1/1     Running            0          20h
checkout-6b7995499-v7qqq    1/1     Running            0          20h
checkout-785cd776d7-4sjwn   0/1     ImagePullBackOff   0          5m9s

vagrant@lyra-master:/vagrant$ argocd app get checkout
Name:               argocd/checkout
...
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (237df01)
Health Status:      Progressing

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH       HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy            service/checkout unchanged
apps   Deployment  default    checkout  Synced  Progressing        deployment.apps/checkout configured

vagrant@lyra-master:/vagrant$ kubectl get events --sort-by=.lastTimestamp | tail -10
LAST SEEN   TYPE      REASON              OBJECT                           MESSAGE
6m2s        Normal    Scheduled           pod/checkout-785cd776d7-4sjwn    Successfully assigned default/checkout-785cd776d7-4sjwn to lyra-master
6m3s        Normal    SuccessfulCreate    replicaset/checkout-785cd776d7   Created pod: checkout-785cd776d7-4sjwn
6m3s        Normal    ScalingReplicaSet   deployment/checkout              Scaled up replica set checkout-785cd776d7 from 0 to 1
2m55s       Normal    Pulling             pod/checkout-785cd776d7-4sjwn    Pulling image "nginxdemos/hello:v9-ne-existe-pas"
2m55s       Warning   Failed              pod/checkout-785cd776d7-4sjwn    Failed to pull image "nginxdemos/hello:v9-ne-existe-pas": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/nginxdemos/hello:v9-ne-existe-pas": failed to resolve reference "docker.io/nginxdemos/hello:v9-ne-existe-pas": docker.io/nginxdemos/hello:v9-ne-existe-pas: not found
2m55s       Warning   Failed              pod/checkout-785cd776d7-4sjwn    Error: ErrImagePull
56s         Warning   Failed              pod/checkout-785cd776d7-4sjwn    Error: ImagePullBackOff
42s         Normal    BackOff             pod/checkout-785cd776d7-4sjwn    Back-off pulling image "nginxdemos/hello:v9-ne-existe-pas"
```

Erreur volontaire, c'est l'objectif de l'étape 3 de constater cette erreur pour ensuite la diagnostiquer lors de l'étape 4.

### Étape 4

```
vagrant@lyra-master:/vagrant$ kubectl describe pod -l app=checkout | grep -A3 Events
```

Constat : la commande `kubectl describe pod -l app=checkout | grep -A3 Events` n'affiche aucune sortie. Après vérification en supprimant le grep, je vois qu'il n'y a pas de section Events.
Solution : Je regarde si l'aide de kubectl mentionne quelque part les events pour describe pod.

```
vagrant@lyra-master:/vagrant$ kubectl describe pod --help | grep event
 Print a detailed description of the selected resources, including related resources such as events or controllers. You may select a single object by name, all objects of that type, provide a name prefix, or label selector. For example:
    --show-events=true:
	If true, display events related to the described object. Defaults to true for a single object, false for multiple objects and prefix matching.
```

J'apprends ici que le flag `--show-events` permet d'afficher les événements des sujets listés (ici, ce sera nos pods). Je teste la même commande, avec le nouveau flag :

```
vagrant@lyra-master:/vagrant$ kubectl describe pod -l app=checkout --show-events | grep -A3 Events
Events:                      <none>


Name:             checkout-6b7995499-v7qqq
--
Events:                      <none>


Name:             checkout-785cd776d7-4sjwn
--
Events:
  Type     Reason     Age                 From               Message
  ----     ------     ----                ----               -------
  Normal   Scheduled  15m                 default-scheduler  Successfully assigned default/checkout-785cd776d7-4sjwn to lyra-master
```

Mieux, mais il manque des informations. Je passe de A3 à A10 pour afficher plus de lignes :

```
vagrant@lyra-master:/vagrant$ kubectl describe pod -l app=checkout --show-events | grep -A10 Events
Events:                      <none>


Name:             checkout-6b7995499-v7qqq
Namespace:        default
Priority:         0
Service Account:  default
Node:             lyra-worker/192.168.56.11
Start Time:       Thu, 17 Dec 2026 13:03:18 +0000
Labels:           app=checkout
                  pod-template-hash=6b7995499
--
Events:                      <none>


Name:             checkout-785cd776d7-4sjwn
Namespace:        default
Priority:         0
Service Account:  default
Node:             lyra-master/192.168.56.10
Start Time:       Fri, 18 Dec 2026 09:17:24 +0000
Labels:           app=checkout
                  pod-template-hash=785cd776d7
--
Events:
  Type     Reason     Age                 From               Message
  ----     ------     ----                ----               -------
  Normal   Scheduled  16m                 default-scheduler  Successfully assigned default/checkout-785cd776d7-4sjwn to lyra-master
  Normal   Pulling    13m (x5 over 16m)   kubelet            spec.containers{checkout}: Pulling image "nginxdemos/hello:v9-ne-existe-pas"
  Warning  Failed     13m (x5 over 16m)   kubelet            spec.containers{checkout}: Failed to pull image "nginxdemos/hello:v9-ne-existe-pas": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/nginxdemos/hello:v9-ne-existe-pas": failed to resolve reference "docker.io/nginxdemos/hello:v9-ne-existe-pas": docker.io/nginxdemos/hello:v9-ne-existe-pas: not found
  Warning  Failed     13m (x5 over 16m)   kubelet            spec.containers{checkout}: Error: ErrImagePull
  Normal   BackOff    80s (x64 over 16m)  kubelet            spec.containers{checkout}: Back-off pulling image "nginxdemos/hello:v9-ne-existe-pas"
  Warning  Failed     80s (x64 over 16m)  kubelet            spec.containers{checkout}: Error: ImagePullBackOff
```

J'ai maintenant plus d'informations dans la section events, qui indiquent clairement que l'image n'a pas pu être récupérée depuis le DockerHub (erreur attendue).
J'analyse maintenant l'historique git pour visualiser les commits et déterminer le responsable :

```
➜  lyra-gitops git:(main) ✗ glol -5 -- apps/checkout/overlays/staging
* 237df01 - (HEAD -> main, origin/main) staging : mise à jour image checkout (20 minutes ago) <GauthierWebDev>
* 2de1edb - TP3 : structuration Kustomize (base + overlays dev/staging/prod) (19 hours ago) <GauthierWebDev>
* 6c71f28 - TP2 : adoption du pic de charge — staging à 6 réplicas (20 hours ago) <GauthierWebDev>
```

Pour plus de précision, j'analyse directement les différences à partir du pattern `v9-ne-existe-pas` :

```
➜  lyra-gitops git:(main) ✗ git log --oneline -p -G "v9-ne-existe-pas" -- apps/checkout/overlays/staging/

237df01 staging : mise à jour image checkout
diff --git a/apps/checkout/overlays/staging/kustomization.yaml b/apps/checkout/overlays/staging/kustomization.yaml
index c25b528..65f5d6f 100644
--- a/apps/checkout/overlays/staging/kustomization.yaml
+++ b/apps/checkout/overlays/staging/kustomization.yaml
@@ -2,6 +2,9 @@ apiVersion: kustomize.config.k8s.io/v1beta1
 kind: Kustomization
 resources:
   - ../../base
+images:
+  - name: nginxdemos/hello
+    newTag: v9-ne-existe-pas # erreur volontaire
 patches:
   - target:
       kind: Deployment
```

Le commit avec le hash 237df01 est le dernier qui apporte une modification relative à `apps/checkout/overlays/staging`, l'erreur ayant été constatée après ce commit je fais un revert dessus lors de l'étape 5.

### Étape 5

```
➜  lyra-gitops git:(main) ✗ git revert 237df01
[main 1c00c5b] Revert "staging : mise à jour image checkout"
 1 file changed, 3 deletions(-)
 
➜  lyra-gitops git:(main) ✗ gp
Enumerating objects: 13, done.
Counting objects: 100% (13/13), done.
Delta compression using up to 14 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (7/7), 627 bytes | 627.00 KiB/s, done.
Total 7 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (3/3), completed with 3 local objects.
To github.com:GauthierWebDev/lyra-gitops.git
   237df01..1c00c5b  main -> main
```

### Étape 6

```
vagrant@lyra-master:/vagrant$ argocd app sync checkout
TIMESTAMP                  GROUP        KIND   NAMESPACE                  NAME    STATUS   HEALTH         HOOK  MESSAGE
2026-12-18T09:40:03+00:00            Service     default              checkout    Synced  Healthy
2026-12-18T09:40:03+00:00   apps  Deployment     default              checkout    Synced  Degraded
2026-12-18T09:40:04+00:00   apps  Deployment     default              checkout  OutOfSync  Degraded
2026-12-18T09:40:04+00:00            Service     default              checkout    Synced   Healthy               service/checkout unchanged
2026-12-18T09:40:04+00:00   apps  Deployment     default              checkout  OutOfSync  Degraded              deployment.apps/checkout configured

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
Sync Status:        Synced to main (1c00c5b)
Health Status:      Healthy

Operation:          Sync
Sync Revision:      1c00c5bc63f74eda1bfbb428cd74f3b227241424
Phase:              Succeeded
Start:              2026-12-18 09:40:03 +0000 UTC
Finished:           2026-12-18 09:40:04 +0000 UTC
Duration:           1s
Message:            successfully synced (all tasks run)

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy        service/checkout unchanged
apps   Deployment  default    checkout  Synced  Healthy        deployment.apps/checkout configured

vagrant@lyra-master:/vagrant$ kubectl rollout status deployment/checkout
deployment "checkout" successfully rolled out

vagrant@lyra-master:/vagrant$ kubectl get pods -l app=checkout
NAME                       READY   STATUS    RESTARTS   AGE
checkout-6b7995499-lvthb   1/1     Running   0          20h
checkout-6b7995499-v7qqq   1/1     Running   0          20h

vagrant@lyra-master:/vagrant$ argocd app get checkout
Name:               argocd/checkout
...
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (1c00c5b)
Health Status:      Healthy

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy        service/checkout unchanged
apps   Deployment  default    checkout  Synced  Healthy        deployment.apps/checkout configured
```

### Étape 7

#### Symptôme

Ce qui a été observé en premier est un statut `ImagePullBackOff` au lieu de `Running`. En analysant avec `argocd app get checkout`, j'ai pu voir que son statut de santé est différent de `Healthy` : `Progressing`.

#### Preuve

- Voir le statut des pods de l'application `checkout` : `kubectl get pods -l app=checkout` (a permis de visualiser le statut `ImagePullBackOff`)
- Statut de santé de l'application `checkout` : `argocd app get checkout` (a permis de visualiser le statut `Progressing` au lieu de `Healthy`)
- Afficher les 10 derniers événements : `kubectl get events --sort-by=.lastTimestamp | tail -10` (a permis de visualiser l'erreur `Failed to pull image "nginxdemos/hello:v9-ne-existe-pas": rpc error: code = NotFound desc = failed to pull and unpack image "docker.io/nginxdemos/hello:v9-ne-existe-pas": failed to resolve reference "docker.io/nginxdemos/hello:v9-ne-existe-pas": docker.io/nginxdemos/hello:v9-ne-existe-pas: not found`)

#### Cause

- Affichage des événements des pods de l'application `checkout` : `kubectl describe pod -l app=checkout --show-events | grep -A10 Events` (a permis de confirmer l'erreur `Error: ErrImagePull` pour l'image `nginxdemos/hello:v9-ne-existe-pas`)
- Recherche d'un commit ayant réalisé cette modification : `git log --oneline -p -G "v9-ne-existe-pas" -- apps/checkout/overlays/staging/` (a permis de voir les différences (+/-) sur le pattern `v9-ne-existe-pas` parmi tous les commits qui ont eu une modification dans `apps/checkout/overlays/staging` et d'identifier le commit ayant réalisé cette erreur -> voir annexe 1)

Le résultat de la commande `git log ...` (retour présent dans l'annexe 1) permet de déterminer le commit responsable de la modification causant l'erreur `ErrImagePull`. Il s'agit du commit avec le hash `237df01` qui a ajouté dans l'overlay staging `newTag: v9-ne-existe-pas`, un tag qui n'existe pas sur DockerHub. Comme le tag n'existe pas, l'image n'a pu donc être téléchargée ce qui cause l'erreur relevée.

##### Annexe 1

```
➜  lyra-gitops git:(main) ✗ git log --oneline -p -G "v9-ne-existe-pas" -- apps/checkout/overlays/staging/

237df01 staging : mise à jour image checkout
diff --git a/apps/checkout/overlays/staging/kustomization.yaml b/apps/checkout/overlays/staging/kustomization.yaml
index c25b528..65f5d6f 100644
--- a/apps/checkout/overlays/staging/kustomization.yaml
+++ b/apps/checkout/overlays/staging/kustomization.yaml
@@ -2,6 +2,9 @@ apiVersion: kustomize.config.k8s.io/v1beta1
 kind: Kustomization
 resources:
   - ../../base
+images:
+  - name: nginxdemos/hello
+    newTag: v9-ne-existe-pas # erreur volontaire
 patches:
   - target:
       kind: Deployment
```

#### Action

- Revert du commit responsable : `git revert 237df01` (puis push avec `gp`, alias pour `git push` pour le commit `1c00c5b - Revert "staging : mise à jour image checkout"`)

#### Contrôle du résultat

- Vérification des derniers commits poussés : `glol -5` (alias `glol` pour `git log --graph --pretty="%Cred%h%Creset -%C(auto)%d%Creset %s %Cgreen(%ar) %C(bold blue)<%an>%Creset"`, a permis de visualiser les 5 derniers commits, dont le commit `1c00c5b` qui est l'application du revert du commit `237df01` -> voir annexe 2)
- Synchronisation de `checkout` : `argocd app sync checkout` (le retour de la commande a permis de savoir que la synchronisation sur main est précisément sur le commit `1c00c5b` -> celui du revert)
- Vérification du rollout sur `checkout` : `kubectl rollout status deployment/checkout` (a permis de savoir que l'opération s'est bien déroulée avec le retour `deployment "checkout" successfully rolled out`)
- Vérification des pods de l'application `checkout` : `kubectl get pods -l app=checkout` (a permis de constater que les pods sont en READY (1/1) et avec le statut `Running`)
- Vérification des informations de l'application `checkout` : `argocd app get checkout` (a permis de constater que les statuts de santé sont bien en `Healthy`)

##### Annexe 2

```
➜  lyra-gitops git:(main) ✗ glol -5

* db60623 - (HEAD -> main, origin/main) TP4 : réalisation de l'étape 6 (57 minutes ago) <GauthierWebDev>
* 1c00c5b - Revert "staging : mise à jour image checkout" (60 minutes ago) <GauthierWebDev>
* 237df01 - staging : mise à jour image checkout (82 minutes ago) <GauthierWebDev>
* a9aea44 - TP4 : initialisation du fichier fil rouge (85 minutes ago) <GauthierWebDev>
* 342d8ab - TP1-3 : ajout du carnet étudiant rempli pour les TP 1 à 3 (18 hours ago) <GauthierWebDev>
```

### Étape 8

```
vagrant@lyra-master:/vagrant$ vim argocd/applications/checkout.yaml

vagrant@lyra-master:/vagrant$ tail $_
    # path: apps/checkout/raw
    # path: apps/checkout/overlays/staging
    path: apps/checkout/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

```
➜  lyra-gitops git:(main) ✗ git add argocd/applications/checkout.yaml

➜  lyra-gitops git:(main) ✗ gcmsg "TP4 : promotion staging -> prod après correction de l'incident"
[main 7088279] TP4 : promotion staging -> prod après correction de l'incident
 1 file changed, 2 insertions(+), 1 deletion
 
➜  lyra-gitops git:(main) ✗ gp
Enumerating objects: 9, done.
Counting objects: 100% (9/9), done.
Delta compression using up to 14 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (5/5), 450 bytes | 450.00 KiB/s, done.
Total 5 (delta 2), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (2/2), completed with 2 local objects.
To github.com:GauthierWebDev/lyra-gitops.git
   db60623..7088279  main -> main
```

```
vagrant@lyra-master:/vagrant$ kubectl apply -f argocd/applications/checkout.yaml
application.argoproj.io/checkout configured

vagrant@lyra-master:/vagrant$ argocd app sync checkout
TIMESTAMP                  GROUP        KIND   NAMESPACE                  NAME    STATUS   HEALTH        HOOK  MESSAGE
2026-12-18T10:43:25+00:00            Service     default              checkout    Synced  Healthy   
2026-12-18T10:43:25+00:00   apps  Deployment     default              checkout    Synced  Healthy   
2026-12-18T10:43:25+00:00            Service     default              checkout    Synced  Healthy              service/checkout unchanged
2026-12-18T10:43:25+00:00   apps  Deployment     default              checkout    Synced  Healthy              deployment.apps/checkout unchanged

Name:               argocd/checkout
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          default
URL:                https://localhost:8080/applications/checkout
Source:
- Repo:             https://github.com/GauthierWebDev/lyra-gitops
  Target:           main
  Path:             apps/checkout/overlays/prod
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (7088279)
Health Status:      Healthy

Operation:          Sync
Sync Revision:      7088279d4ea2ecdf10151b66844c9e15376481d8
Phase:              Succeeded
Start:              2026-12-18 10:43:25 +0000 UTC
Finished:           2026-12-18 10:43:25 +0000 UTC
Duration:           0s
Message:            successfully synced (all tasks run)

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy        service/checkout unchanged
apps   Deployment  default    checkout  Synced  Healthy        deployment.apps/checkout unchanged

vagrant@lyra-master:/vagrant$ argocd app get checkout
Name:               argocd/checkout
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          default
URL:                https://localhost:8080/applications/checkout
Source:
- Repo:             https://github.com/GauthierWebDev/lyra-gitops
  Target:           main
  Path:             apps/checkout/overlays/prod
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune)
Sync Status:        Synced to main (7088279)
Health Status:      Healthy

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy        service/checkout unchanged
apps   Deployment  default    checkout  Synced  Healthy        deployment.apps/checkout unchanged
```

Les commandes précédentes confortent le bon résultat des opérations (passage sur `prod` depuis l'ancien environnement `staging`), mais ne permettent pas de confirmer la présence et santé des 4 pods. Je complète avec une nouvelle commande :

```
vagrant@lyra-master:/vagrant$ kubectl get pods -l app=checkout
NAME                       READY   STATUS    RESTARTS   AGE
checkout-6b7995499-lvthb   1/1     Running   0          21h
checkout-6b7995499-pvnz2   1/1     Running   0          3m51s
checkout-6b7995499-v7qqq   1/1     Running   0          21h
checkout-6b7995499-w54hb   1/1     Running   0          3m51s
```
