# 🌐 Mise en place d'un serveur DNS BIND9 – SODECAF

> **BTS SIO – Bloc 2 – B2-ACT3-TP1** · Durée estimée : **4 h**
>
> Déploiement d'une infrastructure DNS redondante (**primaire + secondaire**) sous **Debian 13** avec **BIND9** pour le domaine `sodecaf.fr`.

![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![BIND9](https://img.shields.io/badge/BIND-9-blue)
![Domaine](https://img.shields.io/badge/domaine-sodecaf.fr-green)
![Réseau](https://img.shields.io/badge/réseau-172.16.0.0%2F24-lightgrey)

---

## 📑 Sommaire

1. [Contexte](#-contexte)
2. [Architecture](#-architecture)
3. [Rappels théoriques sur le DNS](#-rappels-théoriques-sur-le-dns)
4. [Prérequis](#-prérequis)
5. [Étape 1 – Préparation de srv-dns1](#-étape-1--préparation-de-srv-dns1)
6. [Étape 2 – Clonage en srv-dns2](#-étape-2--clonage-en-srv-dns2)
7. [Étape 3 – Configuration de BIND9 (primaire)](#-étape-3--configuration-de-bind9-sur-le-serveur-primaire)
8. [Étape 4 – Fichiers de zone](#-étape-4--fichiers-de-zone)
9. [Étape 5 – Serveur secondaire](#-étape-5--configuration-du-serveur-secondaire)
10. [Étape 6 – Redirection (forwarders)](#-étape-6--redirection-des-requêtes-non-résolues-forwarders)
11. [Tests et validation](#-tests-et-validation)
12. [Dépannage](#-dépannage)
13. [Référence : enregistrements et options](#-référence)
14. [Checklist finale](#-checklist-finale)

---

## 📌 Contexte

L'entreprise **SODECAF** souhaite disposer de **deux serveurs DNS internes** :

- un serveur **primaire** (`srv-dns1`), qui détient les fichiers de zone de référence ;
- un serveur **secondaire** (`srv-dns2`), qui en reçoit une copie par **transfert de zone**.

Toutes les requêtes DNS des postes de l'entreprise passent par l'un de ces deux serveurs. Les noms qui n'appartiennent pas à `sodecaf.fr` (ex. `www.google.fr`) sont **redirigés** vers le DNS de la section SIO (`172.17.0.1`).

### Objectifs

- [ ] Installer BIND9 sur deux VM Debian
- [ ] Créer la zone directe `sodecaf.fr` et la zone inverse `0.16.172.in-addr.arpa`
- [ ] Publier au minimum l'enregistrement `www.sodecaf.fr`
- [ ] Mettre en place le transfert de zone vers le secondaire
- [ ] Rediriger les requêtes externes vers `172.17.0.1`
- [ ] Valider avec `nslookup` (Windows) et `dig` (Linux)

---

## 🗺 Architecture

```mermaid
flowchart TB
    subgraph LAN["LAN SODECAF – 172.16.0.0/24"]
        DNS1["🖥 srv-dns1<br/>Debian 13<br/>DNS primaire<br/>172.16.0.3"]
        DNS2["🖥 srv-dns2<br/>Debian 13<br/>DNS secondaire<br/>172.16.0.4"]
        WEB1["🌍 SRV-WEB1<br/>Debian 13<br/>172.16.0.10"]
        WEB2["🌍 SRV-WEB2<br/>Debian 13<br/>172.16.0.11"]
        VIP(["IP virtuelle www.sodecaf.fr<br/>172.16.0.12"])
        CLI["💻 PC-client<br/>Windows<br/>172.16.0.20"]
    end
    SIO["DNS SIO<br/>172.17.0.1"]

    DNS1 -- "transfert de zone (AXFR)" --> DNS2
    WEB1 --- VIP
    WEB2 --- VIP
    CLI -- "requêtes DNS" --> DNS1
    CLI -. "si primaire HS" .-> DNS2
    DNS1 -- "forwarders" --> SIO
    DNS2 -- "forwarders" --> SIO
```

### Plan d'adressage

| Machine      | Rôle                         | Système    | Adresse IP      |
|--------------|------------------------------|------------|-----------------|
| `srv-dns1`   | DNS primaire (maître)        | Debian 13  | `172.16.0.3/24` |
| `srv-dns2`   | DNS secondaire (esclave)     | Debian 13  | `172.16.0.4/24` |
| `SRV-WEB1`   | Serveur web                  | Debian 13  | `172.16.0.10/24`|
| `SRV-WEB2`   | Serveur web                  | Debian 13  | `172.16.0.11/24`|
| *(VIP)*      | IP virtuelle `www.sodecaf.fr`| —          | `172.16.0.12`   |
| `PC-client`  | Poste de test                | Windows    | `172.16.0.20/24`|
| DNS SIO      | Redirecteur (forwarder)      | —          | `172.17.0.1`    |

Côté client : **DNS préféré** `172.16.0.3`, **DNS auxiliaire** `172.16.0.4`.

### Ressources fournies

- `debian13.ova` – machine virtuelle de base
- `B2-Act3-TP1 Mise en place d'un DNS.pdf` – sujet du TP
- `Comprendre le DNS en 5 minutes.mp4` – vidéo de rappel

---

## 📚 Rappels théoriques sur le DNS

### Rôle

Le **DNS** (*Domain Name System*) traduit un **FQDN** (nom pleinement qualifié, ex. `www.sodecaf.fr.`) en **adresse IP**, et inversement. Seule l'adresse IP permet de communiquer sur le réseau : cette traduction est donc indispensable.

### Une arborescence hiérarchique et décentralisée

```
                         . (racine – 13 serveurs racines)
          ┌──────────────┼──────────────┐
         fr             com            org          ← TLD (domaines de 1er niveau)
     ┌────┴────┐                    ┌───┴────┐
  education  sodecaf            reseaucerta debian ← domaines de 2e niveau
     │          │
  educnet      www                                 ← sous-domaines / hôtes
     │
  serveurWeb
```

- Chaque **nœud** est identifié par un label (`fr`, `sodecaf`, `www`…).
- Un serveur de noms gère une **zone d'autorité** : il est responsable des noms qu'elle contient.
- Les données d'une zone sont stockées dans un **fichier de zone**, composé d'objets appelés **RR** (*Resource Records*).
- Une zone peut **déléguer** un sous-domaine à un autre serveur (enregistrement `NS` + `A` dans la zone parente).

### Exemple de résolution

Pour résoudre `serveurWeb.educnet.education.fr` :

1. La **racine** ne connaît pas l'hôte, mais sait qui gère `fr`.
2. Le serveur de `fr` connaît la délégation vers `education.fr`.
3. Le serveur de `education.fr` connaît la délégation vers `educnet.education.fr`.
4. Le serveur de `educnet.education.fr` possède l'enregistrement `A` de `serveurWeb` et répond.

### Modes de résolution

| Mode        | Fonctionnement |
|-------------|----------------|
| **Récursif**| Le client interroge un serveur qui se charge de **toute** la résolution (en interrogeant d'autres serveurs si besoin) et renvoie la réponse finale. |
| **Itératif**| Le serveur répond s'il fait autorité ; sinon, il renvoie une **référence** vers un autre serveur, et le demandeur poursuit lui-même la résolution. |

> 🔒 **Bonne pratique** : n'autoriser la récursivité que pour les clients du réseau interne (`allow-recursion`).

### Zone inverse (`in-addr.arpa`)

La résolution inverse retrouve un **nom à partir d'une IP**. Le réseau s'écrit à l'envers, suivi de `.in-addr.arpa` :

| Réseau             | Zone inverse                |
|--------------------|-----------------------------|
| `192.168.1.0/24`   | `1.168.192.in-addr.arpa`    |
| **`172.16.0.0/24`**| **`0.16.172.in-addr.arpa`** |

---

## ✅ Prérequis

- Un hyperviseur (VirtualBox, VMware, Proxmox…) avec la VM `debian13.ova`
- Les VM sur le **même réseau** (`172.16.0.0/24`)
- Un accès `root` (ou `sudo`) sur les VM Debian
- Un client Windows (et idéalement un client Linux) pour les tests
- Les serveurs web `SRV-WEB1` / `SRV-WEB2` déjà en place (pour le test final)

---

## 🛠 Étape 1 – Préparation de srv-dns1

### 1.1 Import et renommage de la VM

Importer `debian13.ova` dans l'hyperviseur et nommer la VM **`srv-dns1`**. Renommer aussi l'hôte dans le système :

```bash
hostnamectl set-hostname srv-dns1
nano /etc/hosts        # remplacer l'ancien nom par srv-dns1 sur la ligne 127.0.1.1
```

### 1.2 Adresse IP statique

Repérer le nom de l'interface :

```bash
ip a
```

Éditer `/etc/network/interfaces` (adapter `ens33` au nom réel de l'interface) :

```ini
# /etc/network/interfaces
auto lo
iface lo inet loopback

auto ens33
iface ens33 inet static
    address 172.16.0.3/24
    gateway 172.16.0.254      # à adapter à la passerelle de votre réseau
```

Appliquer :

```bash
systemctl restart networking
ip a show ens33
```

### 1.3 Installation de BIND9

```bash
apt update && apt upgrade -y
apt install -y bind9 bind9-utils bind9-dnsutils
systemctl status named
```

> ℹ️ Sur les Debian récentes, le service s'appelle `named` ; `bind9` reste un alias. Les commandes `systemctl restart bind9` et `systemctl restart named` sont équivalentes.

---

## 🧬 Étape 2 – Clonage en srv-dns2

1. **Éteindre** `srv-dns1`, puis le **cloner** (clone complet, avec **nouvelles adresses MAC**).
2. Nommer le clone **`srv-dns2`**.
3. Dans le clone :

```bash
hostnamectl set-hostname srv-dns2
nano /etc/hosts                 # 127.0.1.1  srv-dns2
nano /etc/network/interfaces    # address 172.16.0.4/24
systemctl restart networking
```

4. Vérifier que les deux serveurs se joignent :

```bash
ping -c 3 172.16.0.3   # depuis srv-dns2
```

---

## ⚙ Étape 3 – Configuration de BIND9 sur le serveur primaire

### Organisation des fichiers

| Fichier / répertoire                    | Rôle |
|-----------------------------------------|------|
| `/etc/bind/named.conf`                  | Fichier principal ; **ne fait qu'inclure** les 3 fichiers suivants. Ne pas le modifier. |
| `/etc/bind/named.conf.options`          | Options globales (répertoire de travail, récursivité, forwarders…) |
| `/etc/bind/named.conf.local`            | **Déclaration de vos zones** (primaires et secondaires) |
| `/etc/bind/named.conf.default-zones`    | Zones par défaut : racine, `localhost`, zones inverses RFC 1912 |
| `/usr/share/dns/root.hints`             | Liste des serveurs racines (zone `.` de type `hint`) |
| `/etc/bind/db.local`, `db.127`, `db.0`, `db.255` | Zones par défaut (localhost et broadcast) |
| `/var/cache/bind/`                      | **Répertoire de travail** : c'est ici que l'on crée nos fichiers de zone |

### 3.1 Déclaration des zones – `named.conf.local`

```c
// /etc/bind/named.conf.local – srv-dns1 (PRIMAIRE)

// Zone directe
zone "sodecaf.fr" {
    type master;                       // ou "primary"
    file "db.sodecaf.fr";              // chemin relatif à /var/cache/bind
    allow-transfer { 172.16.0.4; };    // seul le secondaire peut copier la zone
    notify yes;                        // prévenir le secondaire à chaque modification
};

// Zone inverse
zone "0.16.172.in-addr.arpa" {
    type master;
    file "db.172.16.0.rev";
    allow-transfer { 172.16.0.4; };
    notify yes;
};
```

> 💡 Les chemins sont **relatifs** au répertoire défini par la directive `directory` de `named.conf.options` (`/var/cache/bind`).

### 3.2 Options globales – `named.conf.options`

Version de base (les *forwarders* sont ajoutés à l'[étape 6](#-étape-6--redirection-des-requêtes-non-résolues-forwarders)) :

```c
// /etc/bind/named.conf.options
options {
    directory "/var/cache/bind";

    // Qui peut interroger le serveur
    allow-query { localhost; 172.16.0.0/24; };

    // Récursivité réservée au réseau interne
    recursion yes;
    allow-recursion { localhost; 172.16.0.0/24; };

    dnssec-validation auto;
    listen-on-v6 { any; };
};
```

### 3.3 Vérification de la syntaxe

```bash
named-checkconf            # aucune sortie = aucune erreur
```

---

## 📄 Étape 4 – Fichiers de zone

Les fichiers sont créés dans **`/var/cache/bind/`**.

### 4.1 Zone directe – `/var/cache/bind/db.sodecaf.fr`

```dns
; Fichier de zone directe pour sodecaf.fr
$TTL 86400
@       IN  SOA  srv-dns1.sodecaf.fr. hostmaster.sodecaf.fr. (
                 2026120201  ; Serial   (AAAAMMJJxx – à incrémenter à chaque modif)
                 86400       ; Refresh  (1 jour)
                 21600       ; Retry    (6 h)
                 3600000     ; Expire   (~41 jours)
                 3600 )      ; Negative cache TTL (1 h)

; Serveurs de noms faisant autorité
@           IN  NS     srv-dns1.sodecaf.fr.
@           IN  NS     srv-dns2.sodecaf.fr.

; Serveurs DNS
srv-dns1    IN  A      172.16.0.3
srv-dns2    IN  A      172.16.0.4

; Serveurs web
srv-web1    IN  A      172.16.0.10
srv-web2    IN  A      172.16.0.11
www         IN  A      172.16.0.12   ; IP virtuelle partagée par SRV-WEB1/SRV-WEB2

; Poste client
pc-client   IN  A      172.16.0.20

; Alias (facultatif)
ns1         IN  CNAME  srv-dns1
ns2         IN  CNAME  srv-dns2
```

### 4.2 Zone inverse – `/var/cache/bind/db.172.16.0.rev`

```dns
; Fichier de zone inverse pour 172.16.0.0/24
$TTL 86400
@       IN  SOA  srv-dns1.sodecaf.fr. hostmaster.sodecaf.fr. (
                 2026120201  ; Serial
                 86400       ; Refresh
                 21600       ; Retry
                 3600000     ; Expire
                 3600 )      ; Negative cache TTL

@       IN  NS   srv-dns1.sodecaf.fr.
@       IN  NS   srv-dns2.sodecaf.fr.

3       IN  PTR  srv-dns1.sodecaf.fr.
4       IN  PTR  srv-dns2.sodecaf.fr.
10      IN  PTR  srv-web1.sodecaf.fr.
11      IN  PTR  srv-web2.sodecaf.fr.
12      IN  PTR  www.sodecaf.fr.
20      IN  PTR  pc-client.sodecaf.fr.
```

> ⚠️ **Le point final est essentiel** : `srv-dns1.sodecaf.fr.` est un FQDN absolu. Sans le point, BIND ajoute le nom de la zone et produit `srv-dns1.sodecaf.fr.sodecaf.fr.`

### 4.3 Vérification et rechargement

```bash
named-checkzone sodecaf.fr /var/cache/bind/db.sodecaf.fr
named-checkzone 0.16.172.in-addr.arpa /var/cache/bind/db.172.16.0.rev
named-checkconf
systemctl restart named
journalctl -u named -n 30 --no-pager
```

> Ne vous fiez pas qu'au `OK` final de `named-checkzone` : lisez aussi les lignes qui le précèdent.

### 4.4 Structure du SOA expliquée

| Champ        | Valeur dans le TP | Signification |
|--------------|-------------------|---------------|
| MNAME        | `srv-dns1.sodecaf.fr.` | Serveur primaire de la zone |
| RNAME        | `hostmaster.sodecaf.fr.` | Mél de l'administrateur (`@` remplacé par `.`) |
| **Serial**   | `2026120201` | Version de la zone (format `AAAAMMJJxx`). **À incrémenter à chaque modification.** |
| **Refresh**  | `86400` | Intervalle auquel le secondaire vérifie le serial du primaire |
| **Retry**    | `21600` | Délai avant nouvelle tentative si le primaire ne répond pas |
| **Expire**   | `3600000` | Durée au bout de laquelle le secondaire abandonne la zone sans contact avec le primaire |
| Negative TTL | `3600` | Durée de mise en cache d'une réponse négative (NXDOMAIN) |

---

## 🔁 Étape 5 – Configuration du serveur secondaire

### Principe

Le secondaire **ne gère pas** les données : il les **copie** depuis le primaire (transfert de zone **AXFR**). Il fait toutefois autorité sur la zone. Cela apporte de la **tolérance aux pannes** et répartit la charge.

La mise à jour du secondaire se déclenche :
- **à réception d'une notification** du primaire (`notify yes`, actif par défaut) — mise à jour immédiate ;
- ou **périodiquement**, selon la valeur `refresh` du SOA : si le serial du primaire est supérieur, le transfert a lieu.

```mermaid
sequenceDiagram
    participant P as srv-dns1 (primaire)
    participant S as srv-dns2 (secondaire)
    Note over P: Modif. du fichier de zone<br/>+ incrément du serial
    P->>S: NOTIFY (zone modifiée)
    S->>P: Requête SOA (quel serial ?)
    P-->>S: SOA serial 2026120202
    Note over S: serial distant > serial local
    S->>P: AXFR (transfert de zone)
    P-->>S: Contenu complet de la zone
    Note over S: Écriture dans /var/cache/bind/slave/
```

### 5.1 Prérequis côté primaire (déjà fait)

- `allow-transfer { 172.16.0.4; };` dans chaque zone de `named.conf.local`
- un enregistrement **`NS` pour le secondaire** dans chaque fichier de zone (`notify` n'envoie de notification qu'aux serveurs listés en `NS`)

### 5.2 Répertoire des zones secondaires (sur srv-dns2)

Le démon `named` s'exécute sous l'utilisateur/groupe **`bind`** : il doit pouvoir écrire les zones reçues.

```bash
mkdir /var/cache/bind/slave
chgrp bind /var/cache/bind/slave
chmod g+w  /var/cache/bind/slave
ls -ld /var/cache/bind/slave     # drwxrwxr-x root bind ...
```

> Ranger les zones secondaires dans `slave/` permet de les identifier facilement et de limiter les droits d'écriture du groupe `bind` à ce seul répertoire.

### 5.3 Déclaration des zones – `named.conf.local` (srv-dns2)

> Le clone contient éventuellement la configuration du primaire : **remplacer** son contenu.

```c
// /etc/bind/named.conf.local – srv-dns2 (SECONDAIRE)

zone "sodecaf.fr" {
    type slave;                        // ou "secondary"
    file "slave/db.sodecaf.fr";
    masters { 172.16.0.3; };           // ou "primaries"
};

zone "0.16.172.in-addr.arpa" {
    type slave;
    file "slave/db.172.16.0.rev";
    masters { 172.16.0.3; };
};
```

Les options globales (`named.conf.options`) sont identiques à celles du primaire.

### 5.4 Démarrage et contrôle du transfert

```bash
named-checkconf
systemctl restart named
journalctl -u named -f          # suivre les logs en direct
ls -l /var/cache/bind/slave/    # les fichiers de zone doivent apparaître
```

Logs attendus **sur le secondaire** :

```
zone sodecaf.fr/IN: Transfer started.
transfer of 'sodecaf.fr/IN' from 172.16.0.3#53: connected using 172.16.0.4#...
zone sodecaf.fr/IN: transferred serial 2026120201
transfer of 'sodecaf.fr/IN' from 172.16.0.3#53: Transfer completed: ...
```

Logs attendus **sur le primaire** :

```
client @0x... 172.16.0.4#...: transfer of 'sodecaf.fr/IN': AXFR started
client @0x... 172.16.0.4#...: transfer of 'sodecaf.fr/IN': AXFR ended
```

> ℹ️ Avec BIND récent, les fichiers transférés sont enregistrés au **format binaire** (`raw`) : leur contenu n'est pas lisible avec `cat`, c'est normal. Pour obtenir une copie lisible : `named-compilezone -f raw -F text -o - sodecaf.fr /var/cache/bind/slave/db.sodecaf.fr`, ou ajouter `masterfile-format text;` dans la déclaration de zone.

---

## ↪ Étape 6 – Redirection des requêtes non résolues (forwarders)

Les noms extérieurs à la SODECAF (ex. `www.google.fr`) sont transmis au **DNS de SIO (`172.17.0.1`)**. À faire sur **les deux serveurs** :

```c
// /etc/bind/named.conf.options
options {
    directory "/var/cache/bind";

    // Redirection des requêtes que le serveur ne sait pas résoudre
    forwarders {
        172.17.0.1;
    };
    forward only;      // "first" : tente une résolution par lui-même si le forwarder échoue

    allow-query { localhost; 172.16.0.0/24; };

    recursion yes;
    allow-recursion { localhost; 172.16.0.0/24; };

    // Désactivation de la validation DNSSEC (utile en TP si le forwarder ne la prend pas en charge)
    dnssec-validation no;

    listen-on-v6 { any; };
};
```

```bash
named-checkconf && systemctl restart named
```

> ⚠️ **Debian 13 / BIND 9.18+** : l'option `dnssec-enable` a été **supprimée**. Si elle figure dans le fichier, `named-checkconf` renvoie une erreur et le service ne démarre pas. Seule `dnssec-validation` subsiste.

| Option | Effet |
|--------|-------|
| `forward first` | Interroge d'abord les forwarders, puis tente la résolution elle-même (via les serveurs racines) en cas d'échec |
| `forward only`  | N'interroge **que** les forwarders ; en cas d'échec, pas d'autre tentative |

---

## 🧪 Tests et validation

### Configuration du client

**Windows** – Paramètres de la carte réseau → IPv4 :
- IP : `172.16.0.20` / masque `255.255.255.0`
- DNS préféré : `172.16.0.3`
- DNS auxiliaire : `172.16.0.4`

```powershell
ipconfig /flushdns
ipconfig /all
```

**Linux** – `/etc/resolv.conf` :

```
search sodecaf.fr
nameserver 172.16.0.3
nameserver 172.16.0.4
```

### Batterie 1 – Le service a-t-il bien démarré ?

> Même avec une erreur dans un fichier de zone, BIND peut **sembler** démarrer correctement : il faut **lire les logs**.

```bash
named-checkconf
named-checkzone sodecaf.fr /var/cache/bind/db.sodecaf.fr
systemctl status named
journalctl -u named -n 50 --no-pager
```

> 💡 Debian 13 n'installe plus `rsyslog` par défaut : `/var/log/syslog` peut ne pas exister. Utiliser `journalctl -u named -f` (équivalent de `tail -f /var/log/syslog`).

### Batterie 2 – Résolution des noms

**Client Windows (`nslookup`)**

```powershell
nslookup www.sodecaf.fr
nslookup www.sodecaf.fr 172.16.0.4      # interroger explicitement le secondaire
nslookup 172.16.0.12                    # résolution inverse
nslookup -type=NS sodecaf.fr
nslookup -type=SOA sodecaf.fr
nslookup www.google.fr                  # via le forwarder
```

**Client Linux (`dig`)**

```bash
dig www.sodecaf.fr
dig @172.16.0.4 www.sodecaf.fr          # secondaire
dig -x 172.16.0.12                      # inverse
dig sodecaf.fr NS
dig sodecaf.fr SOA +short
dig www.google.fr                       # forwarder
dig +trace www.sodecaf.fr               # parcours depuis la racine
```

### Lire une réponse `dig`

```
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 26702
;; flags: qr aa rd ra; QUERY: 1, ANSWER: 1, AUTHORITY: 2, ADDITIONAL: 2
```

| Élément | Signification |
|---------|---------------|
| `status: NOERROR`  | Requête réussie |
| `status: NXDOMAIN` | Le nom n'existe pas dans la zone |
| `status: SERVFAIL` | Échec du serveur (souvent mauvais démarrage ou serveur récursif injoignable) |
| `status: REFUSED`  | Requête refusée (ACL `allow-query` / `allow-recursion`) |
| *NODATA* (`NOERROR` + `ANSWER: 0`) | Le nom existe, mais pas pour le type demandé |
| flag `aa` | Réponse **autoritaire** (le serveur gère la zone) |
| flag `ra` | Le serveur accepte la **récursivité** |
| `QUESTION SECTION` | Rappel de la requête |
| `ANSWER SECTION` | La réponse |
| `AUTHORITY SECTION` | Serveurs faisant autorité sur la zone |
| `ADDITIONAL SECTION` | IP de ces serveurs |
| `Query time` | Temps de réponse (≈ 0 ms → réponse probablement en cache) |
| `SERVER` | IP du serveur DNS qui a répondu |

### Batterie 3 – Contrôle de la récursivité

Depuis un poste **hors du réseau** `172.16.0.0/24`, une requête récursive doit être refusée :

```
;; ->>HEADER<<- opcode: QUERY, status: REFUSED
;; flags: qr rd;                      ← absence du flag "ra"
;; WARNING: recursion requested but not available
```

Depuis le réseau interne, la même requête renvoie `NOERROR` avec le flag `ra`.

### Batterie 4 – Transfert de zone et redondance

1. Sur le primaire, ajouter un enregistrement (ex. `test IN A 172.16.0.99`) et **incrémenter le serial**.
2. Recharger : `rndc reload sodecaf.fr`
3. Consulter les logs des deux serveurs (AXFR / *Transfer completed*).
4. Vérifier : `dig @172.16.0.4 test.sodecaf.fr`
5. **Arrêter le primaire** (`systemctl stop named`) et vérifier que le client résout toujours `www.sodecaf.fr` grâce au secondaire.

### Batterie 5 – Accès au serveur web

Depuis le client :

```powershell
ping www.sodecaf.fr
```

puis ouvrir `http://www.sodecaf.fr` dans un navigateur : la page de SRV-WEB1/SRV-WEB2 doit s'afficher.

---

## 🩺 Dépannage

### Erreurs fréquentes

| Symptôme | Cause probable | Solution |
|----------|----------------|----------|
| `loading from master file ... failed: file not found` | Chemin du fichier de zone incorrect | Vérifier `file` dans `named.conf.local` et l'emplacement dans `/var/cache/bind` |
| `failed: unexpected end of input` | Erreur de syntaxe dans la zone (souvent parenthèse du SOA) | `named-checkzone <zone> <fichier>` |
| Nom résolu en `xxx.sodecaf.fr.sodecaf.fr` | **Point final** oublié sur un FQDN | Terminer les FQDN par `.` |
| `named-checkconf` en erreur | `;` manquant, accolade non fermée, option obsolète (`dnssec-enable`) | Corriger la ligne indiquée |
| `dumping master file: .../slave/tmp-...: open: permission denied` | Le groupe `bind` ne peut pas écrire dans `slave/` | `chgrp bind /var/cache/bind/slave && chmod g+w /var/cache/bind/slave` |
| Le secondaire ne se met pas à jour | Serial non incrémenté / pas de `NS` pour le secondaire / `allow-transfer` absent | Incrémenter le serial, vérifier les `NS` et l'ACL |
| `status: REFUSED` depuis le client | Client hors des ACL `allow-query` / `allow-recursion` | Ajouter son réseau dans les ACL |
| `SERVFAIL` sur les noms externes | Forwarder injoignable ou validation DNSSEC en échec | Tester `dig @172.17.0.1 www.google.fr`, essayer `dnssec-validation no;` |
| Ancienne réponse renvoyée | Cache DNS | `rndc flush` (serveur), `ipconfig /flushdns` (Windows) |

### Commandes utiles

```bash
named-checkconf                         # syntaxe des fichiers de configuration
named-checkzone <zone> <fichier>        # syntaxe d'un fichier de zone
systemctl restart named                 # redémarrage complet
rndc reload                             # relecture de la config et des zones
rndc reload sodecaf.fr                  # relecture d'une seule zone
rndc retransfer sodecaf.fr              # (secondaire) forcer un nouveau transfert
rndc flush                              # vider le cache
rndc status                             # état du serveur
journalctl -u named -f                  # logs en direct
ss -tulpn | grep :53                    # vérifier l'écoute sur le port 53
```

> 💡 Activer la coloration syntaxique dans vim : décommenter `syntax on` dans `/etc/vim/vimrc`.

---

## 📖 Référence

### Format d'un enregistrement (RR)

```
[nom]   [ttl]   [classe]   type   données
www     86400   IN         A      172.16.0.12
```

| Champ | Description |
|-------|-------------|
| `nom`    | Nom concerné. `@` = nom de la zone (ou `$ORIGIN`). Omis = même nom que l'enregistrement précédent. |
| `ttl`    | Durée de mise en cache en secondes. Omis = valeur de `$TTL`. |
| `classe` | `IN` (Internet) pour les adresses IP. |
| `type`   | Type de l'enregistrement (voir ci-dessous). |
| `données`| Valeur, qui dépend du type. |

### Types d'enregistrements

| Type    | Rôle | Exemple |
|---------|------|---------|
| `SOA`   | Caractéristiques de la zone (obligatoire, en premier) | `@ IN SOA srv-dns1.sodecaf.fr. hostmaster.sodecaf.fr. (...)` |
| `NS`    | Serveur de noms faisant autorité | `@ IN NS srv-dns1.sodecaf.fr.` |
| `A`     | Nom → adresse IPv4 | `www IN A 172.16.0.12` |
| `AAAA`  | Nom → adresse IPv6 | `@ IN AAAA ::1` |
| `PTR`   | Adresse IP → nom (zone inverse) | `12 IN PTR www.sodecaf.fr.` |
| `CNAME` | Alias vers un nom canonique | `ns1 IN CNAME srv-dns1` |
| `MX`    | Serveur de messagerie (ne doit **pas** pointer vers un CNAME) | `@ IN MX 10 servmail` |

### Directives des fichiers de zone

| Directive  | Rôle |
|------------|------|
| `$TTL`     | TTL par défaut (**obligatoire** avec BIND9) |
| `$ORIGIN`  | Domaine ajouté aux noms relatifs (par défaut : nom de la zone) |
| `$INCLUDE` | Inclusion d'un autre fichier |

### Délégation d'un sous-domaine

Dans la zone parente, déclarer le serveur du sous-domaine (`NS`) et son adresse (`A`, enregistrement dit *glue*) :

```dns
delegation                    IN  NS  d1.delegation.sodecaf.fr.
d1.delegation.sodecaf.fr.     IN  A   172.16.0.30
```

### Options principales de `named.conf.options`

| Option | Description |
|--------|-------------|
| `directory "/var/cache/bind";` | Répertoire de travail (fichiers de zone) |
| `recursion yes \| no;` | Autorise ou non la résolution récursive |
| `allow-recursion { ... };` | Hôtes autorisés à faire des requêtes récursives (par défaut : réseaux locaux) |
| `allow-query { ... };` | Hôtes autorisés à interroger le serveur (par défaut : tous) |
| `forwarders { ip; ... };` | Serveurs vers lesquels rediriger les requêtes non résolues |
| `forward first \| only;` | Stratégie de redirection |
| `allow-transfer { ... };` | Hôtes autorisés à transférer la zone (à restreindre au secondaire) |
| `allow-update { ... };` | Hôtes autorisés à mettre à jour dynamiquement la zone |
| `notify yes \| no;` | Notifie les secondaires lors d'une modification (`yes` par défaut) |
| `dnssec-validation auto \| yes \| no;` | Validation DNSSEC des réponses |

**Mots-clés utilisables dans les ACL** : `any`, `none`, `localhost`, `localnets`, une IP, un réseau CIDR ou une ACL nommée.

### Équivalences de vocabulaire BIND

| Ancien terme | Terme actuel (BIND ≥ 9.16) |
|--------------|----------------------------|
| `type master;` | `type primary;` |
| `type slave;` | `type secondary;` |
| `masters { ... };` | `primaries { ... };` |

Les deux syntaxes sont acceptées.

---

## ✔ Checklist finale

- [ ] `srv-dns1` (`172.16.0.3`) et `srv-dns2` (`172.16.0.4`) configurés et joignables
- [ ] BIND9 installé et démarré sur les deux serveurs
- [ ] `named-checkconf` ne renvoie aucune erreur
- [ ] `named-checkzone` OK pour les zones directe et inverse
- [ ] `nslookup www.sodecaf.fr` → `172.16.0.12` (client Windows)
- [ ] `dig -x 172.16.0.12` → `www.sodecaf.fr.` (client Linux)
- [ ] Transfert de zone visible dans les logs, fichiers présents dans `/var/cache/bind/slave/`
- [ ] Résolution fonctionnelle avec **seulement** le secondaire actif
- [ ] `www.google.fr` résolu via le forwarder `172.17.0.1`
- [ ] `http://www.sodecaf.fr` accessible depuis le client

---

<sub>📘 Documentation réalisée dans le cadre du BTS SIO – Bloc 2 – TP B2-ACT3-TP1 « Mise en place d'un serveur DNS BIND9 ».</sub>
