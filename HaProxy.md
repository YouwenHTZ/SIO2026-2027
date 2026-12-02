# Répartition de charge avec HAProxy — SODECAF
 
> **BTS SIO — Bloc 2 — B2-ACT5-TP1** · Durée estimée : 2 h
>
> Mise en place d'un répartiteur de charge **HAProxy** devant un cluster web actif/actif (deux conteneurs Docker gérés par Corosync/Pacemaker), avec pondération des serveurs, page de statistiques et terminaison **HTTPS** sur le load-balancer.
 
![HAProxy](https://img.shields.io/badge/HAProxy-load%20balancer-106da9)
![Debian](https://img.shields.io/badge/OS-Debian-a81d33)
![Docker](https://img.shields.io/badge/Docker-conteneurs-2496ed)
![Pacemaker](https://img.shields.io/badge/Cluster-Corosync%20%2F%20Pacemaker-555)
 
---
 
## Sommaire
 
1. [Notions de base](#1-notions-de-base)
2. [Contexte et architecture](#2-contexte-et-architecture)
3. [Prérequis](#3-prérequis)
4. [Travail à effectuer (vue d'ensemble)](#4-travail-à-effectuer-vue-densemble)
5. [Étape 1 — Préparation du cluster web (actif/actif)](#5-étape-1--préparation-du-cluster-web-actifactif)
6. [Étape 2 — Modification du DNS](#6-étape-2--modification-du-dns)
7. [Étape 3 — Installation et première configuration d'HAProxy](#7-étape-3--installation-et-première-configuration-dhaproxy)
8. [Étape 4 — Tests et page de statistiques](#8-étape-4--tests-et-page-de-statistiques)
9. [Étape 5 — Configuration avancée : frontend / backend et pondération](#9-étape-5--configuration-avancée--frontend--backend-et-pondération)
10. [Étape 6 — HTTPS côté frontend](#10-étape-6--https-côté-frontend)
11. [Pour aller plus loin : sessions et ACL de niveau 7](#11-pour-aller-plus-loin--sessions-et-acl-de-niveau-7)
12. [Lire la page de statistiques](#12-lire-la-page-de-statistiques)
13. [Aide-mémoire Docker (VM du cluster)](#13-aide-mémoire-docker-vm-du-cluster)
14. [Configuration finale complète](#14-configuration-finale-complète)
15. [Dépannage](#15-dépannage)
16. [Remarques et corrections par rapport au sujet](#16-remarques-et-corrections-par-rapport-au-sujet)
17. [Références](#17-références)
---
 
## 1. Notions de base
 
### Qu'est-ce que la répartition de charge ?
 
Un serveur a une capacité de traitement limitée. En période de pointe, on ajoute des serveurs et on **répartit la charge** (*load balancing*) entre eux. Cette technique a deux bénéfices :
 
| Bénéfice | Explication |
|---|---|
| **Montée en charge** | Le travail est distribué sur plusieurs machines, chacune traite une partie des requêtes. |
| **Haute disponibilité** | Si un serveur tombe (panne logicielle ou matérielle), les autres continuent de rendre le service. |
 
La répartition de charge est surtout utilisée devant des serveurs **HTTP/HTTPS**, mais le principe s'applique à n'importe quel service réseau.
 
### Principe de fonctionnement
 
```mermaid
flowchart LR
    C1[Client] --> FE
    C2[Client] --> FE
    C3[Client] --> FE
    subgraph LB[Répartiteur de charge]
        FE[Frontend<br/>écoute publique] --> ALGO{{Algorithme<br/>roundrobin, leastconn…}}
        ALGO --> BE[Backend]
    end
    BE --> N1[Nœud 1]
    BE --> N2[Nœud 2]
```
 
Les requêtes arrivent sur le **frontend** du répartiteur. Selon l'algorithme configuré, il les transmet aux nœuds du **backend**.
 
### Les trois grandes techniques
 
| Technique | Niveau | Fonctionnement | Avantages / limites |
|---|---|---|---|
| **DNS Round-Robin** | DNS | Le serveur DNS renvoie une liste d'IP dans un ordre qui change à chaque client (permutation circulaire). | Simple, possible avec n'importe quel DNS. Aucune vérification de l'état des serveurs. |
| **Niveau 4 (TCP/IP)** | Transport | Le client se connecte au répartiteur qui redirige les paquets vers un serveur selon l'algorithme (RR, aléatoire, capacité…). | Rapide, ne regarde pas le contenu. |
| **Niveau 7 (applicatif)** | Application | Le répartiteur analyse chaque requête (**cookies** dans l'en-tête HTTP, **URI**) pour choisir le serveur. Permet l'**affinité de session**. | Indispensable pour certaines applications, mais ajoute un délai d'analyse. |
 
### HAProxy
 
**HAProxy** est le répartiteur de charge libre le plus utilisé. C'est un relais **TCP/HTTP** (niveaux 4 et 7), robuste et peu gourmand. Son architecture événementielle mono-processus gère plusieurs milliers de connexions simultanées.
 
Ses principales fonctions :
 
- aiguillage statique par cookies, ou création de cookies pour la **persistance de session** ;
- **vérification de l'état** des serveurs (*health checks*) et exposition de cet état ;
- arrêt en douceur, sans couper brutalement le service ;
- ajout, modification ou suppression d'**en-têtes** HTTP dans les requêtes et les réponses ;
- **filtrage** des requêtes selon des conditions (ACL) ;
- **serveurs de secours** quand les serveurs principaux sont hors service ;
- **rapports d'état HTML** pour les utilisateurs authentifiés.
> [!NOTE]
> HAProxy peut aussi aider à se protéger des attaques par déni de service (DoS), mais ce n'est pas traité dans ce TP.
 
---
 
## 2. Contexte et architecture
 
L'entreprise **SODECAF** propose un site web sécurisé à ses clients. La disponibilité est assurée par un cluster de deux serveurs, **srv-web1** et **srv-web2**.
 
L'équipe informatique veut que les deux serveurs soient utilisés de façon optimale, sans que l'un soit surchargé pendant que l'autre est sous-utilisé. Elle met donc en place un répartiteur de charge logiciel **HAProxy** à l'adresse **172.16.0.13**.
 
```mermaid
flowchart TB
    Client([Client<br/>navigateur])
    DNS[srv-dns1<br/>DNS]
    HAP[["HAProxy<br/>172.16.0.13<br/>terminaison SSL"]]
 
    Client -.->|1. résolution du nom du site| DNS
    Client -->|"2. HTTPS 443 (HTTP 80 → redirigé)"| HAP
 
    subgraph VM[VM Debian — Docker]
        direction LR
        W1["srv-web1<br/>Apache · page « Accueil1 »"]
        W2["srv-web2<br/>Apache · page « Accueil2 »"]
        W1 <-->|Corosync / Pacemaker<br/>réplication MySQL| W2
    end
 
    HAP -->|HTTP 80| W1
    HAP -->|HTTP 80| W2
```
 
### Machines de l'infrastructure
 
| Machine | Rôle | Adresse |
|---|---|---|
| `srv-dns1` | Serveur DNS de l'activité | *(selon votre plan d'adressage)* |
| `OPNSense` | Pare-feu / routeur | *(selon votre plan d'adressage)* |
| `haproxy` | Répartiteur de charge (nouvelle VM Debian) | **172.16.0.13** |
| VM Debian « cluster web Docker » | Hôte des deux conteneurs | *(selon l'OVA fournie)* |
| `srv-web1` (conteneur) | Nœud web 1 — Apache, MySQL, Corosync, Pacemaker | *(voir `docker exec srv-web1 ip a`)* |
| `srv-web2` (conteneur) | Nœud web 2 — Apache, MySQL, Corosync, Pacemaker | *(voir `docker exec srv-web2 ip a`)* |
 
> [!IMPORTANT]
> Dans les exemples du sujet, les serveurs web ont les adresses `192.168.0.1` et `192.168.0.2`. **Adaptez ces adresses** à celles réellement attribuées à vos conteneurs.
 
### Points clés de l'architecture
 
- **Cluster actif/actif** : Apache tourne en même temps sur les deux nœuds grâce à une ressource **clonée** Pacemaker.
- **Plus d'IP virtuelle** : la ressource `IPFailover` est désactivée. HAProxy contacte directement l'IP de chaque serveur web.
- **Terminaison SSL sur HAProxy** : les clients parlent en **HTTPS** à HAProxy, qui parle en **HTTP** aux serveurs web. Les serveurs web restent donc configurés en HTTP.
- **Pages de test différenciées** : srv-web1 affiche « **Accueil1** » et srv-web2 affiche « **Accueil2** », pour voir facilement quel serveur répond.
- Les conteneurs, Corosync, Pacemaker et Apache **démarrent automatiquement** avec la VM Debian.
> [!WARNING]
> Ce montage sert à étudier le cluster et la répartition de charge. Les deux nœuds sont sur **la même VM** : une panne de cette VM coupe tout le service. En production, chaque nœud serait sur une machine physique distincte.
 
---
 
## 3. Prérequis
 
- Un hyperviseur (VirtualBox, VMware…) capable d'importer des fichiers `.ova`.
- Le fichier **`Sodecaf - cluster web Docker.ova`**.
- Les VM déjà installées lors des activités précédentes : **srv-dns1** et **OPNSense**.
- Une VM **Debian** vierge pour HAProxy, avec l'IP **172.16.0.13**.
- Un accès `root` (ou `sudo`) sur les machines.
- Un poste client avec un navigateur (et éventuellement `lynx` ou `curl`).
---
 
## 4. Travail à effectuer (vue d'ensemble)
 
| # | Tâche | Section |
|---|---|---|
| 1 | Importer `Sodecaf - cluster web Docker.ova`, démarrer **srv-dns1** et **OPNSense**. | [§5](#5-étape-1--préparation-du-cluster-web-actifactif) |
| 2 | Modifier le **DNS** pour que le site pointe vers HAProxy et non plus vers l'IP virtuelle. | [§6](#6-étape-2--modification-du-dns) |
| 3 | Importer une VM Debian et **installer HAProxy**. | [§7](#7-étape-3--installation-et-première-configuration-dhaproxy) |
| 4 | **Tester** la répartition de charge et consulter `http://172.16.0.13/statsHaproxy`. | [§8](#8-étape-4--tests-et-page-de-statistiques) |
| 5 | Reconfigurer HAProxy en **frontend/backend** avec srv-web2 **trois fois moins puissant** que srv-web1, puis proposer et réaliser des tests. | [§9](#9-étape-5--configuration-avancée--frontend--backend-et-pondération) |
| 6 | Configurer **HTTPS** côté frontend sur HAProxy. | [§10](#10-étape-6--https-côté-frontend) |
 
---
 
## 5. Étape 1 — Préparation du cluster web (actif/actif)
 
> [!NOTE]
> Dans l'OVA fournie, ces modifications sont **déjà faites**. Cette section explique ce qui a été modifié par rapport au cluster actif/passif des TP précédents.
 
### 5.1 Passer la ressource `serviceWeb` en actif/actif
 
Pour cloner la ressource `serviceWeb`, il faut d'abord la sortir du groupe `servweb`. Ce groupe ne sert plus à rien, puisqu'il ne contiendrait plus que la ressource `IPFailover`.
 
```bash
crm resource stop serviceWeb
crm resource stop IPFailover
crm configure delete servweb          # suppression du groupe
crm resource start IPFailover
crm configure clone cServiceWeb serviceWeb   # clonage de la ressource
crm resource start serviceWeb
```
 
Résultat attendu avec `crm_mon` (ou `crm status`) :
 
```text
Online: [ serv1 serv2 ]
 
 Clone Set: cServiceMySQL [serviceMySQL]
     Started: [ serv2 serv1 ]
 IPFailover     (ocf::heartbeat:IPaddr2): Started serv1
 Clone Set: cServiceWeb [serviceWeb]
     Started: [ serv2 serv1 ]
```
 
> [!TIP]
> Dans le nouvel environnement, `IPFailover` est ensuite **désactivée**, car HAProxy contacte directement chaque nœud. Exemple : `crm resource stop IPFailover`.
 
### 5.2 Autoriser l'écriture simultanée dans MySQL / MariaDB
 
Les deux serveurs peuvent maintenant recevoir des écritures **en même temps**. Avec la réplication maître-maître, deux insertions simultanées risquent de générer la **même clé auto-incrémentée**, ce qui casse la réplication.
 
La solution est que chaque serveur génère des clés qui ne se chevauchent pas, grâce à deux variables :
 
| Variable | Rôle |
|---|---|
| `auto_increment_increment` | **Pas** d'incrémentation entre deux valeurs successives. |
| `auto_increment_offset` | **Valeur de départ** des colonnes `AUTO_INCREMENT`. |
 
Fichier `/etc/mysql/mariadb.conf.d/50-server.cnf`, dans la section `[mysqld]` :
 
**Sur serv1 (srv-web1)** — génère 1, 3, 5, 7…
 
```ini
auto_increment_offset    = 1
auto_increment_increment = 2
```
 
**Sur serv2 (srv-web2)** — génère 2, 4, 6, 8…
 
```ini
auto_increment_offset    = 2
auto_increment_increment = 2
```
 
Puis redémarrez MariaDB, ou laissez Pacemaker le faire.
 
### 5.3 Autres adaptations déjà réalisées
 
- La configuration **Corosync** a été adaptée aux adresses IP des nœuds du nouvel environnement.
- La page Sodecaf affiche « Accueil1 » sur srv-web1 et « Accueil2 » sur srv-web2.
Vérification rapide depuis la VM Docker :
 
```bash
docker ps                          # les deux conteneurs doivent être "Up"
docker exec srv-web1 crm status    # Apache cloné et démarré sur les deux nœuds
```
 
---
 
## 6. Étape 2 — Modification du DNS
 
Le site n'est plus joint via l'IP virtuelle du cluster, mais via **l'IP d'HAProxy (172.16.0.13)**. Il faut donc mettre à jour l'enregistrement DNS du site sur **srv-dns1**.
 
Exemple avec **BIND9**. Adaptez le nom de zone, le nom d'hôte et le chemin à votre configuration :
 
```dns
; /etc/bind/db.sodecaf.local  (exemple)
$TTL 604800
@   IN  SOA srv-dns1.sodecaf.local. admin.sodecaf.local. (
            2026120201 ; Serial  <-- À INCRÉMENTER à chaque modification
            604800     ; Refresh
            86400      ; Retry
            2419200    ; Expire
            604800 )   ; Negative Cache TTL
 
; Ancien enregistrement (IP virtuelle du cluster) — à supprimer ou commenter
; www     IN  A   <ancienne_IP_virtuelle>
 
; Le site pointe désormais vers HAProxy
www     IN  A   172.16.0.13
haproxy IN  A   172.16.0.13
```
 
Vérifiez la zone, rechargez-la, puis testez :
 
```bash
named-checkzone sodecaf.local /etc/bind/db.sodecaf.local
systemctl reload bind9          # ou : rndc reload
dig www.sodecaf.local +short    # doit renvoyer 172.16.0.13
```
 
> [!TIP]
> Pensez à mettre à jour la **zone inverse** si elle existe, et à vider le cache DNS du poste client (`ipconfig /flushdns` sous Windows).
 
---
 
## 7. Étape 3 — Installation et première configuration d'HAProxy
 
### 7.1 Installation
 
Sur la nouvelle VM Debian (IP **172.16.0.13**) :
 
```bash
apt-get update && apt-get install -y haproxy
haproxy -v                 # affiche la version installée
systemctl status haproxy
```
 
> [!WARNING]
> HAProxy écoute sur le **port 80**. Aucun autre service web (Apache, Nginx…) ne doit tourner sur ce port de la machine HAProxy. Arrêtez-le s'il est présent.
 
### 7.2 Structure du fichier `/etc/haproxy/haproxy.cfg`
 
| Section | Rôle |
|---|---|
| `global` | Paramètres du processus HAProxy (logs, utilisateur, chroot…). |
| `defaults` | Valeurs par défaut appliquées à tous les `frontend`, `backend` et `listen`. Elles peuvent être redéfinies dans chaque section. |
| `listen` | Service complet (partie publique + serveurs) **dans une seule section**. |
| `frontend` | **Partie publique** : où et comment HAProxy reçoit les connexions. |
| `backend` | **Partie privée** : les serveurs vers lesquels HAProxy répartit les requêtes. |
 
#### Section `global` (déjà présente)
 
```haproxy
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    user haproxy
    group haproxy
    daemon
```
 
| Directive | Explication |
|---|---|
| `log` | Envoie les journaux au démon syslog local. |
| `chroot` | Change la racine du processus après son lancement : ni lui ni ses descendants ne peuvent remonter à la vraie racine du système. |
| `user` / `group` | HAProxy abandonne les droits root et tourne sous un compte dédié. |
| `daemon` | Lance HAProxy en arrière-plan. |
 
#### Section `defaults` (déjà présente)
 
```haproxy
defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    timeout connect 5000
    timeout client  50000
    timeout server  50000
    errorfile 400 /etc/haproxy/errors/400.http
    errorfile 403 /etc/haproxy/errors/403.http
    errorfile 408 /etc/haproxy/errors/408.http
    errorfile 500 /etc/haproxy/errors/500.http
    errorfile 502 /etc/haproxy/errors/502.http
    errorfile 503 /etc/haproxy/errors/503.http
    errorfile 504 /etc/haproxy/errors/504.http
```
 
| Directive | Explication |
|---|---|
| `log global` | Utilise les paramètres de journalisation de la section `global`. |
| `mode http` | HAProxy analyse le trafic HTTP (en-têtes, cookies…) : niveau 7. Le mode `tcp` relaie des connexions TCP génériques : niveau 4. |
| `option httplog` | Active la journalisation détaillée des requêtes HTTP. |
| `option dontlognull` | Ne journalise pas les connexions sans données, comme les *health checks*, qui pollueraient les logs. |
| `timeout connect 5000` | Délai max pour établir la connexion vers un serveur : **5 s**. |
| `timeout client 50000` | Délai max d'attente d'une donnée venant du client : **50 s**. |
| `timeout server 50000` | Délai max d'attente d'une donnée venant du serveur : **50 s**. |
| `errorfile` | Pages d'erreur renvoyées aux internautes pour chaque code HTTP. |
 
> [!NOTE]
> Les durées sont en **millisecondes** par défaut. On peut aussi écrire `5s`, `1m`, `3h`… Une option peut être désactivée dans une section en la préfixant par `no`, par exemple `no option httplog`.
 
### 7.3 Ajout du service de répartition (`listen`)
 
Ajoutez à la **fin** de `/etc/haproxy/haproxy.cfg` :
 
```haproxy
listen httpProxy
    bind 172.16.0.13:80
    balance roundrobin
    option httpclose
    option httpchk HEAD / HTTP/1.0
    server serv1 192.168.0.1:80 check
    server serv2 192.168.0.2:80 check
```
 
| Directive | Explication |
|---|---|
| `listen httpProxy` | Déclare un service nommé `httpProxy`. |
| `bind 172.16.0.13:80` | Écoute sur cette IP et ce port. Avec seulement `:80`, HAProxy écouterait sur toutes les IP de la machine. |
| `balance roundrobin` | Algorithme de répartition : chaque serveur à tour de rôle (voir tableau ci-dessous). |
| `option httpclose` | Ferme la connexion HTTP après chaque réponse (pas de *keep-alive*). Chaque rafraîchissement de page devient ainsi une nouvelle connexion, ce qui permet de **voir l'alternance** entre les serveurs. |
| `option httpchk HEAD / HTTP/1.0` | Vérifie la santé des serveurs en envoyant `HEAD /` à chacun. Un serveur qui ne répond plus est **retiré du pool** : plus aucun client n'est envoyé vers lui. |
| `server <nom> <IP>:<port> check` | Déclare un serveur web (nom libre). Le mot-clé `check` **active** le contrôle de santé. Le port peut être différent de celui d'écoute d'HAProxy. |
 
#### Algorithmes de répartition (`balance`)
 
| Algorithme | Choix du serveur |
|---|---|
| `roundrobin` | Chacun son tour. Prend en compte les poids (`weight`). Le plus classique. |
| `leastconn` | Celui qui a le moins de connexions en cours. Adapté aux sessions longues. |
| `source` | Hachage de l'IP source du client : un même client tombe toujours sur le même serveur. |
| `uri` | Début de l'URI demandée. |
| `url_param` | Valeur d'un paramètre présent dans l'URL. |
| `hdr(<nom>)` | Valeur d'un en-tête HTTP (`Host`, `User-Agent`…). |
 
### 7.4 Vérifier et appliquer la configuration
 
```bash
haproxy -c -f /etc/haproxy/haproxy.cfg    # -c : vérification, -f : fichier
# Configuration file is valid
 
systemctl restart haproxy
systemctl status haproxy
```
 
---
 
## 8. Étape 4 — Tests et page de statistiques
 
### 8.1 Tester la répartition round-robin
 
Ouvrez `http://172.16.0.13` (ou le nom DNS du site) et rafraîchissez la page plusieurs fois. La page doit **alterner** entre « **Accueil1** » (srv-web1) et « **Accueil2** » (srv-web2).
 
> [!CAUTION]
> **Attention au cache du navigateur**, qui peut afficher une page en cache sans recontacter le serveur. Solutions :
> - forcer le rechargement avec **Ctrl + F5** ;
> - changer de navigateur, voire de poste ;
> - utiliser un client en ligne de commande : `lynx` ou `curl`.
 
Test rapide depuis un poste Linux :
 
```bash
for i in $(seq 1 10); do
  curl -s http://172.16.0.13/ | grep -o 'Accueil[12]'
done
```
 
Résultat attendu en round-robin : `Accueil1`, `Accueil2`, `Accueil1`, `Accueil2`…
 
### 8.2 Tester la tolérance aux pannes
 
Depuis la VM Docker, arrêtez un nœud et observez :
 
```bash
docker stop srv-web2
# → toutes les requêtes doivent arriver sur srv-web1 ("Accueil1")
# → srv-web2 apparaît en rouge (DOWN) dans les statistiques
 
docker start srv-web2
# → après quelques checks réussis, srv-web2 revient dans le pool
```
 
### 8.3 Activer la page de statistiques
 
Ajoutez ces directives dans la section `listen httpProxy` :
 
```haproxy
listen httpProxy
    bind 172.16.0.13:80
    balance roundrobin
    # ...
    stats uri /statsHaproxy
    stats auth root:Btssio2017
    stats refresh 30s
```
 
| Directive | Explication |
|---|---|
| `stats uri /statsHaproxy` | Active la page de statistiques à l'adresse `http://172.16.0.13/statsHaproxy`. |
| `stats auth user:motdepasse` | Protège la page par un identifiant et un mot de passe séparés par `:`. |
| `stats refresh 30s` | Rafraîchit automatiquement la page toutes les 30 s. |
 
> [!WARNING]
> Le mot de passe `Btssio2017` est celui du sujet. Pour toute utilisation hors TP, choisissez un mot de passe robuste.
 
Rechargez la configuration sans couper les connexions en cours :
 
```bash
haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl reload haproxy
```
 
Puis ouvrez **http://172.16.0.13/statsHaproxy**. Voir aussi la [§12](#12-lire-la-page-de-statistiques).
 
---
 
## 9. Étape 5 — Configuration avancée : frontend / backend et pondération
 
### 9.1 Séparer `listen` en `frontend` et `backend`
 
Les sections `frontend` et `backend` remplacent `listen` et permettent une configuration plus fine :
 
- **frontend** : la partie **publique**, où arrivent les connexions ;
- **backend** : la partie **privée**, avec les serveurs web entre lesquels la charge est répartie.
```haproxy
frontend proxypublic
    bind 172.16.0.13:80
    default_backend fermeweb
 
backend fermeweb
    balance roundrobin
    option httpclose
    option httpchk HEAD / HTTP/1.0
    server web1 192.168.0.1:80 check
    server web2 192.168.0.2:80 check
    stats uri /statsHaproxy
    stats auth root:Btssio2017
    stats refresh 30s
```
 
| Directive | Explication |
|---|---|
| `bind` | Port d'écoute. Il y a autant de `bind` que de ports d'écoute. |
| `default_backend` | Backend utilisé par défaut. **Obligatoire**, même avec un seul backend. Sinon, HAProxy considère qu'aucun service n'est défini et répond `503 Service Unavailable`. |
 
> [!TIP]
> Les directives `stats` peuvent être placées dans la section `defaults` pour s'appliquer à tous les backends. Avec un seul backend, le gain de cette séparation est surtout la **lisibilité**, notamment sur la page de statistiques.
 
> [!IMPORTANT]
> Supprimez ou commentez l'ancienne section `listen httpProxy`. Sinon, deux sections essaieront d'écouter sur `172.16.0.13:80` et HAProxy refusera de démarrer.
 
### 9.2 Répartition inégale sur des serveurs hétérogènes
 
Si les serveurs n'ont pas la même puissance (CPU, RAM…), on leur attribue un **poids** (`weight`, entre **0 et 255**) proportionnel à leur capacité. Avec `roundrobin`, un serveur de poids 3 reçoit trois fois plus de requêtes qu'un serveur de poids 1.
 
**Exemple de l'annexe** : serv2 deux fois moins puissant que serv1 → ratio **2 : 1**.
 
```haproxy
server web1 192.168.0.1:80 weight 100 check
server web2 192.168.0.2:80 weight 50  check
```
 
**Cas demandé dans le TP** : srv-web2 **trois fois moins puissant** que srv-web1 → ratio **3 : 1**.
 
```haproxy
backend fermeweb
    balance roundrobin
    option httpclose
    option httpchk HEAD / HTTP/1.0
    server web1 192.168.0.1:80 weight 150 check   # 75 % des requêtes
    server web2 192.168.0.2:80 weight 50  check   # 25 % des requêtes
```
 
> Toute paire de valeurs dans le ratio 3 : 1 convient : `3`/`1`, `75`/`25`, `150`/`50`, `240`/`80`…
 
### 9.3 Tests proposés pour valider la pondération
 
| # | Test | Résultat attendu |
|---|---|---|
| 1 | `haproxy -c -f /etc/haproxy/haproxy.cfg` | `Configuration file is valid` |
| 2 | Envoyer **100 requêtes** et compter les réponses (script ci-dessous). | Environ **75 « Accueil1 » et 25 « Accueil2 »**. |
| 3 | Rafraîchir le navigateur 8 fois (Ctrl + F5). | Environ 6 pages « Accueil1 » pour 2 pages « Accueil2 ». |
| 4 | Page de statistiques, colonne **Sessions > Total** de `fermeweb`. | Les compteurs de web1 et web2 respectent le ratio 3 : 1. La colonne **Wght** affiche 150 et 50. |
| 5 | `docker stop srv-web1` puis nouvelles requêtes. | 100 % des requêtes vers web2, web1 en **DOWN** (rouge). |
| 6 | `docker start srv-web1` | web1 repasse **UP** et le ratio 3 : 1 se rétablit. |
 
Script de comptage :
 
```bash
#!/usr/bin/env bash
# compte_repartition.sh — compte quel serveur répond sur N requêtes
URL=${1:-http://172.16.0.13/}
N=${2:-100}
 
for i in $(seq 1 "$N"); do
  curl -s -H 'Cache-Control: no-cache' "$URL" | grep -o 'Accueil[12]'
done | sort | uniq -c
```
 
```bash
chmod +x compte_repartition.sh
./compte_repartition.sh http://172.16.0.13/ 100
#      75 Accueil1
#      25 Accueil2
```
 
> [!TIP]
> Pour remettre les compteurs de la page de statistiques à zéro avant un test : `systemctl restart haproxy`.
 
---
 
## 10. Étape 6 — HTTPS côté frontend
 
### 10.1 Principe : terminaison SSL sur le load-balancer
 
```mermaid
sequenceDiagram
    participant C as Client
    participant H as HAProxy (172.16.0.13)
    participant W as srv-web1 / srv-web2
    C->>H: Requête HTTPS (chiffrée, port 443)
    Note over H: Déchiffrement SSL/TLS<br/>(certificat sodecaf.pem)
    H->>W: Requête HTTP (en clair, port 80)
    W-->>H: Réponse HTTP
    Note over H: Chiffrement
    H-->>C: Réponse HTTPS
```
 
Le chiffrement SSL/TLS **se termine sur HAProxy**. Pour chaque requête HTTPS reçue, HAProxy ouvre une session HTTP vers un serveur web.
 
| Avantages | Point de vigilance |
|---|---|
| La charge CPU du chiffrement est déplacée vers HAProxy, qui est très économe. | Le trafic entre HAProxy et les serveurs web circule **en clair** : le réseau privé doit être particulièrement sécurisé. |
| Un seul certificat à gérer, au lieu d'un par serveur web. | |
 
### 10.2 Créer la clé privée et le certificat auto-signé
 
```bash
apt install -y openssl
mkdir -p /etc/haproxy/cert
cd /etc/haproxy/cert
 
# Clé privée RSA 4096 bits
openssl genrsa -out privateKey.pem 4096
 
# Certificat auto-signé valable 365 jours
# (le "Common Name" doit idéalement correspondre au nom DNS du site)
openssl req -new -x509 -days 365 -key privateKey.pem -out cert.pem
 
# HAProxy attend le certificat ET la clé dans un seul fichier
cat cert.pem privateKey.pem > sodecaf.pem
 
# Protéger la clé privée
chmod 600 privateKey.pem sodecaf.pem
```
 
### 10.3 Ajouter un frontend HTTPS
 
Dans `/etc/haproxy/haproxy.cfg` :
 
```haproxy
frontend https-in
    bind 172.16.0.13:443 ssl crt /etc/haproxy/cert/sodecaf.pem
    default_backend fermeweb
```
 
```bash
haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl restart haproxy
```
 
Testez avec un navigateur sur **https://172.16.0.13**. Le certificat étant auto-signé, le navigateur affiche un avertissement : acceptez l'exception pour le TP.
 
```bash
curl -k https://172.16.0.13/    # -k : accepte le certificat auto-signé
```
 
### 10.4 Rediriger HTTP vers HTTPS
 
Modifiez le frontend HTTP pour renvoyer automatiquement les clients vers HTTPS :
 
```haproxy
frontend proxypublic
    bind 172.16.0.13:80
    http-request redirect scheme https unless { ssl_fc }
    default_backend fermeweb
```
 
`ssl_fc` est vrai quand la connexion du client est déjà en SSL/TLS. La règle redirige donc **toute requête non chiffrée** vers `https://`.
 
```bash
haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl restart haproxy
curl -I http://172.16.0.13/     # doit renvoyer : HTTP/1.1 302 Found + Location: https://...
```
 
---
 
## 11. Pour aller plus loin : sessions et ACL de niveau 7
 
> Ces parties sont **pour information** dans le sujet.
 
### 11.1 Le problème des sessions
 
Une session HTTP utilise **plusieurs connexions TCP**. Avec un round-robin pur, les requêtes d'un même internaute sont réparties entre les deux serveurs. Les applications qui gardent un contexte en mémoire, comme une authentification, cessent alors de fonctionner : après s'être connecté, l'utilisateur retombe sur le formulaire de connexion, car le serveur a changé.
 
La solution est la **persistance de session** (*sticky sessions*) : toujours renvoyer un utilisateur vers le même serveur, grâce à un **cookie**.
 
> Un **cookie** est une donnée `identifiant=valeur` stockée par le navigateur à la demande du serveur, puis renvoyée avec chaque requête HTTP.
 
### 11.2 Cookie inséré par HAProxy
 
```haproxy
backend fermeweb
    balance roundrobin
    option httpclose
    option httpchk HEAD / HTTP/1.0
    cookie QUELSERVEUR insert indirect
    server web1 192.168.0.1:80 cookie W1 check
    server web2 192.168.0.2:80 cookie W2 check
```
 
- `QUELSERVEUR` est le **nom** du cookie ; `W1` et `W2` sont ses **valeurs** possibles.
Fonctionnement :
 
1. À la première requête, HAProxy choisit un serveur selon l'algorithme (ici round-robin).
2. Il renvoie la page au client en y **ajoutant** le cookie `QUELSERVEUR=W1` ou `W2`.
3. Aux requêtes suivantes, le navigateur renvoie ce cookie.
4. HAProxy lit la valeur et envoie la requête **au même serveur**.
5. Il empêche les caches de mémoriser ce cookie et le masque à l'application (`indirect`).
6. Le cookie est détruit à la fin de la session.
**Et si le serveur tombe ?** HAProxy détecte que le cookie pointe vers un serveur hors service. Il lui donne une nouvelle valeur et redirige l'utilisateur vers un serveur actif. La session en cours est perdue (il faut se reconnecter), mais **le service reste disponible**.
 
### 11.3 Cookie existant dans l'application (`PHPSESSID`)
 
L'application Sodecaf utilise déjà un cookie de session PHP, `PHPSESSID`. HAProxy peut **apprendre** ce cookie : il note quelle valeur a été émise par quel serveur, puis y renvoie les requêtes portant cette valeur. C'est la méthode **la moins intrusive** pour l'application.
 
Syntaxe donnée dans le sujet (anciennes versions d'HAProxy) :
 
```haproxy
appsession <cookie> len <length> timeout <holdtime> [request-learn] [prefix] [mode <path-parameters|query-string>]
 
# Exemple
appsession PHPSESSID len 64 timeout 3h request-learn prefix
```
 
| Paramètre | Rôle |
|---|---|
| `<cookie>` | Nom du cookie applicatif à apprendre. |
| `len` | Nombre maximum de caractères mémorisés et comparés. |
| `timeout` | Délai après lequel une entrée inutilisée est supprimée (ms par défaut). |
| `request-learn` | Apprend aussi le cookie présent dans la **requête** si le serveur ne l'a pas encore envoyé (recommandé). |
| `prefix` | Préfixe la valeur du cookie avec l'identifiant du serveur (retiré avant transmission à l'application). |
 
> [!WARNING]
> **`appsession` a été supprimée à partir d'HAProxy 1.6.** Elle n'existe pas dans la version installée par Debian. Équivalents modernes :
>
> ```haproxy
> # Option 1 : préfixer le cookie applicatif
> backend fermeweb
>     cookie PHPSESSID prefix nocache
>     server web1 192.168.0.1:80 cookie W1 check
>     server web2 192.168.0.2:80 cookie W2 check
> ```
>
> ```haproxy
> # Option 2 : table de persistance (équivalent le plus proche d'appsession)
> backend fermeweb
>     stick-table type string len 64 size 100k expire 3h
>     stick on req.cook(PHPSESSID)
>     stick store-response res.cook(PHPSESSID)
>     server web1 192.168.0.1:80 check
>     server web2 192.168.0.2:80 check
> ```
 
### 11.4 Répartition de niveau 7 avec des ACL
 
On peut dédier un serveur à une partie précise du site, par exemple l'interface d'administration, grâce aux **ACL**. Une ACL se déclare avec au minimum **un nom, un test et une valeur**.
 
```haproxy
frontend proxypublic
    bind 172.16.0.13:80
    acl acces_interface_admin path_beg /gestadm
    use_backend admin if acces_interface_admin
    default_backend fermeweb
 
backend admin
    option httpchk HEAD / HTTP/1.0
    server web3 192.168.0.5:80 check
```
 
- `path_beg /gestadm` est vrai si le chemin de l'URL **commence par** `/gestadm`. Plusieurs chemins peuvent être listés, séparés par des espaces.
- `use_backend admin if …` envoie ces requêtes vers le backend `admin`.
- Toutes les autres URL vont vers le `default_backend`.
---
 
## 12. Lire la page de statistiques
 
La page `http://172.16.0.13/statsHaproxy` affiche un bloc par **frontend** et par **backend**. Chaque serveur y apparaît sur une ligne colorée :
 
| Couleur | État |
|---|---|
| 🟩 Vert | **UP** — serveur actif |
| 🟨 Jaune / orange | En transition (montée ou descente) |
| 🟥 Rouge | **DOWN** — serveur hors service |
| 🟦 Bleu | Serveur de secours (*backup*) actif |
 
Informations utiles :
 
| Colonne | Signification |
|---|---|
| **Sessions — Cur / Max / Total** | Sessions en cours, maximum simultané, total depuis le démarrage. |
| **Bytes — In / Out** | Volume de données échangé avec chaque serveur. |
| **Status** | `UP` / `DOWN` et durée depuis le dernier changement d'état. |
| **LastChk** | Résultat du dernier *health check*. |
| **Wght** | Poids du serveur (`weight`). |
| **Chk / Dwn / Dwntme** | Checks échoués, nombre de passages en DOWN, durée totale d'indisponibilité. |
 
**Exemple d'interprétation (annexe 6 du sujet)** : un backend avec 49 sessions au total, dont 22 pour web1, 4 pour web2 et 21 pour web3. Le faible nombre de web2 s'explique par sa panne : après **2 checks échoués**, il a été déclaré DOWN. Même après son redémarrage, l'historique de l'indisponibilité reste visible (par exemple « hors service pendant 6 min, UP depuis 5 min 36 s »), ce qui est très utile pour un administrateur.
 
---
 
## 13. Aide-mémoire Docker (VM du cluster)
 
```bash
# Inventaire
docker ps -a                     # tous les conteneurs (actifs ou non)
docker image ls                  # images disponibles
 
# Démarrage / arrêt
docker start srv-web1 srv-web2
docker stop  srv-web1 srv-web2
docker update --restart always srv-web1 srv-web2   # redémarrage automatique
 
# Shell et commandes dans un conteneur
docker exec -it srv-web1 bash
docker exec srv-web1 crm status
docker exec srv-web2 ip a
 
# Copie de fichiers hôte <-> conteneur
docker cp srv-web1:/var/www/sodecaf/sodecaf.html ./sodecaf.html
docker cp ./sodecaf.html srv-web2:/var/www/sodecaf/sodecaf.html
 
# Diagnostic
docker logs srv-web1
docker inspect srv-web1
docker network inspect cluster-web
```
 
---
 
## 14. Configuration finale complète
 
Fichier `/etc/haproxy/haproxy.cfg` à la fin du TP : frontend/backend, pondération 3 : 1, HTTPS avec redirection et statistiques.
 
```haproxy
#---------------------------------------------------------------------
# Paramètres globaux
#---------------------------------------------------------------------
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    user haproxy
    group haproxy
    daemon
 
#---------------------------------------------------------------------
# Valeurs par défaut
#---------------------------------------------------------------------
defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    timeout connect 5000
    timeout client  50000
    timeout server  50000
    errorfile 400 /etc/haproxy/errors/400.http
    errorfile 403 /etc/haproxy/errors/403.http
    errorfile 408 /etc/haproxy/errors/408.http
    errorfile 500 /etc/haproxy/errors/500.http
    errorfile 502 /etc/haproxy/errors/502.http
    errorfile 503 /etc/haproxy/errors/503.http
    errorfile 504 /etc/haproxy/errors/504.http
 
#---------------------------------------------------------------------
# Frontend HTTP : redirige tout vers HTTPS
#---------------------------------------------------------------------
frontend proxypublic
    bind 172.16.0.13:80
    http-request redirect scheme https unless { ssl_fc }
    default_backend fermeweb
 
#---------------------------------------------------------------------
# Frontend HTTPS : terminaison SSL
#---------------------------------------------------------------------
frontend https-in
    bind 172.16.0.13:443 ssl crt /etc/haproxy/cert/sodecaf.pem
    default_backend fermeweb
 
#---------------------------------------------------------------------
# Backend : ferme web SODECAF (srv-web2 3x moins puissant)
#---------------------------------------------------------------------
backend fermeweb
    balance roundrobin
    option httpclose
    option httpchk HEAD / HTTP/1.0
    server web1 192.168.0.1:80 weight 150 check   # srv-web1 — À ADAPTER
    server web2 192.168.0.2:80 weight 50  check   # srv-web2 — À ADAPTER
    stats uri /statsHaproxy
    stats auth root:Btssio2017
    stats refresh 30s
```
 
> [!NOTE]
> Avec la redirection HTTP → HTTPS, la page de statistiques s'ouvre sur **https://172.16.0.13/statsHaproxy**.
 
---
 
## 15. Dépannage
 
| Symptôme | Cause probable | Solution |
|---|---|---|
| `haproxy` ne démarre pas : *cannot bind socket* | Un autre service écoute déjà sur le port 80 ou 443, ou l'IP du `bind` n'existe pas sur la machine. | `ss -tlnp \| grep -E ':80\|:443'`, arrêter Apache/Nginx, vérifier l'IP avec `ip a`. |
| `503 Service Unavailable` | Pas de `default_backend`, ou tous les serveurs sont DOWN. | Vérifier `default_backend` ; consulter la page de stats ; tester `curl -I http://<IP_serveur>/` depuis HAProxy. |
| Serveurs toujours en DOWN | Le check `HEAD /` échoue (mauvaise IP, port, pare-feu, Apache arrêté). | `curl -I http://192.168.0.x/` depuis HAProxy ; `docker exec srv-web1 crm status`. |
| La page n'alterne pas entre Accueil1 et Accueil2 | Cache navigateur ou *keep-alive*. | Ctrl + F5, `curl`, vérifier `option httpclose`. |
| Deux sections écoutent sur le même port | L'ancienne section `listen` est toujours présente. | Supprimer ou commenter `listen httpProxy`. |
| Erreur `unknown keyword 'appsession'` | Directive supprimée depuis HAProxy 1.6. | Utiliser `cookie … prefix` ou `stick-table` ([§11.3](#113-cookie-existant-dans-lapplication-phpsessid)). |
| Erreur au chargement du certificat | Le `.pem` ne contient pas le certificat **et** la clé, ou les droits sont incorrects. | Recréer `sodecaf.pem` avec `cat cert.pem privateKey.pem`. |
| Le nom du site ne répond pas | Le DNS pointe encore vers l'ancienne IP virtuelle. | `dig www.sodecaf.local +short` ; vérifier le serial de la zone et le cache client. |
 
Commandes utiles :
 
```bash
haproxy -c -f /etc/haproxy/haproxy.cfg   # vérifier la syntaxe
systemctl reload haproxy                 # recharger sans couper les connexions
systemctl restart haproxy                # redémarrer
journalctl -u haproxy -f                 # suivre les logs du service
ss -tlnp | grep haproxy                  # ports en écoute
```
 
---
 
## 16. Remarques et corrections par rapport au sujet
 
Quelques coquilles ou éléments obsolètes ont été relevés dans le document d'origine et **corrigés dans cette documentation** :
 
| Dans le sujet | Correction | Raison |
|---|---|---|
| `apt-get update & apt-get install haproxy` | `apt-get update && apt-get install haproxy` | `&` lance la première commande en arrière-plan ; `&&` attend qu'elle réussisse. |
| `Bind 172.17.0.13:80` (annexe 3) | `bind 172.16.0.13:80` | Mauvaise IP (172.**17**) et mot-clé en minuscules. |
| `bind 172.16.0.13 :80` (annexe 5) | `bind 172.16.0.13:80` | Pas d'espace entre l'IP et le port. |
| `option httpchck` (texte de l'annexe 2) | `option httpchk` | Faute de frappe. |
| `crm configure delete servweb` vs « groupe serweb » | Utiliser le nom réel du groupe (`crm configure show`). | Incohérence de nommage dans le sujet. |
| Annexe 4 : serveur « 2 fois » moins puissant | Le travail demandé porte sur un serveur **3 fois** moins puissant → ratio 3 : 1. | L'annexe ne donne que l'exemple 2 : 1. |
| Logs dans `/var/log/messages` | Sur Debian récent : `/var/log/haproxy.log` (via rsyslog) ou `journalctl -u haproxy`. | Dépend de la distribution. |
| `appsession` | `cookie … prefix` ou `stick-table` | Directive supprimée depuis HAProxy 1.6. |
| Documentation HAProxy 1.4 | Utiliser la documentation de votre version (`haproxy -v`). | Version très ancienne. |
 
---
 
## 17. Références
 
- Documentation officielle HAProxy (configuration) : <https://docs.haproxy.org/>
- Documentation HAProxy par version (dconv) : <https://cbonte.github.io/haproxy-dconv/>
- Répartition de charge — Wikipédia : <https://fr.wikipedia.org/wiki/R%C3%A9partition_de_charge>
- Pacemaker / `crm` (ClusterLabs) : <https://clusterlabs.org/>
- MariaDB — `auto_increment_increment` / `auto_increment_offset` : <https://mariadb.com/kb/en/replication-and-binary-log-system-variables/>
---
 
<sub>Documentation rédigée à partir du sujet **B2-Act5-TP1 — Répartition de charge HAProxy** (BTS SIO, bloc 2).</sub>
 
