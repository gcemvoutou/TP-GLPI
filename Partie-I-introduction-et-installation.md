# I. Introduction et installation

[Sommaire](README.md) · [II. Virtualisation →](Partie-II-virtualisation.md)

**Dans cette partie :**

- [Historique](#historique)
- [Concurrents](#concurrents)
- [Fonctionnalités](#fonctionnalités)
- [Installation](#installation)
  - [Création de la VM sur Proxmox](#création-de-la-vm-sur-proxmox)
  - [Installation de Debian](#installation-de-debian)
  - [Préparation du système et adresse IP fixe](#préparation-du-système-et-adresse-ip-fixe)
  - [Accès SSH](#accès-ssh)
  - [Installation du serveur LAMP](#installation-du-serveur-lamp)
  - [Sécurisation de MariaDB](#sécurisation-de-mariadb)
  - [Création de la base de données de GLPI](#création-de-la-base-de-données-de-glpi)
  - [Téléchargement de GLPI](#téléchargement-de-glpi)
  - [Configuration d’Apache et de PHP](#configuration-dapache-et-de-php)
  - [Assistant d’installation web](#assistant-dinstallation-web)
  - [Sécurisation de GLPI après l’installation](#sécurisation-de-glpi-après-linstallation)

---

## Historique

GLPI (Gestionnaire Libre de Parc Informatique) est un logiciel libre de gestion de parc informatique et de gestion des services d’assistance (helpdesk). Il est distribué sous licence GPL.

Le projet est né en 2003 au sein de l’association française INDEPNET. Ses développeurs d’origine sont Jean-Mathieu Doléans, Julien Dombre et Bazile Lebeau. En 2009, la société Teclib’ a commencé à intégrer le logiciel, à développer son code et à lui ajouter de nouvelles fonctionnalités. À l’été 2015, les responsables de la communauté ont confié la gestion de la feuille de route et la direction du développement à Teclib’, qui est depuis l’éditeur officiel du logiciel.

Le logiciel a beaucoup évolué depuis :

- **GLPI 10** (2022) : inventaire natif avec le GLPI Agent, qui remplace le plugin FusionInventory ;
- **GLPI 11** : sortie en octobre 2025. La version 10 a été téléchargée près de 450 000 fois sur l’année 2025, et la version 11 a déjà dépassé les 186 000 téléchargements ([rapport annuel GLPI 2025](https://www.glpi-project.org/wp-content/uploads/2026/02/E_REPORT_GLPI_2025_EN.pdf)) ;
- **GLPI 12** : sortie en octobre 2026, c’est la dernière version majeure à ce jour ([blog GLPI](https://www.glpi-project.org/fr/blog/)).

Aujourd’hui, GLPI est très utilisé en France, notamment dans les collectivités, les administrations, les établissements scolaires et les PME.

## Concurrents

Il existe d’autres solutions de gestion de parc et d’ITSM (gestion des services informatiques), libres ou payantes :

| Solution | Type | Particularité |
|---|---|---|
| **ServiceNow** | Propriétaire (SaaS) | La référence pour les grandes entreprises, très complète mais très chère |
| **Octopus** | Propriétaire | Solution ITSM québécoise basée sur ITIL |
| **Jira Service Management** (Atlassian) | Propriétaire | Fait pour les équipes qui utilisent déjà Jira |
| **EasyVista** | Propriétaire | Éditeur français, solution ITSM complète |
| **Freshservice** | Propriétaire (SaaS) | Interface simple, pensée pour les PME |
| **iTop** (Combodo) | Open source | Solution française, centrée sur la CMDB et ITIL |
| **Zammad / osTicket** | Open source | Surtout pour la gestion de tickets, sans vraie gestion de parc |
| **OCS Inventory** | Open source | Fait seulement de l’inventaire, souvent utilisé avec GLPI |

GLPI se démarque parce qu’il est gratuit, libre et en français, qu’il réunit la gestion de parc et le helpdesk dans le même outil, et qu’il dispose d’une grande communauté. Teclib’ propose aussi une offre payante (GLPI Network) avec support et hébergement cloud.

## Fonctionnalités

Les principales fonctionnalités de GLPI sont :

- **Inventaire du parc** : ordinateurs, serveurs, imprimantes, matériel réseau, téléphones, logiciels. L’inventaire peut se faire automatiquement avec le GLPI Agent ;
- **Gestion des tickets (helpdesk)** : déclaration d’incidents et de demandes par les utilisateurs, attribution aux techniciens, suivi, SLA (délais de traitement) ;
- **Gestion ITIL** : incidents, problèmes, changements ;
- **Gestion financière et administrative** : contrats, licences, fournisseurs, garanties, budgets ;
- **Base de connaissances** : FAQ et procédures pour les utilisateurs et les techniciens ;
- **Gestion des utilisateurs et des droits** : profils, entités, connexion à un annuaire LDAP / Active Directory ;
- **Réservation de matériel**, statistiques et rapports ;
- **Plugins** pour ajouter des fonctionnalités (par exemple l’impact environnemental du parc, ou des fonctions d’IA).

## Installation

GLPI est une application web écrite en PHP. Il s’installe sur un serveur, en général sous Linux (Debian ou Ubuntu), avec une pile LAMP :

- un **serveur web** (Apache ou Nginx) ;
- **PHP** dans une version récente, avec ses extensions (mysqli, gd, intl, curl, zip, ldap…) ;
- une **base de données** MariaDB ou MySQL.

L’installation se fait en plusieurs grandes étapes : préparer le serveur et installer les paquets, créer la base de données et son utilisateur, télécharger l’archive de GLPI, la décompresser dans le dossier du serveur web, donner les bons droits aux dossiers, puis terminer avec l’assistant d’installation web. Dans ce TP, GLPI est installé sur une machine virtuelle Debian 13 hébergée sur l’hyperviseur Proxmox.

### Création de la VM sur Proxmox

L’ISO **Debian 13** est d’abord téléchargée depuis [debian.org](https://www.debian.org), puis ajoutée au stockage de Proxmox (**local (pve100) → Images ISO → Téléverser**, ou **Télécharger depuis une URL**).

La VM est ensuite créée avec le bouton **Créer VM**, en haut à droite de l’interface :

<p align="center"><img src="captures/001-creation-de-la-vm.png" alt="creation-de-la-vm" width="153"></p>

Dans l’onglet **Général**, la VM est nommée `glpi`. Dans l’onglet **Système d’exploitation**, on sélectionne l’ISO Debian :

<p align="center"><img src="captures/002-creation-de-la-vm.png" alt="creation-de-la-vm" width="750"></p>

L’onglet **Système** garde ses valeurs par défaut :

<p align="center"><img src="captures/003-creation-de-la-vm.png" alt="creation-de-la-vm" width="750"></p>

On attribue à la VM un disque de **32 Go** :

<p align="center"><img src="captures/004-creation-de-la-vm.png" alt="creation-de-la-vm" width="618"></p>

**2 cœurs** de processeur :

<p align="center"><img src="captures/005-creation-de-la-vm.png" alt="creation-de-la-vm" width="750"></p>

Et **4096 Mo** de mémoire :

<p align="center"><img src="captures/006-creation-de-la-vm.png" alt="creation-de-la-vm" width="398"></p>

Dans l’onglet **Réseau**, on laisse le pont **vmbr0** :

<p align="center"><img src="captures/007-creation-de-la-vm.png" alt="creation-de-la-vm" width="750"></p>

**vmbr0** est le pont réseau virtuel (bridge) par défaut de Proxmox. Il fonctionne comme un switch virtuel : il relie la carte réseau physique du serveur Proxmox aux cartes réseau des VM. La VM GLPI se retrouve ainsi sur le même réseau local que les autres postes, ce qui permet d’accéder à l’interface web de GLPI depuis n’importe quel navigateur du réseau. Le modèle **VirtIO (paravirtualisé)** est une carte réseau virtuelle optimisée pour la virtualisation, plus performante qu’une carte émulée.

Une fois la VM créée, on la démarre et on ouvre sa **Console**.

### Installation de Debian

Dans le menu de démarrage, on choisit **Install**, puis la langue **Français**, le pays **France** et le clavier **Français** :

<p align="center"><img src="captures/008-installation-de-debian.png" alt="installation-de-debian" width="412"></p>

Le réseau est configuré automatiquement par DHCP. La machine est nommée `glpi`, le domaine est laissé vide :

<p align="center"><img src="captures/009-installation-de-debian.png" alt="installation-de-debian" width="170"></p>

Après avoir défini le mot de passe du superutilisateur (root) et créé un utilisateur, on partitionne le disque en mode **Assisté – utiliser un disque entier** :

<p align="center"><img src="captures/010-installation-de-debian.png" alt="installation-de-debian" width="460"></p>

Le disque `/dev/sda` est sélectionné avec le schéma **Tout dans une seule partition** :

<p align="center"><img src="captures/011-installation-de-debian.png" alt="installation-de-debian" width="522"></p>

On termine le partitionnement et on applique les changements sur le disque :

<p align="center"><img src="captures/012-installation-de-debian.png" alt="installation-de-debian" width="582"></p>

L’ISO utilisée étant l’ISO DVD, on ne demande pas d’analyser d’autres supports, mais on active un **miroir réseau** : **France**, puis **deb.debian.org**. Le miroir est un serveur qui contient une copie des paquets Debian : il permet de récupérer les mises à jour de sécurité et d’installer des paquets qui ne sont pas sur le DVD.

<p align="center"><img src="captures/013-installation-de-debian.png" alt="installation-de-debian" width="302"></p>

Le mandataire HTTP est laissé vide et la participation à popularity-contest est refusée. À l’écran **Sélection des logiciels**, seuls **serveur SSH** et **utilitaires usuels du système** doivent être cochés : un serveur n’a pas besoin d’environnement de bureau.

Le programme de démarrage **GRUB** est installé sur le disque principal `/dev/sda`. C’est lui qui démarre Debian à l’allumage de la VM :

<p align="center"><img src="captures/014-installation-de-debian.png" alt="installation-de-debian" width="421"></p>

L’installation est terminée, la VM redémarre :

<p align="center"><img src="captures/015-installation-de-debian.png" alt="installation-de-debian" width="750"></p>

### Préparation du système et adresse IP fixe

L’environnement graphique GNOME ayant été installé par erreur lors de la sélection des logiciels, on se connecte en root (avec `su -` dans un terminal, ou sur une console texte avec **Ctrl + Alt + F2**), on bascule le démarrage en mode texte, puis on installe le serveur SSH :

```bash
systemctl set-default multi-user.target
apt install -y openssh-server
```

<p align="center"><img src="captures/016-preparation-du-systeme.png" alt="preparation-du-systeme" width="420"></p>

Après un redémarrage (`reboot`), la VM démarre directement en mode texte. Une interface graphique est inutile sur un serveur, et ce changement libère des ressources :

<p align="center"><img src="captures/017-preparation-du-systeme.png" alt="preparation-du-systeme" width="258"></p>

On met ensuite le système à jour :

```bash
apt update && apt upgrade -y
```

<p align="center"><img src="captures/018-preparation-du-systeme.png" alt="preparation-du-systeme" width="750"></p>

L’ISO DVD laisse une ligne `deb cdrom:` dans `/etc/apt/sources.list`. Elle est commentée avec un `#`, puisque le DVD n’est plus utilisé : les paquets sont désormais récupérés depuis les miroirs Debian sur Internet.

On affiche ensuite l’adresse IP de la VM :

```bash
ip a
```

<p align="center"><img src="captures/019-adresse-ip-fixe.png" alt="adresse-ip-fixe" width="750"></p>

La carte `ens18` a obtenu l’adresse **192.168.0.225/24** par DHCP (mention `dynamic`). Un serveur GLPI doit toujours garder la même adresse, puisque les utilisateurs y accèdent par le navigateur et que les agents d’inventaire doivent pouvoir le joindre. On configure donc une adresse IP fixe.

La table de routage indique la passerelle du réseau :

```bash
ip r
```

<p align="center"><img src="captures/020-adresse-ip-fixe.png" alt="adresse-ip-fixe" width="638"></p>

La ligne `default via 192.168.0.254` montre que la passerelle est **192.168.0.254**. La mention `noprefixroute` indique que la carte est gérée par **NetworkManager** (installé avec GNOME) : la configuration se fait donc avec `nmcli`. On affiche le nom de la connexion :

```bash
nmcli con show
```

<p align="center"><img src="captures/021-adresse-ip-fixe.png" alt="adresse-ip-fixe" width="631"></p>

La connexion s’appelle **Wired connection 1**. On la passe en adresse fixe, puis on applique la configuration :

```bash
nmcli con mod "Wired connection 1" ipv4.method manual ipv4.addresses 192.168.0.225/24 ipv4.gateway 192.168.0.254 ipv4.dns 192.168.0.254
nmcli con up "Wired connection 1"
ip a
```

<p align="center"><img src="captures/022-adresse-ip-fixe.png" alt="adresse-ip-fixe" width="748"></p>

La mention `dynamic` a disparu : l’adresse est bien fixe. La passerelle ne jouant pas le rôle de serveur DNS sur ce réseau, la résolution de noms échouait. On utilise donc des serveurs DNS publics :

```bash
nmcli con mod "Wired connection 1" ipv4.dns "1.1.1.1 8.8.8.8"
nmcli con up "Wired connection 1"
```

<p align="center"><img src="captures/023-adresse-ip-fixe.png" alt="adresse-ip-fixe" width="737"></p>

On vérifie enfin la résolution de noms :

```bash
ping -c 4 deb.debian.org
```

<p align="center"><img src="captures/024-adresse-ip-fixe.png" alt="adresse-ip-fixe" width="552"></p>

La VM est configurée avec l’adresse **192.168.0.225/24**, la passerelle **192.168.0.254** et les DNS publics **1.1.1.1** et **8.8.8.8**. Le ping vers `deb.debian.org` confirme l’accès à Internet et le bon fonctionnement de la résolution DNS.

### Accès SSH

Le service SSH est activé au démarrage pour administrer le serveur à distance :

```bash
systemctl enable --now ssh
systemctl status ssh
```

<p align="center"><img src="captures/025-acces-ssh.png" alt="acces-ssh" width="750"></p>

Le service est **active (running)**. Les messages `AF_VSOCK` affichés lors de l’activation sont sans conséquence : ils concernent une interface de communication VM–hyperviseur qui n’est pas utilisée ici.

Depuis le PC, on se connecte avec l’utilisateur créé à l’installation :

```bash
ssh clara@192.168.0.225
```

<p align="center"><img src="captures/026-acces-ssh.png" alt="acces-ssh" width="612"></p>

Debian interdit par défaut la connexion SSH directe en root avec un mot de passe : on se connecte avec l’utilisateur normal, puis on passe en root.

```bash
su -
```

<p align="center"><img src="captures/027-acces-ssh.png" alt="acces-ssh" width="195"></p>

### Installation du serveur LAMP

LAMP désigne l’ensemble des logiciels nécessaires à GLPI : **L**inux (le système, déjà installé), **A**pache (le serveur web qui affiche les pages), **M**ariaDB (la base de données qui stocke les informations de GLPI) et **P**HP (le langage dans lequel GLPI est écrit).

Apache, MariaDB, PHP et les extensions PHP nécessaires à GLPI sont installés en une seule commande :

```bash
apt install -y apache2 mariadb-server php libapache2-mod-php php-mysql php-mbstring php-curl php-gd php-xml php-intl php-zip php-bz2 php-ldap php-apcu php-bcmath wget
```

<p align="center"><img src="captures/028-installation-du-serveur-lamp.png" alt="installation-du-serveur-lamp" width="624"></p>

Rôle des extensions PHP :

| Extension | Rôle |
|---|---|
| php-mysql | Connexion de PHP à la base MariaDB |
| php-mbstring, php-intl | Gestion des caractères (accents) et des langues |
| php-curl | Requêtes HTTP (mises à jour, plugins, agents) |
| php-gd | Génération d’images et de graphiques |
| php-xml | Lecture des données XML (inventaire) |
| php-zip, php-bz2 | Gestion des fichiers compressés |
| php-ldap | Connexion à un annuaire LDAP / Active Directory |
| php-apcu | Cache pour améliorer les performances |
| php-bcmath | Calculs mathématiques précis |

On vérifie la version de PHP :

```bash
php -v
```

<p align="center"><img src="captures/029-installation-du-serveur-lamp.png" alt="installation-du-serveur-lamp" width="620"></p>

PHP **8.4.28** est installé, version compatible avec GLPI 11 qui requiert au minimum PHP 8.2. Même vérification pour MariaDB :

```bash
mariadb --version
```

<p align="center"><img src="captures/030-installation-du-serveur-lamp.png" alt="installation-du-serveur-lamp" width="371"></p>

MariaDB **11.8.9** est compatible avec GLPI 11, qui requiert au minimum MariaDB 10.6.

On active ensuite le module de réécriture d’URL d’Apache, dont GLPI 11 a besoin, puis on redémarre Apache et on vérifie l’état des deux services :

```bash
a2enmod rewrite
systemctl restart apache2
systemctl status apache2 mariadb
```

<p align="center"><img src="captures/031-installation-du-serveur-lamp.png" alt="installation-du-serveur-lamp" width="750"></p>

Les deux services sont **active (running)**. Depuis le PC, l’adresse `http://192.168.0.225` affiche la page par défaut d’Apache :

<p align="center"><img src="captures/032-installation-du-serveur-lamp.png" alt="installation-du-serveur-lamp" width="750"></p>

L’affichage de la page **Apache2 Debian Default Page** confirme que le serveur web est opérationnel et joignable depuis le réseau.

### Sécurisation de MariaDB

Après l’installation, MariaDB garde des réglages par défaut peu sécurisés (utilisateurs anonymes, base de test accessible à tous). Le script `mariadb-secure-installation` permet de les corriger :

```bash
mariadb-secure-installation
```

| Question | Réponse | Explication |
|---|---|---|
| Enter current password for root | **Entrée** | Aucun mot de passe n’est défini pour l’instant |
| Switch to unix_socket authentication | **n** | Sous Debian, root se connecte déjà par le socket Unix |
| Change the root password? | **n** | Root n’est accessible que depuis le compte root du système |
| Remove anonymous users? | **Y** | Supprime les comptes sans nom d’utilisateur |
| Disallow root login remotely? | **Y** | Interdit la connexion root depuis une autre machine |
| Remove test database and access to it? | **Y** | Supprime la base de test accessible à tous |
| Reload privilege tables now? | **Y** | Applique les changements immédiatement |

<p align="center"><img src="captures/033-securisation-de-mariadb.png" alt="securisation-de-mariadb" width="687"></p>

Le message **All done!** confirme que la sécurisation s’est bien terminée : les utilisateurs anonymes et la base de test ont été supprimés, et la connexion root à distance est interdite.

### Création de la base de données de GLPI

GLPI a besoin d’une base de données dédiée et d’un utilisateur qui n’a des droits que sur cette base. On évite ainsi d’utiliser le compte root de MariaDB : c’est le principe du **moindre privilège**.

On se connecte à MariaDB :

```bash
mariadb -u root -p
```

La base est créée avec le jeu de caractères `utf8mb4`, qui permet de stocker tous les caractères, accents compris :

```sql
CREATE DATABASE glpidb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

<p align="center"><img src="captures/034-creation-de-la-base-glpi.png" alt="creation-de-la-base-glpi" width="750"></p>

On crée ensuite l’utilisateur `glpiuser` (le mot de passe est masqué) :

```sql
CREATE USER 'glpiuser'@'localhost' IDENTIFIED BY '********';
```

<p align="center"><img src="captures/035-creation-de-la-base-glpi.png" alt="creation-de-la-base-glpi" width="705"></p>

On lui donne tous les droits, mais uniquement sur la base `glpidb` :

```sql
GRANT ALL PRIVILEGES ON glpidb.* TO 'glpiuser'@'localhost';
```

<p align="center"><img src="captures/036-creation-de-la-base-glpi.png" alt="creation-de-la-base-glpi" width="716"></p>

Puis on recharge les droits :

```sql
FLUSH PRIVILEGES;
```

<p align="center"><img src="captures/037-creation-de-la-base-glpi.png" alt="creation-de-la-base-glpi" width="352"></p>

On vérifie que la base existe, avant de quitter MariaDB avec `EXIT;` :

```sql
SHOW DATABASES;
```

<p align="center"><img src="captures/038-creation-de-la-base-glpi.png" alt="creation-de-la-base-glpi" width="320"></p>

La base **glpidb** est bien créée. L’utilisateur `glpiuser` n’a des droits que sur cette base, et uniquement depuis `localhost` : même si son mot de passe était connu, il ne pourrait pas être utilisé depuis une autre machine du réseau.

### Téléchargement de GLPI

GLPI se télécharge sous forme d’archive `.tgz` depuis la [page des versions sur GitHub](https://github.com/glpi-project/glpi/releases). On installe la dernière version de la branche 11.0, la **11.0.13**, qui reçoit régulièrement des correctifs de sécurité. La version 12, sortie très récemment, est encore peu documentée.

```bash
cd /tmp
wget https://github.com/glpi-project/glpi/releases/download/11.0.13/glpi-11.0.13.tgz
```

<p align="center"><img src="captures/039-telechargement-de-glpi.png" alt="telechargement-de-glpi" width="750"></p>

L’archive est décompressée dans le dossier du serveur web :

```bash
tar -xzf glpi-11.0.13.tgz -C /var/www/
ls /var/www/
```

<p align="center"><img src="captures/040-telechargement-de-glpi.png" alt="telechargement-de-glpi" width="275"></p>

Le dossier `glpi` est bien créé à côté du dossier `html`, qui contient la page par défaut d’Apache. On donne ensuite la propriété des fichiers à l’utilisateur d’Apache, pour que le serveur web puisse les lire et y écrire :

```bash
chown -R www-data:www-data /var/www/glpi
```

### Configuration d’Apache et de PHP

Un **VirtualHost** est un bloc de configuration qui indique à Apache quel dossier afficher pour un site. Depuis GLPI 10.0.7, et obligatoirement avec GLPI 11, le site doit pointer vers le sous-dossier **/var/www/glpi/public**, et non vers `/var/www/glpi`. Seuls les fichiers prévus pour être publics sont ainsi accessibles depuis le navigateur, et les fichiers sensibles (configuration, base de données…) restent inaccessibles.

Le fichier de configuration du site est créé avec `nano /etc/apache2/sites-available/glpi.conf` :

```apache
<VirtualHost *:80>
    ServerName 192.168.0.225
    DocumentRoot /var/www/glpi/public

    <Directory /var/www/glpi/public>
        Require all granted
        RewriteEngine On

        # Transmettre les en-têtes d'autorisation à PHP
        RewriteCond %{HTTP:Authorization} ^(.+)$
        RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]

        # Rediriger toutes les requêtes vers le routeur de GLPI, sauf si le fichier existe
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php [QSA,L]
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/glpi_error.log
    CustomLog ${APACHE_LOG_DIR}/glpi_access.log combined
</VirtualHost>
```

On désactive le site par défaut d’Apache :

```bash
a2dissite 000-default.conf
```

<p align="center"><img src="captures/041-configuration-d-apache.png" alt="configuration-d-apache" width="477"></p>

Puis on active le site GLPI et on vérifie la syntaxe de la configuration :

```bash
a2ensite glpi.conf
apache2ctl configtest
```

Le résultat affiche `Syntax OK`. L’avertissement `AH00558` signale seulement qu’aucun nom de serveur n’est défini globalement. Il disparaît en déclarant la directive `ServerName` dans un fichier dédié :

```bash
echo "ServerName glpi" > /etc/apache2/conf-available/servername.conf
a2enconf servername
```

GLPI recommande aussi d’activer l’option `session.cookie_httponly`. Elle empêche les scripts JavaScript de lire le cookie de session, ce qui protège contre le vol de session par une attaque XSS. Dans `/etc/php/8.4/apache2/php.ini`, la ligne devient :

```ini
session.cookie_httponly = On
```

<p align="center"><img src="captures/042-configuration-de-php.png" alt="configuration-de-php" width="660"></p>

Après un redémarrage d’Apache (`systemctl restart apache2`), l’adresse `http://192.168.0.225` affiche la page d’installation de GLPI :

<p align="center"><img src="captures/043-configuration-d-apache.png" alt="configuration-d-apache" width="550"></p>

Ce résultat confirme que le VirtualHost pointe bien vers le dossier `/var/www/glpi/public`.

### Assistant d’installation web

On clique sur **Aller à la page d’installation**, puis on choisit la langue **Français** et on accepte la licence GPL :

<p align="center"><img src="captures/044-assistant-d-installation.png" alt="assistant-d-installation" width="553"></p>

L’étape 0 vérifie la compatibilité du serveur : tous les prérequis obligatoires doivent être validés. Des avertissements orange peuvent apparaître pour des éléments facultatifs, sans bloquer l’installation.

<p align="center"><img src="captures/045-assistant-d-installation.png" alt="assistant-d-installation" width="746"></p>

L’étape 1 demande les informations de connexion à la base de données :

| Champ | Valeur |
|---|---|
| Serveur SQL (MariaDB ou MySQL) | localhost |
| Utilisateur SQL | glpiuser |
| Mot de passe SQL | mot de passe de glpiuser |

<p align="center"><img src="captures/046-assistant-d-installation.png" alt="assistant-d-installation" width="725"></p>

Le serveur SQL renseigné est `localhost`, car la base MariaDB est hébergée sur le même serveur que GLPI. Dans une architecture plus importante, la base pourrait être déportée sur un serveur dédié : on indiquerait alors son adresse IP.

La connexion réussit. On sélectionne la base existante **glpidb**, puisque `glpiuser` n’a pas le droit d’en créer une autre :

<p align="center"><img src="captures/047-assistant-d-installation.png" alt="assistant-d-installation" width="153"></p>

GLPI initialise ensuite les tables de la base. À l’étape de collecte de données, l’envoi des statistiques d’utilisation à Teclib’ peut être décoché :

<p align="center"><img src="captures/048-assistant-d-installation.png" alt="assistant-d-installation" width="737"></p>

L’installation est terminée :

<p align="center"><img src="captures/049-assistant-d-installation.png" alt="assistant-d-installation" width="591"></p>

L’assistant indique les quatre comptes créés par défaut :

| Identifiant | Mot de passe | Profil |
|---|---|---|
| glpi | glpi | Super-Admin |
| tech | tech | Technicien |
| normal | normal | Utilisateur normal |
| post-only | postonly | Self-Service |

Ces mots de passe sont connus de tout le monde : ils doivent être changés immédiatement. Le compte `glpiuser` sert uniquement à GLPI pour accéder à MariaDB ; les comptes ci-dessus servent à se connecter à l’interface web.

### Sécurisation de GLPI après l’installation

À la première connexion avec le compte `glpi`, GLPI affiche des alertes de sécurité. Le fichier `install.php`, qui permet de relancer l’installation, est d’abord supprimé : laissé sur le serveur, il pourrait permettre à un attaquant de réinitialiser GLPI.

```bash
rm /var/www/glpi/install/install.php
```

Les mots de passe par défaut sont ensuite changés depuis **Administration → Utilisateurs** :

<p align="center"><img src="captures/050-securisation-de-glpi.png" alt="securisation-de-glpi" width="209"></p>

On ouvre le compte **glpi** :

<p align="center"><img src="captures/051-securisation-de-glpi.png" alt="securisation-de-glpi" width="242"></p>

On saisit un nouveau mot de passe dans les champs **Mot de passe** et **Confirmation mot de passe**, puis on sauvegarde :

<p align="center"><img src="captures/052-securisation-de-glpi.png" alt="securisation-de-glpi" width="355"></p>

L’opération est répétée pour les comptes **tech**, **normal** et **post-only**. S’ils ne servent pas, ces comptes peuvent aussi être désactivés en décochant **Actif** dans leur fiche.

Après reconnexion avec le nouveau mot de passe, le tableau de bord s’affiche sans alerte de sécurité :

<p align="center"><img src="captures/053-securisation-de-glpi.png" alt="securisation-de-glpi" width="284"></p>

Les chiffres visibles sur le tableau de bord sont des données de démonstration fournies par GLPI quand le parc est vide. Elles sont désactivées avec le bouton **Désactiver les données de démonstration**, pour afficher l’état réel du parc :

<p align="center"><img src="captures/054-securisation-de-glpi.png" alt="securisation-de-glpi" width="750"></p>

GLPI 11.0.13 est désormais installé et sécurisé : base de données dédiée avec un utilisateur aux droits limités, site web pointant vers le dossier public, cookies de session protégés, fichier d’installation supprimé et mots de passe par défaut modifiés.

---

[Sommaire](README.md) · [II. Virtualisation →](Partie-II-virtualisation.md)
