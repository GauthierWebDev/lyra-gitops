# Fil rouge personnel

> **Étudiant :** Gauthier DANIELS

## TP 1

### Problèmes rencontrés

Problème issu du build macOS de vagrant, qui lors d'un simple `vagrant up` remontait que le port 8080 était déjà pris sur l'hôte (faux positif provenant du Ruby embarqué par Vagrant, sous macOS 27), alors que la commande `sudo lsof -nP -iTCP:8080 -sTCP:LISTEN` ne remonte aucun processus qui écoute le port 8080 sur l'hôte.

Vagrant croyait tous les ports occupés (étape 15 du dépannage du fichier de support technique suivie pour le passage du port 8080 à 8081, même problème).

Ce workaround (Vagrantfile.portfix) remplace la détection de Vagrant par une vraie tentative de connexion. Un port sera considéré comme occupé uniquement si un service y répond réellement.

---

Compatibilité AMD et ARM pour ArgoCD non gérée dans le curl (l41 provision_master.sh par exemple). Remplacement de la ligne concernée par `curl -sSL -o /usr/local/bin/argocd "https://github.com/argoproj/argo-cd/releases/download/${ARGOCD_VERSION}/argocd-linux-$(dpkg --print-architecture)"` pour avoir une compatibilité d'architectures ARM/AMD automatique.

### Partie A

Toutes les étapes sont présentes _(commandes et résultats)_, sauf en cas d'étape qui ne peuvent être illustrées _(étape 1 par exemple)_

#### Étape 2

Note : Création du répertoire de travail et déplacement dedans

```
➜  ~ mkdir -p ~/Cours/Perso/ADL/M1/GOP/vagrant-virtualbox/lyra-gitops && cd $_

➜  lyra-gitops pwd
/Users/jack/Cours/Perso/ADL/M1/GOP/vagrant-virtualbox/lyra-gitops
```

#### Étape 3

```
➜  lyra-gitops vboxmanage --version && vagrant --version
7.2.24r175303
Vagrant 2.4.9
```

#### Étape 6

Note : `vagrant up` génère un faux positif par rapport au port 8080 qu'il considère comme déjà pris, malgré sa disponibilité réelle sur le système hôte. Utilisation d'un workaround temporaire pour pouvoir avancer dans les étapes.

```
➜  lyra-gitops VAGRANT_VAGRANTFILE=Vagrantfile.portfix vagrant up
Bringing machine 'lyra-master' up with 'virtualbox' provider...
Bringing machine 'lyra-worker' up with 'virtualbox' provider...
...
lyra-worker: >>> [worker] Terminé — ce nœud devrait apparaître dans 'kubectl get nodes' exécuté depuis lyra-master.
```

#### Étape 7

```
➜  lyra-gitops vagrant status
Current machine states:

lyra-master               running (virtualbox)
lyra-worker               running (virtualbox)
```

#### Étape 8

```
➜  lyra-gitops vagrant ssh lyra-master
Welcome to Ubuntu 22.04.5 LTS (GNU/Linux 5.15.0-160-generic aarch64)
...
Use of this system is acceptance of the OS vendor EULA and License Agreements.
vagrant@lyra-master:~$
```

#### Étape 9

```
vagrant@lyra-master:~$ kubectl get nodes
NAME          STATUS   ROLES           AGE    VERSION
lyra-master   Ready    control-plane   112s   v1.37.3+k3s1
lyra-worker   Ready    <none>          65s    v1.37.3+k3s1
```

#### Étape 10

```
vagrant@lyra-master:~$ kubectl version --client && helm version && argocd version --client && git --version
Client Version: v1.37.3+k3s1
Kustomize Version: v5.8.1
version.BuildInfo{Version:"v3.22.2", GitCommit:"408a02119ceab973b89c93f17bd2b00400dc9ae5", GitTreeState:"clean", GoVersion:"go1.26.11"}
argocd: v3.6.7+803c55c
  BuildDate: 2026-12-15T17:39:45Z
  GitCommit: 803c55c4f03d8800ec228b9c24dd302c23df2ec1
  GitTreeState: clean
  GoVersion: go1.27.5
  Compiler: gc
  Platform: linux/arm64
git version 2.34.1
```

#### Étape 11

Note : Évaluation de la configuration git locale pour réplication dans lyra-master.

##### Username

```
# Côté OS
➜  lyra-gitops vagrant ssh lyra-master -c "git config --global user.name '$(git config --global user.name)'"

# Côté lyra-master
vagrant@lyra-master:~$ git config --global user.name
GauthierWebDev
```

##### Email

```
# Côté OS
➜  lyra-gitops vagrant ssh lyra-master -c "git config --global user.email '$(git config --global user.email)'"

# Côté lyra-master
vagrant@lyra-master:~$ git config --global user.email
gauthier@gauthierdaniels.fr
```

#### Étape 12

```
vagrant@lyra-master:~$ cd /vagrant/
```

```
vagrant@lyra-master:/vagrant$ git init
hint: Using 'master' as the name for the initial branch. This default branch name
...
Initialized empty Git repository in /vagrant/.git/
```

```
vagrant@lyra-master:/vagrant$ git status
On branch master

No commits yet
...
nothing added to commit but untracked files present (use "git add" to track)
```

#### Étape 13

```
vagrant@lyra-master:/vagrant$ mkdir -p apps/catalogue apps/checkout/{raw,base} apps/checkout/overlays/{dev,staging,prod} argocd/{applications,app-of-apps,notifications}

vagrant@lyra-master:/vagrant$ ls {argocd,apps,apps/checkout}
apps:
catalogue  checkout

apps/checkout:
base  overlays  raw

argocd:
applications  app-of-apps  notifications
```

### Partie B

#### Étape 1

```
➜  raw git:(master) ✗ pwd
/Users/jack/Cours/Perso/ADL/M1/GOP/vagrant-virtualbox/lyra-gitops/apps/checkout/raw
➜  raw git:(master) ✗ tail deployment.yaml
  template:
    metadata:
      labels:
        app: checkout
    spec:
      containers:
        - name: checkout
          image: nginxdemos/hello:latest
          ports:
            - containerPort: 80
```

#### Étape 2

```
➜  raw git:(master) ✗ tail service.yaml
apiVersion: v1
kind: Service
metadata:
  name: checkout
spec:
  selector:
    app: checkout
  ports:
    - port: 80
      targetPort: 80
```

#### Étape 3

```
vagrant@lyra-master:/vagrant$ kubectl apply -f apps/checkout/raw/deployment.yaml
deployment.apps/checkout created

vagrant@lyra-master:/vagrant$ kubectl apply -f apps/checkout/raw/service.yaml
service/checkout created

vagrant@lyra-master:/vagrant$ kubectl get pods -l app=checkout -o wide
NAME                       READY   STATUS    RESTARTS   AGE   IP           NODE          NOMINATED NODE   READINESS GATES
checkout-6b7995499-nn9c4   1/1     Running   0          15s   10.42.0.10   lyra-master   <none>           <none>
checkout-6b7995499-nq6d4   1/1     Running   0          15s   10.42.2.3    lyra-worker   <none>           <none>
```

#### Étape 4

```
vagrant@lyra-master:/vagrant$ kubectl set image deployment/checkout checkout=nginxdemos/hello:plain-text
deployment.apps/checkout image updated

vagrant@lyra-master:/vagrant$ kubectl get deployment checkout -o jsonpath="{.spec.template.spec.containers[0].image}"
nginxdemos/hello:plain-text
```

#### Étape 5

```
vagrant@lyra-master:/vagrant$ grep image apps/checkout/raw/deployment.yaml
          image: nginxdemos/hello:latest
```

#### Étape 6

```
vagrant@lyra-master:/vagrant$ kubectl delete -f apps/checkout/raw/deployment.yaml
deployment.apps "checkout" deleted from default namespace

vagrant@lyra-master:/vagrant$ kubectl delete -f apps/checkout/raw/service.yaml
service "checkout" deleted from default namespace

vagrant@lyra-master:/vagrant$ kubectl get pods -l app=checkout
No resources found in default namespace.
```

#### Étape 7

```
vagrant@lyra-master:/vagrant$ git add apps/checkout/raw/

vagrant@lyra-master:/vagrant$ git commit -m "TP1 : manifests bruts de checkout"
[master (root-commit) f0a09a0] TP1 : manifests bruts de checkout
 2 files changed, 31 insertions(+)
 create mode 100644 apps/checkout/raw/deployment.yaml
 create mode 100644 apps/checkout/raw/service.yaml
 
vagrant@lyra-master:/vagrant$ git log --oneline
f0a09a0 (HEAD -> master) TP1 : manifests bruts de checkout
```

#### Étape 8

| Question                                                                  | Mode push (classique)                                    | Mode pull (GitOps)                                              |
| ------------------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------- |
| Qui déclenche le déploiement ?L	Le pipeline CI, à la fin de son exécution | Un agent dans le cluster (ArgoCD), en continu            |
| Où vit la « vérité » ?                                                    | Dans l'historique du pipeline, pas garanti d'être à jour | Dans Git, toujours synchronisée avec le cluster                 |
| Un hotfix manuel est-il visible ?                                         | Non, invisible tant que personne ne vérifie              | Oui, détecté comme un écart (drift) au prochain cycle           |
| Qui a les accès au cluster ?                                              | Le pipeline CI (souvent avec des droits larges)          | Seul l'agent GitOps a accès ; Git reste la seule porte d'entrée |

### Partie C

#### Étape 1

```
vagrant@lyra-master:/vagrant$ kubectl create namespace argocd
namespace/argocd created

vagrant@lyra-master:/vagrant$ kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
customresourcedefinition.apiextensions.k8s.io/applications.argoproj.io created
...
networkpolicy.networking.k8s.io/argocd-server-network-policy created
The CustomResourceDefinition "applicationsets.argoproj.io" is invalid: metadata.annotations: Too long: may not be more than 262144 bytes

vagrant@lyra-master:/vagrant$ kubectl -n argocd get pods
NAME                                                READY   STATUS    RESTARTS       AGE
argocd-application-controller-0                     1/1     Running   0              2m9s
argocd-applicationset-controller-66bb86dc56-hmfph   1/1     Running   0              2m9s
argocd-dex-server-6b9fc4dcb5-5h5ml                  1/1     Running   1 (107s ago)   2m9s
argocd-notifications-controller-b9879b4f4-hnzbt     1/1     Running   0              2m9s
argocd-redis-858d85dc4f-cmhlv                       1/1     Running   0              2m9s
argocd-repo-server-bbbd46774-fg5l9                  1/1     Running   0              2m9s
argocd-server-5d696b767d-ctlxv                      1/1     Running   0              2m9s
```

#### Étape 2

```
vagrant@lyra-master:~$ kubectl -n argocd port-forward --address 0.0.0.0 svc/argocd-server 8080:443
Forwarding from 0.0.0.0:8080 -> 8080
```

#### Étape 3

Note : Lors de l'étape 4, j'ai privilégié l'utilisation d'une variable d'environnement "jetable" pour faciliter la reproduction. Ce mot de passe reste à conserver pour l'étape 5.
Note 2 : Ce mot de passe a été changé avec `argocd account update-password`, pour des raisons de sécurité afin que cet exemple versionné ne représente pas un vrai mot de passe

```
vagrant@lyra-master:/vagrant$ kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
iVy4Vz05uPZ6tyPz
```

#### Étape 4

```
vagrant@lyra-master:/vagrant$ ARGOCD_ADMINPASS=$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d)

vagrant@lyra-master:/vagrant$ argocd login localhost:8080 --username admin --password $ARGOCD_ADMINPASS --insecure
'admin:login' logged in successfully
Context 'localhost:8080' updated
```

#### Étape 6

Note : Les opérations pour commit/push les modifications via git sont effectuées sur le système hôte et non dans la connexion SSH via vagrant, pour avoir les permissions d'écriture sans définir un PAT. Les opérations de pull restent possibles depuis la VM (repo public)

```
➜  lyra-gitops git:(master) ✗ git branch -M main

➜  lyra-gitops git:(main) ✗ git remote add origin git@github.com:GauthierWebDev/lyra-gitops.git

➜  lyra-gitops git:(main) ✗ git push -u origin main
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 14 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (7/7), 680 bytes | 680.00 KiB/s, done.
Total 7 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github.com:GauthierWebDev/lyra-gitops.git
 * [new branch]      main -> main
```

#### Étape 7

Note :

- `ga` est un alias pour `git add`
- `gcmsg` est un alias pour `git commit -m`
- `gp` est un alias pour `git push`

```
➜  lyra-gitops git:(main) ✗ ga argocd/applications/checkout.yaml

➜  lyra-gitops git:(main) ✗ gcmsg "TP1 : déclaration ArgoCD de checkout"
[main 33f88d7] TP1 : déclaration ArgoCD de checkout
 1 file changed, 18 insertions(+)
 create mode 100644 argocd/applications/checkout.yaml
 
➜  lyra-gitops git:(main) ✗ gp
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 14 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (5/5), 639 bytes | 639.00 KiB/s, done.
Total 5 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github.com:GauthierWebDev/lyra-gitops.git
   f0a09a0..33f88d7  main -> main
```

```
vagrant@lyra-master:/vagrant$ kubectl apply -f argocd/applications/checkout.yaml
application.argoproj.io/checkout created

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
Sync Status:        Unknown
Health Status:      Healthy

CONDITION        MESSAGE                                                                                                                                                                                                                       LAST TRANSITION
ComparisonError  Failed to load target state: failed to generate manifest for source 1 of 1: rpc error: code = Unavailable desc = dns: A record lookup error: lookup argocd-repo-server on 10.43.0.10:53: dial udp 10.43.0.10:53: i/o timeout  2026-12-17 12:35:26 +0000 UTC
```

Problème rencontré : ComparisonError (timeout entre le controller ArgoCD et l'adresse 10.43.0.10).
Tentative : Regarder sur quel node tourne les pods :

```
vagrant@lyra-master:/vagrant$ kubectl get pods -n argocd -o wide
NAME                                                READY   STATUS             RESTARTS        AGE   IP           NODE          NOMINATED NODE   READINESS GATES
argocd-application-controller-0                     1/1     Running            0               29m   10.42.2.8    lyra-worker   <none>           <none>
argocd-applicationset-controller-66bb86dc56-hmfph   0/1     CrashLoopBackOff   7 (2m40s ago)   29m   10.42.2.7    lyra-worker   <none>           <none>
argocd-dex-server-6b9fc4dcb5-5h5ml                  1/1     Running            1 (29m ago)     29m   10.42.2.6    lyra-worker   <none>           <none>
argocd-notifications-controller-b9879b4f4-hnzbt     1/1     Running            0               29m   10.42.0.12   lyra-master   <none>           <none>
argocd-redis-858d85dc4f-cmhlv                       1/1     Running            0               29m   10.42.2.5    lyra-worker   <none>           <none>
argocd-repo-server-bbbd46774-fg5l9                  1/1     Running            0               29m   10.42.0.13   lyra-master   <none>           <none>
argocd-server-5d696b767d-ctlxv                      1/1     Running            0               29m   10.42.0.14   lyra-master   <none>           <none>

vagrant@lyra-master:/vagrant$ kubectl get pods -n kube-system -o wide
NAME                                      READY   STATUS      RESTARTS      AGE   IP          NODE          NOMINATED NODE   READINESS GATES
coredns-b665f9f77-skb59                   1/1     Running     0             93m   10.42.0.5   lyra-master   <none>           <none>
helm-install-gateway-api-crd-vvvs9        0/1     Completed   0             93m   10.42.0.2   lyra-master   <none>           <none>
helm-install-traefik-crd-sxs62            0/1     Completed   0             93m   10.42.0.4   lyra-master   <none>           <none>
helm-install-traefik-j5db5                0/1     Completed   1 (93m ago)   93m   10.42.0.3   lyra-master   <none>           <none>
local-path-provisioner-56c6584955-7n57b   1/1     Running     0             93m   10.42.0.7   lyra-master   <none>           <none>
metrics-server-7ff696777f-54dht           1/1     Running     0             93m   10.42.0.6   lyra-master   <none>           <none>
svclb-traefik-cd1fb889-55kc8              2/2     Running     0             92m   10.42.2.2   lyra-worker   <none>           <none>
svclb-traefik-cd1fb889-bzmvn              2/2     Running     0             93m   10.42.0.8   lyra-master   <none>           <none>
traefik-587fc9b5d6-vd2md                  1/1     Running     0             93m   10.42.0.9   lyra-master   <none>           <none>
```

Ici, la colonne `NODE` sur les deux commandes permettent de savoir :

- le controller ArgoCD est sur lyra-worker
- coredns est sur lyra-master

Je tente de savoir quelle IP est annoncée pour chaque node à Flannel (information trouvée sur Google : réseau entre pods) :

```
vagrant@lyra-master:/vagrant$ kubectl describe node lyra-master | grep public-ip
                    flannel.alpha.coreos.com/public-ip: 10.0.2.15
                    
vagrant@lyra-master:/vagrant$ kubectl describe node lyra-worker | grep public-ip
                    flannel.alpha.coreos.com/public-ip: 10.0.2.15
```

Les deux annoncent l'adresse `10.0.2.15`, je regarde d'où ça vient

```
vagrant@lyra-master:/vagrant$ ip -4 addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    altname enp0s8
    inet 10.0.2.15/24 metric 100 brd 10.0.2.255 scope global dynamic eth0
       valid_lft 80397sec preferred_lft 80397sec
3: eth1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    altname enp0s9
    inet 192.168.56.10/24 brd 192.168.56.255 scope global eth1
       valid_lft forever preferred_lft forever
4: flannel.1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UNKNOWN group default
    inet 10.42.0.0/32 scope global flannel.1
       valid_lft forever preferred_lft forever
5: cni0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1450 qdisc noqueue state UP group default qlen 1000
    inet 10.42.0.1/24 brd 10.42.0.255 scope global cni0
       valid_lft forever preferred_lft forever
```

Deux cartes réseaux :

- `eth0` -> `10.0.2.15` -> Adresse IP par défaut des VM VirtualBox (https://forums.virtualbox.org/viewtopic.php?t=103759)
- `eth1` -> `192.168.56.10` -> Réseau privé entre les VM

Flannel utilise donc `eth0` par défaut, que je tente de changer dans la configuration k3s de lyra-master :

```
vagrant@lyra-master:/vagrant$ sudo vim /etc/rancher/k3s/config.yaml

vagrant@lyra-master:/vagrant$ tail $_
flannel-iface: eth1
```

Je redémarre ensuite k3s et je vérifie si la modification de la carte réseau a bien été prise en compte :

```
vagrant@lyra-master:/vagrant$ sudo systemctl restart k3s
vagrant@lyra-master:/vagrant$ kubectl describe node lyra-master | grep public-ip
                    flannel.alpha.coreos.com/public-ip: 192.168.56.10
```

Constat : L'IP Flannel est bien `192.168.56.10` au lieu de `10.0.2.15`, la modification est donc bien prise en compte.

J'effectue maintenant les mêmes opérations sur le worker :

```
vagrant@lyra-worker:~$ sudo mkdir -p /etc/rancher/k3s

vagrant@lyra-worker:~$ sudo vim /etc/rancher/k3s/config.yaml

vagrant@lyra-worker:~$ tail $_
flannel-iface: eth1

vagrant@lyra-worker:~$ sudo systemctl restart k3s-agent
```

Maintenant, je vérifie depuis lyra-master :

```
vagrant@lyra-master:/vagrant$ kubectl describe node lyra-worker | grep public-ip
                    flannel.alpha.coreos.com/public-ip: 192.168.56.11

vagrant@lyra-master:/vagrant$ argocd app get checkout --refresh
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
Sync Status:        OutOfSync from main (33f88d7)
Health Status:      Missing

GROUP  KIND        NAMESPACE  NAME      STATUS     HEALTH   HOOK  MESSAGE
       Service     default    checkout  OutOfSync  Missing
apps   Deployment  default    checkout  OutOfSync  Missing
```

La modification est bien apportée sur worker et l'erreur a disparu, je force maintenant la synchro :

```
vagrant@lyra-master:/vagrant$ argocd app sync checkout
TIMESTAMP                  GROUP        KIND   NAMESPACE                  NAME    STATUS   HEALTH        HOOK  MESSAGE
2026-12-17T13:04:28+00:00            Service     default              checkout    Synced  Healthy           
2026-12-17T13:04:28+00:00   apps  Deployment     default              checkout    Synced  Healthy           
2026-12-17T13:04:28+00:00            Service     default              checkout    Synced  Healthy              service/checkout unchanged
2026-12-17T13:04:28+00:00   apps  Deployment     default              checkout    Synced  Healthy              deployment.apps/checkout unchanged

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
Sync Status:        Synced to main (33f88d7)
Health Status:      Healthy

Operation:          Sync
Sync Revision:      33f88d7b2e42d5f5c3b882f438bbea6fe750f686
Phase:              Succeeded
Start:              2026-12-17 13:04:27 +0000 UTC
Finished:           2026-12-17 13:04:27 +0000 UTC
Duration:           0s
Message:            successfully synced (all tasks run)

GROUP  KIND        NAMESPACE  NAME      STATUS  HEALTH   HOOK  MESSAGE
       Service     default    checkout  Synced  Healthy        service/checkout unchanged
apps   Deployment  default    checkout  Synced  Healthy        deployment.apps/checkout unchanged
```

C'est fonctionnel : `Synced` et `Healthy` !
J'ai modifié les fichiers `provision_master.sh` et `provision_worker.sh` pour faire persister ce fix aux travers d'éventuels destroy.

#### Étape 8

```
vagrant@lyra-master:/vagrant$ kubectl get pods -l app=checkout
NAME                       READY   STATUS    RESTARTS   AGE
checkout-6b7995499-lvthb   1/1     Running   0          6m12s
checkout-6b7995499-v7qqq   1/1     Running   0          6m12s
```
