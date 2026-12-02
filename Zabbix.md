# 📡 Supervision d'infrastructure avec Zabbix — SODECAF
 
> Mise en place d'une solution de supervision **Zabbix 7.4** pour surveiller les serveurs, les services et le routeur pare-feu de l'entreprise fictive **SODECAF**.
 
![Zabbix](https://img.shields.io/badge/Zabbix-7.4-D40000?logo=zabbix&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-12-A81D33?logo=debian&logoColor=white)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-0078D6?logo=windows&logoColor=white)
![OPNsense](https://img.shields.io/badge/OPNsense-Firewall-D94F00?logo=opnsense&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-2.4-D22128?logo=apache&logoColor=white)
![SNMP](https://img.shields.io/badge/Protocole-SNMP-informational)
 
---
 
## 📑 Sommaire
 
1. [Présentation](#-présentation)
2. [Contexte et infrastructure](#-contexte-et-infrastructure)
3. [Prérequis](#-prérequis)
4. [A — Installation et paramétrage de Zabbix](#a--installation-et-paramétrage-de-zabbix)
5. [B — Supervision des hôtes et des services](#b--supervision-des-hôtes-et-des-services)
   - [B.1 SRV-AD1 : Windows, DHCP et DNS](#b1--supervision-de-srv-ad1-ad--dhcp--dns)
   - [B.2 SRV-WEB1 : Apache2](#b2--supervision-de-srv-web1-apache2)
   - [B.3 Routeur pare-feu OPNsense](#b3--supervision-du-routeur-pare-feu-opnsense)
6. [C — Les déclencheurs (triggers)](#c--les-déclencheurs-triggers)
7. [D — Actions et notifications par e-mail](#d--actions-et-notifications-par-e-mail)
8. [E — Cartographie](#e--cartographie)
9. [Récapitulatif des éléments supervisés](#-récapitulatif-des-éléments-supervisés)
10. [Dépannage](#-dépannage)
11. [Bonnes pratiques de sécurité](#-bonnes-pratiques-de-sécurité)
12. [Glossaire](#-glossaire)
13. [Ressources](#-ressources)
---
 
## 🎯 Présentation
 
### Qu'est-ce que la supervision ?
 
La **supervision** est la surveillance du bon fonctionnement d'un système ou d'une activité. Elle permet de **surveiller**, **rapporter** et **alerter** sur les fonctionnements normaux et anormaux des systèmes informatiques.
 
Elle couvre plusieurs niveaux :
 
| Niveau | Ce qui est surveillé |
|---|---|
| **Technique** | Réseau, infrastructure, machines |
| **Applicatif** | Applications et processus |
| **Contrat de service (SLA)** | Respect des indicateurs contractuels |
| **Métier** | Processus métiers de l'entreprise |
 
En cas de dysfonctionnement, le système de supervision affiche un message sur sa console et/ou envoie une notification (e-mail, etc.) à l'opérateur, parfois 24 h/24 et 7 j/7.
 
### Pourquoi Zabbix ?
 
- **Libre et gratuit** : distribué sous licence **GPL v2**, développé par Alexei Vladishev et maintenu par **Zabbix SIA**.
- **Polyvalent** : supervise le réseau, la santé et l'intégrité des serveurs.
- **Deux modes de collecte** : *polling* (interrogation) et *trapping* (réception).
- **Notifications flexibles** : alertes e-mail configurables pour pratiquement tout événement.
- **Interface web complète** : configuration, rapports, graphiques et tableaux de bord accessibles depuis n'importe où.
- **Évolutif** : adapté aux petites structures comme aux grandes entreprises ; utile pour la gestion de capacité.
### Objectifs du TP
 
- [x] Installer un serveur Zabbix sur Debian
- [x] Superviser un serveur Windows (AD/DHCP/DNS) via **Zabbix Agent 2** et **SNMP**
- [x] Superviser un serveur web **Apache2** via l'agent Zabbix
- [x] Superviser un routeur pare-feu **OPNsense** via agent + **SNMP**
- [x] Créer des **déclencheurs** sur seuil
- [x] Envoyer des **alertes par e-mail** (Gmail)
- [x] Construire une **carte** de l'infrastructure
---
 
## 🏢 Contexte et infrastructure
 
L'entreprise **SODECAF** possède plusieurs serveurs (AD, DHCP, DNS, web…). Le DSI demande la mise en place d'une solution de supervision pour surveiller chaque serveur et ses services.
 
### Schéma de l'infrastructure
 
```mermaid
flowchart TB
    INTERNET((Internet))
    BOX["Routeur pare-feu<br/>Livebox SIO<br/>.253"]
    PC["PC physique<br/>Windows 11<br/>(DHCP)"]
    SIO{{"Réseau SIO<br/>172.17.0.0/16"}}
    OPN["Routeur pare-feu OPNsense<br/>SNS210W<br/>WAN : DHCP<br/>DMZ : .254 · LAN : .254"]
 
    subgraph DMZ["DMZ — 192.168.0.0/24"]
        WEB["SRV-WEB1 (VM)<br/>192.168.0.1<br/>Apache2"]
    end
 
    subgraph LAN["LAN SODECAF — 172.16.0.0/24 · domaine sodecaf.local"]
        AD["SRV-AD1 (VM)<br/>Windows Server 2022<br/>172.16.0.1<br/>AD + DNS + DHCP"]
        ZBX["SRV-ZABBIX (VM)<br/>Debian<br/>172.16.0.5"]
    end
 
    INTERNET --- BOX --- SIO
    PC --- SIO
    SIO --- OPN
    OPN --- DMZ
    OPN --- LAN
```
 
### Plan d'adressage
 
| Machine | Rôle | Réseau | Adresse IP | Méthode de supervision |
|---|---|---|---|---|
| **SRV-ZABBIX** | Serveur de supervision (Debian) | LAN | `172.16.0.5/24` | — (serveur) |
| **SRV-AD1** | AD, DNS, DHCP (Windows Server 2022) | LAN | `172.16.0.1/24` | Zabbix Agent 2 + SNMP |
| **SRV-WEB1** | Serveur web Apache2 | DMZ | `192.168.0.1/24` | Zabbix Agent |
| **OPNsense** | Routeur pare-feu | LAN / DMZ / WAN | `172.16.0.254` / `192.168.0.254` / DHCP | Zabbix Agent + SNMP |
| **Livebox SIO** | Passerelle Internet | SIO | `172.17.0.253` | — |
 
### Ports utilisés
 
| Port | Protocole | Sens | Usage |
|---|---|---|---|
| `10050` | TCP | Zabbix → agent | Interrogation de l'agent (mode passif) |
| `10051` | TCP | agent → Zabbix | Envoi des données (mode actif) |
| `161` | UDP | Zabbix → équipement | Requêtes SNMP |
| `80` | TCP | navigateur → Zabbix | Interface web |
| `465` | TCP | Zabbix → Gmail | Envoi des e-mails (SMTPS) |
 
---
 
## ✅ Prérequis
 
- Un hyperviseur (VirtualBox, VMware, Proxmox…)
- Une **VM Debian** (2 Go de RAM minimum) pour le serveur Zabbix
- Une VM **Windows Server 2022** avec AD DS, DNS et DHCP configurés
- Une VM **Debian** avec **Apache2** en DMZ
- Un routeur pare-feu **OPNsense** fonctionnel
- Un **compte Gmail** avec la validation en deux étapes activée (pour les notifications)
- Un accès Internet depuis les VM pour installer les paquets
---
 
## A — Installation et paramétrage de Zabbix
 
### A.1 Préparer la VM Debian
 
1. Importez une VM Debian et attribuez-lui **2 Go de RAM**.
2. Configurez une adresse IP fixe :
```bash
# /etc/network/interfaces
auto ens33
iface ens33 inet static
    address 172.16.0.5/24
    gateway 172.16.0.254
```
 
```bash
# /etc/resolv.conf
search sodecaf.local
nameserver 172.16.0.1
```
 
```bash
systemctl restart networking
ip a        # vérification
```
 
> 💡 Le nom de l'interface (`ens33`, `enp0s3`…) dépend de votre hyperviseur : vérifiez-le avec `ip a`.
 
### A.2 Installer Zabbix
 
Suivez le tutoriel officiel : **<https://www.zabbix.com/fr/download>** en choisissant :
 
| Paramètre | Valeur |
|---|---|
| Version de Zabbix | **7.4** |
| Distribution | **Debian** (12 Bookworm) |
| Composant | Server, Frontend, Agent 2 |
| Base de données | **MySQL** (MariaDB) |
| Serveur web | **Apache** |
 
Résumé des commandes (à vérifier sur la page officielle, qui donne le nom exact du paquet de dépôt) :
 
```bash
# 1. Ajouter le dépôt Zabbix
wget https://repo.zabbix.com/zabbix/7.4/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_7.4+debian12_all.deb
dpkg -i zabbix-release_latest_7.4+debian12_all.deb
apt update
 
# 2. Installer le serveur, l'interface web, l'agent et la base de données
apt install -y mariadb-server zabbix-server-mysql zabbix-frontend-php \
               zabbix-apache-conf zabbix-sql-scripts zabbix-agent2
```
 
```sql
-- 3. Créer la base de données (mysql -uroot -p)
CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;
CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'VotreMotDePasse';
GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
QUIT;
```
 
```bash
# 4. Importer le schéma initial
zcat /usr/share/zabbix/sql-scripts/mysql/server.sql.gz | \
    mysql --default-character-set=utf8mb4 -uzabbix -p zabbix
 
# 5. Désactiver l'option temporaire
mysql -uroot -p -e "SET GLOBAL log_bin_trust_function_creators = 0;"
 
# 6. Renseigner le mot de passe de la base dans la configuration du serveur
nano /etc/zabbix/zabbix_server.conf
#   DBPassword=VotreMotDePasse
 
# 7. Démarrer et activer les services
systemctl restart zabbix-server zabbix-agent2 apache2
systemctl enable  zabbix-server zabbix-agent2 apache2
```
 
### A.3 Assistant d'installation web
 
Depuis la machine physique, ouvrez **<http://172.16.0.5/zabbix>**.
 
| Étape | Action |
|---|---|
| **Bienvenue** | Choisir la langue `Français (fr_FR)` |
| **Vérification des prérequis** | Tous les éléments doivent être au statut **OK** |
| **Connexion à la base de données** | Voir le tableau ci-dessous |
| **Paramètres** | Nom du serveur : `srv-zabbix` · Fuseau : `(UTC+01:00) Europe/Paris` · Thème : `Bleu` |
| **Résumé pré-installation** | Vérifier puis valider |
| **Installer** | Terminer |
 
Paramètres de connexion à la base :
 
| Champ | Valeur |
|---|---|
| Type de base de données | `MySQL` |
| Hôte | `localhost` |
| Port | `0` (port par défaut) |
| Nom de la base | `zabbix` |
| Stockage des identifiants | `Texte brut` |
| Utilisateur | `zabbix` |
| Mot de passe | *celui choisi à l'étape A.2* |
 
### A.4 Première connexion
 
| Utilisateur | Mot de passe par défaut |
|---|---|
| `Admin` | `zabbix` |
 
> ⚠️ **Changez ce mot de passe immédiatement** : *Utilisateurs > Utilisateurs > Admin > Changer le mot de passe*.
 
---
 
## B — Supervision des hôtes et des services
 
### B.1 — Supervision de SRV-AD1 (AD + DHCP + DNS)
 
#### Installer Zabbix Agent 2 sur Windows Server
 
1. Téléchargez le MSI **Zabbix Agent 2 (64 bits)** depuis <https://www.zabbix.com/fr/download_agents>.
2. Lors de l'installation, renseignez :
| Champ | Valeur |
|---|---|
| Host name | `SRV-AD1` |
| Zabbix server IP/DNS | `172.16.0.5` |
| Agent listen port | `10050` |
| Server or Proxy for active checks | `172.16.0.5` |
 
> 💡 Vérifiez que le pare-feu Windows autorise le port **TCP 10050** en entrée (l'installeur crée normalement la règle).
 
#### Déclarer l'hôte dans Zabbix
 
*Collecte de données > Hôtes > Créer un hôte*
 
| Champ | Valeur |
|---|---|
| Nom de l'hôte | `SRV-AD1` (doit correspondre au *Host name* de l'agent) |
| Modèles | `Windows by Zabbix agent` |
| Groupes d'hôtes | `Windows servers` (par exemple) |
| Interface **Agent** | `172.16.0.1` port `10050` |
| Interface **SNMP** | `172.16.0.1` port `161` (ajoutée pour la partie DHCP) |
 
✅ **Vérification** : l'icône **ZBX** passe au vert. Contrôlez la remontée du **taux d'utilisation mémoire et CPU** dans *Surveillance > Dernières données*, puis ajoutez ces indicateurs au **tableau de bord**.
 
#### Activer SNMP sur Windows Server 2022
 
Certains services (comme les statistiques DHCP) ne sont accessibles que par **SNMP**.
 
1. *Gestionnaire de serveur > Ajouter des rôles et fonctionnalités > Fonctionnalités* : cochez **Service SNMP**.
   Ou en PowerShell :
```powershell
Install-WindowsFeature -Name SNMP-Service -IncludeManagementTools
```
2. Ouvrez `services.msc` > **Service SNMP** > *Propriétés* > onglet **Sécurité** :
   - Ajoutez une **communauté** (ex. `sodecaf`) avec le droit *LECTURE SEULE*.
   - Acceptez les paquets SNMP de l'hôte `172.16.0.5` (serveur Zabbix).
3. Redémarrez le service SNMP.
Tutoriel de référence : <https://www.it-connect.fr/configurer-snmp-sous-windows-server-2012-r2/>
 
#### OID utiles de la MIB DHCP Microsoft
 
| Élément | OID | Description |
|---|---|---|
| `dhcpScope` | `1.3.6.1.4.1.311.1.3.2` | Racine des étendues |
| `scopeTable` | `1.3.6.1.4.1.311.1.3.2.1` | Table des étendues |
| `scopeTableEntry` | `1.3.6.1.4.1.311.1.3.2.1.1` | Entrée d'étendue |
| `subnetAdd` | `1.3.6.1.4.1.311.1.3.2.1.1.1.<ScopeAddress>` | Adresse du sous-réseau |
| `noAddInUse` | `1.3.6.1.4.1.311.1.3.2.1.1.2.<ScopeAddress>` | Adresses **utilisées** |
| `noAddFree` | `1.3.6.1.4.1.311.1.3.2.1.1.3.<ScopeAddress>` | Adresses **disponibles** |
| `noPendingOffers` | `1.3.6.1.4.1.311.1.3.2.1.1.4.<ScopeAddress>` | Offres en attente |
 
Pour l'étendue `172.16.0.0`, l'OID du nombre d'adresses disponibles est donc :
 
```
1.3.6.1.4.1.311.1.3.2.1.1.3.172.16.0.0
```
 
Test depuis le serveur Zabbix (optionnel, nécessite `apt install snmp`) :
 
```bash
snmpget -v2c -c sodecaf 172.16.0.1 1.3.6.1.4.1.311.1.3.2.1.1.3.172.16.0.0
```
 
#### Élément `DhcpNoAddFree` (SNMP)
 
*Collecte de données > Hôtes > Éléments (ligne SRV-AD1) > Créer un élément*
 
| Champ | Valeur |
|---|---|
| Nom | `DhcpNoAddFree` |
| Type | `Agent SNMP` |
| Clé | `1.3.6.1.4.1.311.1.3.2.1.1.3.172.16.0.0` |
| Type d'information | `Numérique (non signé)` |
| Interface hôte | `172.16.0.1:161` |
| OID SNMP | `1.3.6.1.4.1.311.1.3.2.1.1.3.172.16.0.0` |
| Intervalle d'actualisation | `60` (secondes) |
| Stockage de l'historique | `7d` |
| Stockage des tendances | `365d` |
| Activé | ✅ |
 
> 💡 La communauté SNMP se définit au niveau de l'interface SNMP de l'hôte, ou via la macro `{$SNMP_COMMUNITY}` = `sodecaf`.
 
✅ **Vérification**
- Ajoutez au tableau de bord un widget **DHCP @ disponibles** (valeur de `DhcpNoAddFree`) et un widget **État du service DHCP** (élément `State of service "DHCPServer"` fourni par l'agent Zabbix).
- Arrêtez puis redémarrez le service DHCP sur SRV-AD1 et observez le changement d'état (`Running (0)` ↔ `Stopped`).
#### Élément « Test de requête DNS » (agent Zabbix)
 
*Collecte de données > Hôtes > Éléments (ligne SRV-AD1) > Créer un élément*
 
| Champ | Valeur |
|---|---|
| Nom | `Test de requête DNS` |
| Type | `agent Zabbix` |
| Clé | `net.dns[172.16.0.1,srv-ad1.sodecaf.local,A,2,1,udp]` |
| Type d'information | `Numérique (non signé)` |
| Interface hôte | `172.16.0.1:10050` |
| Intervalle d'actualisation | `1m` |
| Stockage de l'historique | `90d` |
| Stockage des tendances | `365d` |
 
Détail de la clé `net.dns[ip,nom,type,timeout,tentatives,protocole]` :
 
| Paramètre | Valeur | Signification |
|---|---|---|
| `ip` | `172.16.0.1` | Serveur DNS interrogé |
| `nom` | `srv-ad1.sodecaf.local` | Nom à résoudre |
| `type` | `A` | Type d'enregistrement |
| `timeout` | `2` | Délai d'attente (s) |
| `tentatives` | `1` | Nombre d'essais |
| `protocole` | `udp` | Protocole utilisé |
 
Valeur retournée : **`1`** = résolution réussie, **`0`** = échec.
 
> ⚠️ Le sujet mentionne `srv-ad1.sodecaf.fr`, mais le domaine de l'infrastructure est `sodecaf.local` (cf. schéma et capture). Utilisez le nom de domaine réellement configuré dans votre AD.
 
✅ **Vérification** : arrêtez puis relancez le service **Serveur DNS** sur SRV-AD1 ; la valeur doit passer de `1` à `0` puis revenir à `1`.
 
---
 
### B.2 — Supervision de SRV-WEB1 (Apache2)
 
#### 1. Activer la page de statut d'Apache
 
Sur **SRV-WEB1**, éditez `/etc/apache2/mods-enabled/status.conf` :
 
```apache
<Location /server-status>
    SetHandler server-status
    Require ip 127.0.0.1 192.168.0.0/24 172.16.0.0/24
</Location>
```
 
```bash
systemctl restart apache2
 
# Vérification locale
curl http://127.0.0.1/server-status?auto
```
 
#### 2. Installer et configurer l'agent Zabbix
 
```bash
apt install -y zabbix-agent
nano /etc/zabbix/zabbix_agentd.conf
```
 
```ini
Server=172.16.0.5          # serveur autorisé à interroger l'agent (passif)
ServerActive=172.16.0.5    # serveur pour les vérifications actives
Hostname=SRV-WEB1          # doit correspondre au nom de l'hôte dans Zabbix
```
 
```bash
systemctl restart zabbix-agent
systemctl enable zabbix-agent
```
 
> ⚠️ SRV-WEB1 est en **DMZ** : une règle OPNsense doit autoriser le flux **TCP 10050** de `172.16.0.5` vers `192.168.0.1` (et TCP 10051 dans l'autre sens pour les vérifications actives).
 
#### 3. Adapter le modèle « Apache by Zabbix agent »
 
Sous Debian, le processus se nomme **`apache2`** et non `httpd`.
 
*Collecte de données > Modèles > Apache by Zabbix agent > Macros*
 
| Macro | Valeur | Description |
|---|---|---|
| `{$APACHE.PROCESS_NAME}` | **`apache2`** | Nom du processus Apache (à modifier) |
| `{$APACHE.RESPONSE_TIME.MAX.WARN}` | `10` | Temps de réponse max. (s) avant alerte |
| `{$APACHE.STATUS.HOST}` | `127.0.0.1` | Hôte de la page de statut |
| `{$APACHE.STATUS.PATH}` | `server-status?auto` | Chemin de la page de statut |
| `{$APACHE.STATUS.PORT}` | `80` | Port de la page de statut |
| `{$APACHE.STATUS.SCHEME}` | `http` | `http` ou `https` |
 
#### 4. Déclarer l'hôte
 
| Champ | Valeur |
|---|---|
| Nom de l'hôte | `SRV-WEB1` |
| Modèles | `Apache by Zabbix agent` (+ `Linux by Zabbix agent` conseillé) |
| Interface Agent | `192.168.0.1` port `10050` |
 
✅ **Vérification** : supervisez le **temps de réponse** du service web et le **nombre de requêtes par seconde**.
 
---
 
### B.3 — Supervision du routeur pare-feu OPNsense
 
Deux méthodes complémentaires :
- **Agent Zabbix** → informations générales sur l'OS (FreeBSD).
- **SNMP** → informations spécifiques au routeur pare-feu (interfaces, débits…).
#### 1. Installer les greffons
 
*Système > Firmware > Greffons* : installez
- `os-zabbix-agent` (ou la version courante proposée, ex. `os-zabbix7-agent`)
- `os-net-snmp`
#### 2. Configurer l'agent Zabbix
 
*Services > Agent Zabbix > Paramètres*
 
- ✅ Activer le service
- Serveurs Zabbix : `172.16.0.5`
- Nom d'hôte : `OPNsense`
#### 3. Configurer SNMP
 
*Services > Net-SNMP > Général*
 
| Paramètre | Valeur |
|---|---|
| Activer le service SNMP | ✅ |
| Communauté SNMP | `sodecaf` |
| Visibilité de la couche 3 | ✅ |
| IPs d'écoute | `172.16.0.254` (interface LAN) |
 
#### 4. Règle de pare-feu
 
*Pare-feu > Règles > LAN* : autorisez **UDP 161** (SNMP) et **TCP 10050** (agent) depuis `172.16.0.5` vers l'adresse LAN du pare-feu.
 
#### 5. Déclarer l'hôte
 
| Champ | Valeur |
|---|---|
| Nom de l'hôte | `OPNsense` |
| Modèles | `FreeBSD by Zabbix agent` + `OPNsense by SNMP` |
| Interface Agent | `172.16.0.254` port `10050` |
| Interface SNMP | `172.16.0.254` port `161` — SNMPv2, communauté `sodecaf` |
 
✅ **Vérification** : ajoutez au tableau de bord
- la **charge processeur** ;
- le **débit entrant WAN** (`Interface em1: Incoming network traffic`) ;
- le **débit sortant WAN** (`Interface em1: Outgoing network traffic`).
> 💡 Le nom de l'interface WAN (`em1`, `vtnet0`…) dépend de votre installation.
 
---
 
## C — Les déclencheurs (triggers)
 
Un **déclencheur** est une expression logique évaluée sur les données d'un élément. Lorsqu'un seuil est franchi, il change d'état :
 
| État | Signification |
|---|---|
| 🟢 **OK** | Valeur normale |
| 🔴 **Problème** | La valeur dépasse le seuil défini (ex. disponibilité d'un hôte passant de 1 à 0) |
| ⚪ **Inconnu** | La valeur ne peut pas être calculée (erreur de collecte…) |
 
Niveaux de sévérité disponibles : `Non classé` · `Information` · `Avertissement` · `Moyen` · `Haut` · `Désastre`.
 
### Déclencheur « Nombre d'adresses DHCP disponibles trop faible »
 
*Collecte de données > Hôtes > Déclencheurs (ligne SRV-AD1) > Créer un déclencheur*
 
| Champ | Valeur |
|---|---|
| Nom | `Nombre d'adresses DHCP disponibles trop faible` |
| Sévérité | **Haut** |
| Expression | voir ci-dessous |
 
```
last(/SRV-AD1/1.3.6.1.4.1.311.1.3.2.1.1.3.172.16.0.0)<10
```
 
> 💡 Utilisez le bouton **Ajouter** à côté de l'expression pour la construire sans erreur : le nom d'hôte (`SRV-AD1`) et la clé doivent correspondre exactement à ceux de votre configuration.
 
✅ **Vérification** : réduisez la plage de l'étendue DHCP sur SRV-AD1 pour qu'il reste **moins de 10 adresses disponibles**. Le déclencheur doit passer à l'état **Problème** et apparaître sur le tableau de bord.
 
---
 
## D — Actions et notifications par e-mail
 
Objectif : recevoir un **e-mail sur Gmail** dès qu'un problème de sévérité **≥ Moyen** survient.
 
```mermaid
sequenceDiagram
    participant E as Élément
    participant T as Déclencheur
    participant A as Action
    participant S as Script zabbix-sendmail
    participant G as Gmail (SMTP 465)
    participant U as Administrateur
    E->>T: Nouvelle valeur
    T->>T: Évaluation (seuil franchi)
    T->>A: Événement « Problème »
    A->>S: {ALERT.SENDTO} {ALERT.SUBJECT} {ALERT.MESSAGE}
    S->>G: mail via sSMTP
    G->>U: Réception de l'alerte
```
 
### D.1 Installer un client d'envoi de mail
 
Sur **SRV-ZABBIX** :
 
```bash
apt install -y ssmtp mailutils
```
 
> ℹ️ Si le paquet `ssmtp` n'est plus disponible sur votre version de Debian, utilisez son remplaçant `msmtp-mta` (configuration dans `/etc/msmtprc`).
 
### D.2 Configurer sSMTP
 
Éditez `/etc/ssmtp/ssmtp.conf` :
 
```ini
#
# Config file for sSMTP sendmail
#
# The person who gets all mail for userids < 1000
root=adressemail@gmail.com
 
# The place where the mail goes.
mailhub=smtp.gmail.com:465
 
# Where will the mail seem to come from?
#rewriteDomain=
 
# The full hostname
hostname=zabbix
 
# Are users allowed to set their own From: address?
FromLineOverride=YES
AuthUser=adressemail@gmail.com
AuthPass=motdepasse
UseTLS=YES
```
 
> 🔐 **Gmail** : si l'authentification échoue, activez la **validation en deux étapes** sur votre compte Google puis créez un **mot de passe d'application** dédié à Zabbix (<https://myaccount.google.com/security>). C'est ce mot de passe (16 caractères) qui va dans `AuthPass`.
 
Test d'envoi :
 
```bash
echo "Ceci est un message de Zabbix" | mail -s "Test zabbix" adressemail@gmail.com
```
 
### D.3 Créer le script d'alerte
 
```bash
nano /usr/lib/zabbix/alertscripts/zabbix-sendmail
```
 
```bash
#!/bin/bash
# $1 = destinataire, $2 = sujet, $3 = corps du message
echo "$3" | /usr/bin/mail -s "$2" "$1"
```
 
```bash
chmod +x /usr/lib/zabbix/alertscripts/zabbix-sendmail
 
# Test du script
/usr/lib/zabbix/alertscripts/zabbix-sendmail adressemail@gmail.com "Test Zabbix" "Test du script"
```
 
### D.4 Créer le type de média
 
*Alertes > Types de média > Créer un type de média*
 
| Champ | Valeur |
|---|---|
| Nom | `Zabbix-sendMail (Gmail)` |
| Type | `Script` |
| Nom du script | `zabbix-sendmail` |
| Paramètre 1 (`$1`) | `{ALERT.SENDTO}` |
| Paramètre 2 (`$2`) | `{ALERT.SUBJECT}` |
| Paramètre 3 (`$3`) | `{ALERT.MESSAGE}` |
| Activé | ✅ |
 
Onglet **Modèles de messages** : ajoutez les modèles par défaut (8 types).
 
| Type de message | Début du modèle |
|---|---|
| Problème | `Problem started at {EVENT.TIME} on {EVENT.DATE}…` |
| Récupération de problème | `Problem has been resolved at {EVENT.RECOVERY.TIME}…` |
| Mise à jour du problème | `{USER.FULLNAME} {EVENT.UPDATE.ACTION} problem…` |
| Service | `Service problem started at {EVENT.TIME}…` |
| Reprise de service | `Service "{SERVICE.NAME}" has been resolved…` |
| Mise à jour de service | `Changed "{SERVICE.NAME}" service status to…` |
| Découverte | `Discovery rule: {DISCOVERY.RULE.NAME}…` |
| Enregistrement automatique | `Host name: {HOST.HOST} Host IP: {HOST.IP}…` |
 
### D.5 Associer le média à l'utilisateur Admin
 
*Utilisateurs > Utilisateurs > Admin > onglet Média > Ajouter*
 
| Champ | Valeur |
|---|---|
| Type | `Zabbix-sendMail (Gmail)` |
| Envoyer à | `adressemail@gmail.com` |
| Lorsque actif | `1-7,00:00-24:00` (7 j/7, 24 h/24) |
| Utiliser si sévérité | ✅ Moyen · ✅ Haut · ✅ Désastre |
| Activé | ✅ |
 
### D.6 Activer l'action de déclencheur
 
*Alertes > Actions > Actions de déclencheur* : activez **Report problems to Zabbix administrators** (case **Activé** cochée).
 
✅ **Vérification** : provoquez un incident (par ex. arrêt du service DHCP) et contrôlez la réception de l'e-mail. Le journal d'envoi est consultable dans *Rapports > Journal des actions*.
 
---
 
## E — Cartographie
 
*Surveillance > Cartes > Créer une carte* puis **Éditer la carte**.
 
Ajoutez les éléments suivants et reliez-les :
 
```mermaid
flowchart LR
    AD["🖥️ SRV-AD1"] --- SW["🔀 COMMUTATEUR"]
    ZBX["🖥️ SRV-ZABBIX"] --- SW
    SW --- OPN["🛡️ OPNsense"]
    OPN --- WEB["🖥️ SRV-WEB1"]
```
 
Conseils :
- Type d'élément **Hôte** pour chaque machine supervisée : l'état (OK / Problème) s'affiche automatiquement sous l'icône.
- Choisissez une icône adaptée (serveur, routeur, commutateur).
- Les liens peuvent changer de couleur selon l'état d'un déclencheur (onglet *Indicateurs de lien*).
- Ajoutez ensuite la carte au tableau de bord via un widget **Carte**.
---
 
## 📋 Récapitulatif des éléments supervisés
 
| Hôte | Modèle(s) | Élément / indicateur | Méthode |
|---|---|---|---|
| SRV-AD1 | Windows by Zabbix agent | CPU, mémoire | Agent 2 |
| SRV-AD1 | — | État du service DHCP | Agent 2 |
| SRV-AD1 | — | `DhcpNoAddFree` (adresses libres) | SNMP |
| SRV-AD1 | — | Test de requête DNS (`net.dns`) | Agent 2 |
| SRV-WEB1 | Apache by Zabbix agent | Temps de réponse, requêtes/s | Agent |
| OPNsense | FreeBSD by Zabbix agent | Charge CPU | Agent |
| OPNsense | OPNsense by SNMP | Débits entrant / sortant WAN | SNMP |
 
| Déclencheur | Expression | Sévérité |
|---|---|---|
| Nombre d'adresses DHCP disponibles trop faible | `last(/SRV-AD1/1.3.6.1.4.1.311.1.3.2.1.1.3.172.16.0.0)<10` | Haut |
 
---
 
## 🛠️ Dépannage
 
| Symptôme | Causes possibles | Vérification / solution |
|---|---|---|
| Icône **ZBX** rouge | Agent arrêté, pare-feu, mauvaise IP `Server=` | `systemctl status zabbix-agent` · ouvrir TCP 10050 · `zabbix_get -s <IP> -k agent.ping` depuis le serveur |
| Icône **SNMP** rouge | Communauté erronée, hôte non autorisé, UDP 161 bloqué | `snmpwalk -v2c -c sodecaf <IP>` depuis le serveur Zabbix |
| *Host not found* dans les journaux | `Hostname=` de l'agent ≠ nom de l'hôte dans Zabbix | Aligner les deux noms (sensible à la casse) |
| Élément « Non pris en charge » | Clé/OID incorrect, mauvais type d'information | Survoler l'icône d'erreur de l'élément pour lire le message |
| Modèle Apache sans données | Page `server-status` inaccessible, macro `httpd` | `curl http://127.0.0.1/server-status?auto` · macro `{$APACHE.PROCESS_NAME}=apache2` |
| Pas d'e-mail reçu | Authentification Gmail, script non exécutable, média non associé | Tester le script en console · `chmod +x` · *Rapports > Journal des actions* |
| Journaux | — | `tail -f /var/log/zabbix/zabbix_server.log` · `tail -f /var/log/zabbix/zabbix_agentd.log` |
 
---
 
## 🔐 Bonnes pratiques de sécurité
 
- **Changez le mot de passe** du compte `Admin` dès la première connexion.
- **Ne publiez jamais** `ssmtp.conf` ni les mots de passe (base de données, Gmail) dans un dépôt Git : utilisez des valeurs fictives comme dans ce document.
- Protégez le fichier de configuration mail :
```bash
chmod 640 /etc/ssmtp/ssmtp.conf
```
- Utilisez une **communauté SNMP** non triviale (évitez `public`) et limitez les hôtes autorisés au serveur Zabbix ; privilégiez **SNMPv3** en production.
- Restreignez les règles de pare-feu au seul serveur Zabbix (`172.16.0.5`) comme source.
- Envisagez le **chiffrement PSK/TLS** entre le serveur et les agents.
---
 
## 📖 Glossaire
 
| Terme | Définition |
|---|---|
| **Hôte** | Équipement supervisé (serveur, routeur…) |
| **Élément (item)** | Donnée collectée sur un hôte (CPU, état d'un service…) |
| **Déclencheur (trigger)** | Expression logique qui évalue un élément et génère un problème |
| **Action** | Réaction automatique à un événement (envoi de notification…) |
| **Type de média** | Moyen d'envoi d'une notification (e-mail, script, SMS…) |
| **Modèle (template)** | Ensemble réutilisable d'éléments, déclencheurs, graphiques |
| **Macro** | Variable (`{$NOM}`) utilisée dans les modèles et éléments |
| **Agent Zabbix** | Programme installé sur l'hôte qui collecte et renvoie les données |
| **SNMP** | *Simple Network Management Protocol*, protocole standard de supervision réseau |
| **MIB / OID** | Base d'informations SNMP / identifiant unique d'une donnée dans la MIB |
| **Polling / Trapping** | Interrogation par le serveur / réception de données envoyées par l'hôte |
 
---
 
## 🔗 Ressources
 
- Téléchargement et installation de Zabbix : <https://www.zabbix.com/fr/download>
- Agents Zabbix : <https://www.zabbix.com/fr/download_agents>
- Documentation officielle Zabbix 7.4 : <https://www.zabbix.com/documentation/7.4/fr/manual>
- Clés d'éléments de l'agent (`net.dns`…) : <https://www.zabbix.com/documentation/7.4/en/manual/config/items/itemtypes/zabbix_agent>
- Configurer SNMP sous Windows Server (IT-Connect) : <https://www.it-connect.fr/configurer-snmp-sous-windows-server-2012-r2/>
- Sécurité du compte Google (mots de passe d'application) : <https://myaccount.google.com/security>
- Documentation OPNsense : <https://docs.opnsense.org/>
---
 
<p align="center"><i>BTS SIO — Bloc 2 · B2-Act6-TP1 · La supervision avec Zabbix</i></p>
 
