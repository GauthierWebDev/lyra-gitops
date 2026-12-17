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

### Partie B

#### Étape 1

```
➜  lyra-gitops git:(main) vim apps/catalogue/deployment.yaml

➜  lyra-gitops git:(main) ✗ tail $_
  template:
    metadata:
      labels:
        app: catalogue
      spec:
      containers:
        - name: catalogue
          image: kennethreitz/httpbin
          ports:
            - containerPort: 80
```

#### Étape 2

```
➜  lyra-gitops git:(main) ✗ vim apps/catalogue/service.yaml
➜  lyra-gitops git:(main) ✗ tail $_
apiVersion: v1
kind: Service
metadata:
  name: catalogue
spec:
  selector:
    app: catalogue
  ports:
    - port: 80
      targetPort: 80
```

```
➜  lyra-gitops git:(main) ✗ vim apps/catalogue/kustomization.yaml

➜  lyra-gitops git:(main) ✗ tail $_
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
```

#### Étape 3

```
vagrant@lyra-master:/vagrant$ curl -s https://fluxcd.io/install.sh | sudo bash
[INFO]  Downloading metadata https://api.github.com/repos/fluxcd/flux2/releases/latest
[INFO]  Using 2.10.2 as release
[INFO]  Downloading hash https://github.com/fluxcd/flux2/releases/download/v2.10.2/flux_2.10.2_checksums.txt
[INFO]  Downloading binary https://github.com/fluxcd/flux2/releases/download/v2.10.2/flux_2.10.2_linux_arm64.tar.gz
[INFO]  Verifying binary download
[INFO]  Installing flux to /usr/local/bin/flux

vagrant@lyra-master:/vagrant$ flux --version
flux version 2.10.2

vagrant@lyra-master:/vagrant$ flux check --pre
► checking prerequisites
✔ Kubernetes 1.37.3+k3s1 >=1.35.0-0
✔ prerequisites checks passed
```

#### Étape 4

```
vagrant@lyra-master:/vagrant$ flux install
✚ generating manifests
✔ manifests build completed
► installing components in flux-system namespace
...
◎ verifying installation
✔ helm-controller: deployment ready
✔ kustomize-controller: deployment ready
✔ notification-controller: deployment ready
✔ source-controller: deployment ready
✔ install finished

vagrant@lyra-master:/vagrant$ kubectl -n flux-system get pods
NAME                                       READY   STATUS    RESTARTS   AGE
helm-controller-b94f45465-6s29m            1/1     Running   0          30s
kustomize-controller-5b55bf967b-zg9tj      1/1     Running   0          30s
notification-controller-5ddbf85777-wjrpf   1/1     Running   0          30s
source-controller-67479b7c9f-flwsl         1/1     Running   0          30s
```

#### Étape 5

```
➜  lyra-gitops git:(main) ✗ vim flux/source.yaml

➜  lyra-gitops git:(main) ✗ tail $_
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: lyra-gitops
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/GauthierWebDev/lyra-gitops
  ref:
    branch: main
```

#### Étape 6

```
➜  lyra-gitops git:(main) ✗ vim flux/kustomization.yaml

➜  lyra-gitops git:(main) ✗ tail $_
metadata:
  name: catalogue
  namespace: flux-system
spec:
  interval: 5m
  path: ./apps/catalogue
  prune: false
  sourceRef:
    kind: GitRepository
    name: lyra-gitops
```

#### Étape 7

```
➜  lyra-gitops git:(main) ✗ git add apps/catalogue/ flux/

➜  lyra-gitops git:(main) ✗ gcmsg "TP3 : déploiement de catalogue via Flux"
[main 8ee3d56] TP3 : déploiement de catalogue via Flux
 5 files changed, 58 insertions(+)
 create mode 100644 apps/catalogue/deployment.yaml
 create mode 100644 apps/catalogue/kustomization.yaml
 create mode 100644 apps/catalogue/service.yaml
 create mode 100644 flux/kustomization.yaml
 create mode 100644 flux/source.yaml
 
➜  lyra-gitops git:(main) ✗ gp
Enumerating objects: 12, done.
Counting objects: 100% (12/12), done.
Delta compression using up to 14 threads
Compressing objects: 100% (10/10), done.
Writing objects: 100% (10/10), 1.31 KiB | 1.31 MiB/s, done.
Total 10 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To github.com:GauthierWebDev/lyra-gitops.git
   5a1567e..8ee3d56  main -> main
```

```
vagrant@lyra-master:/vagrant$ kubectl apply -f flux/source.yaml
gitrepository.source.toolkit.fluxcd.io/lyra-gitops created

vagrant@lyra-master:/vagrant$ kubectl apply -f flux/kustomization.yaml
kustomization.kustomize.toolkit.fluxcd.io/catalogue created
```

#### Étape 8

```
vagrant@lyra-master:/vagrant$ flux get sources git -A
NAMESPACE  	NAME       	REVISION          	SUSPENDED	READY	MESSAGE                            
flux-system	lyra-gitops	main@sha1:8ee3d567	False    	True 	stored artifact for revision 'main@sha1:8ee3d567'	

vagrant@lyra-master:/vagrant$ flux get kustomizations -A
NAMESPACE  	NAME     	REVISION	SUSPENDED	READY	MESSAGE                                    
flux-system	catalogue	        	False    	False	Service/catalogue namespace not specified: the server could not find the requested resource	
           	         	        	         	     	                                                                                           	
vagrant@lyra-master:/vagrant$ kubectl get pods -l app=catalogue
No resources found in default namespace.
```

Constat : Flux m'informe que je n'ai pas spécifié de namespace pour Service/catalogue.
Correction : Je commence par modifier kustomization.yaml (apps/catalogue) pour préciser un namespace (default, pour utiliser le même que celui utilisé par kubectl)

```
vagrant@lyra-master:/vagrant$ vim apps/catalogue/kustomization.yaml

vagrant@lyra-master:/vagrant$ tail $_
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: default
resources:
  - deployment.yaml
  - service.yaml
```

```
➜  lyra-gitops git:(main) ✗ ga .

➜  lyra-gitops git:(main) ✗ gcmsg "TP3 : ajout du namespace pour apps/catalogue"
[main 98fccef] TP3 : ajout du namespace pour apps/catalogue
 2 files changed, 192 insertions(+)
 
➜  lyra-gitops git:(main) gp
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 14 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (6/6), 2.23 KiB | 2.23 MiB/s, done.
Total 6 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (3/3), completed with 3 local objects.
To github.com:GauthierWebDev/lyra-gitops.git
   8ee3d56..98fccef  main -> main
```

Je demande maintenant à Flux de relire le dépôt et je vérifie que la modification ait bien été apportée :

```
vagrant@lyra-master:/vagrant$ flux reconcile kustomization catalogue --with-source
► annotating GitRepository lyra-gitops in flux-system namespace
...

vagrant@lyra-master:/vagrant$ flux get kustomizations -A
NAMESPACE  	NAME     	REVISION	SUSPENDED	READY	MESSAGE                                    
flux-system	catalogue	        	False    	False	Deployment/default/catalogue dry-run failed (Invalid): Deployment.apps "catalogue" is invalid: spec.template.spec.containers: Required value	
```

Constat : Le namespace est corrigé, mais j'ai une erreur de syntaxe dans le fichier deployment.yaml (apps/catalogue).
Solution : Je regarde le contenu du fichier et j'identifie un problème qui doit être lié à de l'indentation :

```
vagrant@lyra-master:/vagrant$ cat apps/catalogue/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: catalogue
  labels:
    app: catalogue
spec:
  replicas: 2
  selector:
    matchLabels:
      app: catalogue
  template:
    metadata:
      labels:
        app: catalogue
      spec:
      containers:
        - name: catalogue
          image: kennethreitz/httpbin
          ports:
            - containerPort: 80
```

Je vois que `spec` (celui de template, pas celui qui est à la racine) est considéré comme une propriété de `metadata`, ce qui n'est pas juste. `spec` doit être au même niveau que `metadata`, je supprime donc deux espaces de l'indentation :

```
vagrant@lyra-master:/vagrant$ vim $_

vagrant@lyra-master:/vagrant$ tail $_
  template:
    metadata:
      labels:
        app: catalogue
    spec:
      containers:
        - name: catalogue
          image: kennethreitz/httpbin
          ports:
            - containerPort: 80
```

Je refais un push vers le dépôt distant puis je relance la reconcialiation Flux :

```
➜  lyra-gitops git:(main) ga .

➜  lyra-gitops git:(main) ✗ gcmsg "TP3 : correction de l'indentation du deployment catalogue"
[main 984d3b7] TP3 : correction de l'indentation du deployment catalogue
 2 files changed, 78 insertions(+), 1 deletion(-)
 
➜  lyra-gitops git:(main) gp
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 14 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (6/6), 1.39 KiB | 1.39 MiB/s, done.
Total 6 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (3/3), completed with 3 local objects.
To github.com:GauthierWebDev/lyra-gitops.git
   98fccef..984d3b7  main -> main
```

```
vagrant@lyra-master:/vagrant$ flux reconcile kustomization catalogue --with-source
► annotating GitRepository lyra-gitops in flux-system namespace
✔ GitRepository annotated
◎ waiting for GitRepository reconciliation
✔ fetched revision main@sha1:984d3b7ef322c731a1a40c9d30b5c19afb737f3d
► annotating Kustomization catalogue in flux-system namespace
✔ Kustomization annotated
◎ waiting for Kustomization reconciliation
✔ applied revision main@sha1:984d3b7ef322c731a1a40c9d30b5c19afb737f3d
```

Je vérifie maintenant que les problèmes soient réglés :

```
vagrant@lyra-master:/vagrant$ flux get kustomizations -A
NAMESPACE  	NAME     	REVISION          	SUSPENDED	READY	MESSAGE                            
flux-system	catalogue	main@sha1:984d3b7e	False    	True 	Applied revision: main@sha1:984d3b7e

vagrant@lyra-master:/vagrant$ kubectl get pods -l app=catalogue
NAME                        READY   STATUS   RESTARTS      AGE
catalogue-d8fc49896-8rmnh   0/1     Error    2 (20s ago)   41s
catalogue-d8fc49896-srx6n   0/1     Error    2 (26s ago)   41s
```

Mieux, mais maintenant les pods sont en erreur. J'analyse les logs des deux pods pour en connaître l'origine :

```
vagrant@lyra-master:/vagrant$ kubectl logs catalogue-d8fc49896-8rmnh
exec /usr/local/bin/gunicorn: exec format error

vagrant@lyra-master:/vagrant$ kubectl logs catalogue-d8fc49896-srx6n
exec /usr/local/bin/gunicorn: exec format error
```

Les deux échouent pour la même raison (ce qui est normal, puisque ce sont deux replicas).
La raison semble être liée au fait que mes VM tournent en ARM (système hôte : MacOS avec puce M4) et non en AMD.
Après renseignement, l'image `kennethreitz/httpbin` n'est pas compatible ARM (elle n'existe qu'en version Intel/AMD).

J'utilise donc une autre image qui semble être la "même application" : `kong/httpbin`. Cette image est disponible en ARM.

```
vagrant@lyra-master:/vagrant$ tail apps/catalogue/deployment.yaml
  template:
    metadata:
      labels:
        app: catalogue
    spec:
      containers:
        - name: catalogue
          image: kennethreitz/httpbin
          ports:
            - containerPort: 80

vagrant@lyra-master:/vagrant$ vim $_

vagrant@lyra-master:/vagrant$ tail $_
  template:
    metadata:
      labels:
        app: catalogue
    spec:
      containers:
        - name: catalogue
          image: kong/httpbin
          ports:
            - containerPort: 80
```

```
➜  lyra-gitops git:(main) ga .

➜  lyra-gitops git:(main) ✗ gcmsg "TP3 : image httpbin remplacée pour une alternative compatible ARM"
[main cd778c6] TP3 : image httpbin remplacée pour une alternative compatible ARM
 2 files changed, 91 insertions(+), 1 deletion(-)
 
➜  lyra-gitops git:(main) gp
Enumerating objects: 11, done.
Counting objects: 100% (11/11), done.
Delta compression using up to 14 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (6/6), 1.59 KiB | 1.59 MiB/s, done.
Total 6 (delta 3), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (3/3), completed with 3 local objects.
To github.com:GauthierWebDev/lyra-gitops.git
   984d3b7..cd778c6  main -> main
```

Nouvelle réconciliation Flux puis je vérifie les pods :

```
vagrant@lyra-master:/vagrant$ flux reconcile kustomization catalogue --with-source
► annotating GitRepository lyra-gitops in flux-system namespace
✔ GitRepository annotated
◎ waiting for GitRepository reconciliation
✔ fetched revision main@sha1:cd778c682be82f5699d1d17ad82fe62f0c4e744b
► annotating Kustomization catalogue in flux-system namespace
✔ Kustomization annotated
◎ waiting for Kustomization reconciliation
✔ applied revision main@sha1:cd778c682be82f5699d1d17ad82fe62f0c4e744b

vagrant@lyra-master:/vagrant$ kubectl get pods -l app=catalogue
NAME                         READY   STATUS    RESTARTS   AGE
catalogue-86465c4b9d-dwb9n   1/1     Running   0          57s
catalogue-86465c4b9d-l8f4s   1/1     Running   0          37s
```

Problème réglé avec l'image `kong/httpbin` !
Commandes au complet pour s'assurer que rien n'ai changé après les correctifs :

```
vagrant@lyra-master:/vagrant$ flux get sources git -A
NAMESPACE  	NAME       	REVISION          	SUSPENDED	READY	MESSAGE                            
flux-system	lyra-gitops	main@sha1:cd778c68	False    	True 	stored artifact for revision 'main@sha1:cd778c68'	

vagrant@lyra-master:/vagrant$ flux get kustomizations -A
NAMESPACE  	NAME     	REVISION          	SUSPENDED	READY	MESSAGE                            
flux-system	catalogue	main@sha1:cd778c68	False    	True 	Applied revision: main@sha1:cd778c68	

vagrant@lyra-master:/vagrant$ kubectl get pods -l app=catalogue
NAME                         READY   STATUS    RESTARTS   AGE
catalogue-86465c4b9d-dwb9n   1/1     Running   0          3m7s
catalogue-86465c4b9d-l8f4s   1/1     Running   0          2m47s
```

#### Étape 9

|                                       | checkout (ArgoCD)                                                                                                                                                | catalogue (Flux)                                                                                                                                                                            |
| ------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Commande de statut                    | `argocd app get checkout` -> Synchronisé au dernier commit de la branche main, statut de santé "Healthy" avec l'état de chaque ressource (Service et Deployment) | `flux get kustomizations -A` -> Un seul statut global (READY), aucun détail par ressource                                                                                                   |
| Commande de différentiel              | `argocd app diff checkout` -> Aucune sortie, le cluster est identique au contenu versionné sur git                                                               | `flux diff kustomization catalogue --path ./apps/catalogue` -> aucune sortie, le cluster correspond au dossier local                                                                        |
| Déclenchement d'une resynchronisation | `argocd app sync checkout` -> Ajoute une entrée à l'historique (id 6, lancée par l'utilisateur `admin`, voir annexe 1)                                           | `flux reconcile kustomization catalogue` -> Pas d'historique des déploiements comme ArgoCD                                                                                                  |
| Journal des événements                | `argocd app get checkout -o yaml` -> La section status contient un historique complet des déploiements (révision, chemin, auteur et date)                        | `flux logs --level=error --since=15m` -> Logs vides, aucune erreur récente (avec `--since=15m`). Avec `--since=1h`, Flux affiche les échecs propres aux erreurs du namespace et indentation |

##### Annexe 1

```
history:
  - deployStartedAt: "2026-12-17T13:03:18Z"
    deployedAt: "2026-12-17T13:03:18Z"
    id: 0
    initiatedBy:
      automated: true
    revision: 33f88d7b2e42d5f5c3b882f438bbea6fe750f686
    source:
      path: apps/checkout/raw
      repoURL: https://github.com/GauthierWebDev/lyra-gitops
      targetRevision: main
  - deployStartedAt: "2026-12-17T13:04:27Z"
    deployedAt: "2026-12-17T13:04:27Z"
    id: 1
    initiatedBy:
      username: admin
    revision: 33f88d7b2e42d5f5c3b882f438bbea6fe750f686
    source:
      path: apps/checkout/raw
      repoURL: https://github.com/GauthierWebDev/lyra-gitops
      targetRevision: main
  - deployStartedAt: "2026-12-17T13:36:08Z"
    deployedAt: "2026-12-17T13:36:08Z"
    id: 2
    initiatedBy:
      automated: true
    revision: 29a704dca4b6931fd4a87592e507b2670d9147ac
    source:
      path: apps/checkout/raw
      repoURL: https://github.com/GauthierWebDev/lyra-gitops
      targetRevision: main
  - deployStartedAt: "2026-12-17T13:38:51Z"
    deployedAt: "2026-12-17T13:38:52Z"
    id: 3
    initiatedBy:
      username: admin
    revision: cf1efe8482b5e65446e8876e6bfc118b368550df
    source:
      path: apps/checkout/raw
      repoURL: https://github.com/GauthierWebDev/lyra-gitops
      targetRevision: main
  - deployStartedAt: "2026-12-17T14:47:59Z"
    deployedAt: "2026-12-17T14:48:00Z"
    id: 4
    initiatedBy:
      username: admin
    revision: 2de1edbb101ae4ade200cfa508907969830020da
    source:
      path: apps/checkout/overlays/staging
      repoURL: https://github.com/GauthierWebDev/lyra-gitops
      targetRevision: main
  - deployStartedAt: "2026-12-17T15:35:10Z"
    deployedAt: "2026-12-17T15:35:10Z"
    id: 5
    initiatedBy:
      username: admin
    revision: cd778c682be82f5699d1d17ad82fe62f0c4e744b
    source:
      path: apps/checkout/overlays/staging
      repoURL: https://github.com/GauthierWebDev/lyra-gitops
      targetRevision: main
  - deployStartedAt: "2026-12-17T15:42:42Z"
    deployedAt: "2026-12-17T15:42:45Z"
    id: 6
    initiatedBy:
      username: admin
    revision: c5a620f0bbd6be47935a0c7fe1661397fd77652a
    source:
      path: apps/checkout/overlays/staging
      repoURL: https://github.com/GauthierWebDev/lyra-gitops
      targetRevision: main
```
