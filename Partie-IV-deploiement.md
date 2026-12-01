# IV. Déploiement

[← III. Plugin GLPI Inventory](Partie-III-plugin-glpi-inventory.md) · [Sommaire](README.md) · [V. Bonus : autres plugins →](Partie-V-bonus-plugins.md)

**Dans cette partie :**

- [1) Vérification des modules de l’agent](#1-vérification-des-modules-de-lagent)
- [2) Préparation : stocker l’application et préparer les paquets](#2-préparation--stocker-lapplication-et-préparer-les-paquets)
- [3) Création des tâches](#3-création-des-tâches)
- [4) Forcer le déploiement](#4-forcer-le-déploiement)

---

L’objectif de cette partie est d’installer un paquet sur une machine inventoriée par un agent GLPI, grâce à un script batch ou shell.

Chez Alpinov Logistique, installer un logiciel poste par poste sur 90 machines réparties sur deux sites prendrait des jours. Le plugin GLPI Inventory permet de **déployer des logiciels à distance** : le technicien prépare un **paquet** dans GLPI (les fichiers et les commandes à exécuter), crée une **tâche** qui désigne les ordinateurs ciblés, et les agents GLPI installent le paquet automatiquement lors de leur contact avec le serveur.

Pour illustrer le déploiement, on installe :

- **7-Zip** sur le poste Windows, avec un script **batch** ;
- **htop** (un moniteur de ressources en ligne de commande) sur le poste Linux, avec un script **shell**.

## 1) Vérification des modules de l’agent

Un agent GLPI est composé de **modules**, chacun chargé d’un type de tâche :

- **Inventory** : l’inventaire du poste (utilisé dans la partie III) ;
- **Deploy** : le déploiement de paquets ;
- **Collect** : la collecte d’informations ciblées sur le poste (clé de registre, fichier, requête WMI…).

### Agent Linux

L’installeur Linux propose plusieurs types d’installation : le type **typical**, utilisé dans la partie III, n’installe que l’inventaire. Le type **all** installe tous les modules. L’installeur est donc relancé sur tp1-vm01 avec ce type, puis on liste les modules disponibles :

```bash
perl glpi-agent-1.21-linux-installer.pl --server=http://192.168.0.225/ --type=all --runnow
glpi-agent --list-tasks
```

<p align="center"><img src="captures/188-modules-agent-linux.png" alt="modules-agent-linux" width="750"></p>

L’agent Linux dispose maintenant de tous ses modules, dont **Inventory**, **Deploy** et **Collect**. Les autres modules (NetDiscovery, NetInventory, ESX, WakeOnLan, RemoteInventory) servent à la découverte et à l’inventaire du réseau, à l’inventaire de serveurs VMware ESX, au réveil des postes à distance et à l’inventaire distant. La ligne **Planned tasks** confirme que l’agent est configuré pour exécuter toutes ces tâches.

### Agent Windows

Sous Windows, l’installation **Typical** de la partie III n’a pas non plus installé les modules Deploy et Collect. L’installation est modifiée pour ajouter tous les modules, depuis l’Invite de commandes en administrateur, dans le dossier qui contient l’installeur :

```bat
cd %USERPROFILE%\Downloads
msiexec /i GLPI-Agent-1.21-x64.msi ADDLOCAL=ALL SERVER=http://192.168.0.225/ /passive
"C:\Program Files\GLPI-Agent\glpi-agent.bat" --list-tasks
```

<p align="center"><img src="captures/189-modules-agent-windows.png" alt="modules-agent-windows" width="736"></p>

L’agent Windows dispose lui aussi des modules **Inventory**, **Deploy** et **Collect**, nécessaires au déploiement. Seul le module WakeOnLan n’apparaît pas sous Windows, ce qui n’a pas d’incidence ici.

### Vérification dans GLPI

Dans **Administration → GLPI Inventory**, menu **Général → Gestion des agents**, la section **Tâches supportées** de chaque fiche d’agent indique les modules déclarés lors de son dernier contact avec le serveur :

<p align="center"><img src="captures/190-verification-dans-glpi.png" alt="verification-dans-glpi" width="750"></p>

**Inventaire d’ordinateur**, **Déploiement de paquets** et **Récolter des données** sont cochés en vert : les deux agents disposent des modules nécessaires au déploiement.

## 2) Préparation : stocker l’application et préparer les paquets

### Stockage des fichiers sur le serveur

Les fichiers à déployer (installeurs et scripts) sont stockés sur le serveur GLPI, dans un dossier prévu par le plugin. Les agents les téléchargent ensuite depuis le serveur au moment du déploiement. On les dépose directement sur le serveur, ce qui évite la limite de taille des envois par le navigateur.

Sur la VM GLPI, en root, on crée le dossier de dépôt du plugin et on le donne à Apache :

```bash
mkdir -p /var/www/glpi/files/_plugins/glpiinventory/upload
chown -R www-data:www-data /var/www/glpi/files/_plugins/glpiinventory
```

L’installeur de **7-Zip** pour Windows 64 bits est téléchargé sur le site officiel [7-zip.org](https://www.7-zip.org), renommé `7zip-x64.exe`, puis envoyé sur le serveur avec `scp` :

```powershell
scp 7zip-x64.exe clara@192.168.0.225:/tmp/
```

<p align="center"><img src="captures/191-stockage-des-fichiers.png" alt="stockage-des-fichiers" width="750"></p>

Sur le serveur, le fichier est déplacé dans le dossier de dépôt :

```bash
mv /tmp/7zip-x64.exe /var/www/glpi/files/_plugins/glpiinventory/upload/
```

Le script batch d’installation est créé dans ce dossier avec `nano`, sous le nom `install-7zip.bat` :

```bat
@echo off
REM Installation silencieuse de 7-Zip
"%~dp07zip-x64.exe" /S
exit /b %errorlevel%
```

| Ligne | Rôle |
|---|---|
| `@echo off` | N’affiche pas les commandes pendant leur exécution |
| `REM …` | Commentaire, non exécuté |
| `"%~dp07zip-x64.exe" /S` | Lance l’installeur depuis le dossier du script (`%~dp0`), où l’agent a téléchargé les fichiers. L’option `/S` lance une installation **silencieuse**, sans fenêtre ni question |
| `exit /b %errorlevel%` | Renvoie le code de retour de l’installeur : 0 si l’installation a réussi |

Le script shell `install-htop.sh` est créé de la même façon pour Linux :

```bash
#!/bin/bash
# Installation de htop
export DEBIAN_FRONTEND=noninteractive
apt-get update
apt-get install -y htop
```

Il installe htop avec apt-get, en mode non interactif. Les fichiers sont enfin rendus à Apache, puis listés :

```bash
chown -R www-data:www-data /var/www/glpi/files/_plugins/glpiinventory/upload
ls -l /var/www/glpi/files/_plugins/glpiinventory/upload/
```

<p align="center"><img src="captures/192-stockage-des-fichiers.png" alt="stockage-des-fichiers" width="650"></p>

Le dossier de dépôt contient les trois fichiers nécessaires au déploiement : l’installeur `7zip-x64.exe` et le script `install-7zip.bat` pour Windows, et le script `install-htop.sh` pour Linux. Ils appartiennent à l’utilisateur `www-data`, ce qui permet à GLPI de les lire pour les intégrer aux paquets.

Le script ayant été écrit sous Linux, ses fins de ligne sont ensuite converties au format Windows (CRLF), pour qu’il soit correctement lu par `cmd` (sa taille passe de 92 à 96 octets, un caractère étant ajouté à chacune des 4 lignes) :

```bash
sed -i 's/$/\r/' /var/www/glpi/files/_plugins/glpiinventory/upload/install-7zip.bat
```

### Paquet Windows

Les paquets se créent dans **Administration → GLPI Inventory**, menu **Déployer → Gestion de paquets** :

<p align="center"><img src="captures/193-paquet-windows.png" alt="paquet-windows" width="120"></p>

On crée le paquet `Installation 7-Zip`. Dans l’onglet **Actions sur le paquet**, partie **Fichiers**, les deux fichiers `7zip-x64.exe` et `install-7zip.bat` sont ajoutés avec **Télécharger depuis le serveur** :

<p align="center"><img src="captures/194-paquet-windows.png" alt="paquet-windows" width="625"></p>

Dans la partie **Actions**, on ajoute une **Commande** :

- **Libellé de l’action** : Exécuter le script d’installation ;
- **Commande à exécuter** : `cmd /c install-7zip.bat` ;
- contrôle : **Le code de retour est 0**.

<p align="center"><img src="captures/195-paquet-windows.png" alt="paquet-windows" width="630"></p>

Le contrôle du code de retour permet à l’agent de signaler à GLPI si l’installation a réussi (code 0) ou échoué. Un paquet ne peut pas être modifié tant qu’une tâche active l’utilise : le plugin protège ainsi les agents contre un paquet en cours de modification.

### Paquet Linux

Le paquet `Installation htop` est créé de la même façon :

<p align="center"><img src="captures/196-paquet-linux.png" alt="paquet-linux" width="616"></p>

Le fichier `install-htop.sh` y est ajouté :

<p align="center"><img src="captures/197-paquet-linux.png" alt="paquet-linux" width="617"></p>

Avec l’action **Commande** `bash install-htop.sh`, et le contrôle **Le code de retour est 0** :

<p align="center"><img src="captures/198-paquet-linux.png" alt="paquet-linux" width="750"></p>

Les deux paquets regroupent chacun les fichiers à transférer sur le poste et la commande à exécuter.

## 3) Création des tâches

Une **tâche** associe un paquet (la **cible** : ce qu’on déploie) à des ordinateurs (les **acteurs** : qui l’exécute). Le plugin n’accepte qu’un seul job par tâche : on crée donc une tâche pour Windows et une tâche pour Linux, en réutilisant les groupes créés dans la partie III.

Les tâches se créent dans **Administration → GLPI Inventory**, menu **Tâches → Gestion des tâches** :

<p align="center"><img src="captures/199-creation-des-taches.png" alt="creation-des-taches" width="131"></p>

On crée la tâche `Déploiement 7-Zip Windows`, en cochant **Activé** : seule une tâche active peut être préparée et exécutée.

<p align="center"><img src="captures/200-creation-des-taches.png" alt="creation-des-taches" width="499"></p>

Dans l’onglet **Configuration du job**, on ajoute le job `Installer 7-Zip`, avec la méthode **Déploiement de package** :

<p align="center"><img src="captures/201-creation-des-taches.png" alt="creation-des-taches" width="507"></p>

La **cible** est le paquet **Installation 7-Zip** :

<p align="center"><img src="captures/202-creation-des-taches.png" alt="creation-des-taches" width="340"></p>

L’**acteur** est le groupe d’inventaire **Postes Windows** :

<p align="center"><img src="captures/203-creation-des-taches.png" alt="creation-des-taches" width="493"></p>

<p align="center"><img src="captures/204-creation-des-taches.png" alt="creation-des-taches" width="360"></p>

La tâche `Déploiement htop Linux` est créée de la même façon, avec le paquet **Installation htop** et le groupe **Postes Linux** :

<p align="center"><img src="captures/205-creation-des-taches.png" alt="creation-des-taches" width="332"></p>

Grâce aux groupes de la partie III, chaque paquet vise automatiquement les bons postes : tout nouveau poste Debian rejoindra le groupe dynamique Postes Linux et recevra htop sans modifier la tâche.

## 4) Forcer le déploiement

Par défaut, les agents récupèrent leurs tâches lors de leur prochain contact avec le serveur. Pour le TP, on force l’exécution immédiate, côté serveur puis côté agent.

### Configuration de l’adresse du plugin dans les agents

Pour l’inventaire, les agents envoient leurs données à l’adresse racine du serveur. Pour les tâches du plugin, comme le déploiement, ils doivent interroger directement le plugin GLPI Inventory. Le plugin ayant été installé dans le dossier `plugins`, son adresse est `http://192.168.0.225/plugins/glpiinventory/` (pour un plugin installé depuis le Marketplace, ce serait `/marketplace/glpiinventory/`). Cette adresse gère à la fois l’inventaire et les tâches du plugin.

Sur le poste Windows, la valeur **server** de la clé `HKEY_LOCAL_MACHINE\SOFTWARE\GLPI-Agent` est remplacée par cette adresse dans l’Éditeur du Registre, puis le service de l’agent est redémarré :

```bat
net stop glpi-agent
net start glpi-agent
```

Sur tp1-vm01, l’adresse est enregistrée dans le fichier de configuration créé par l’installeur. On le repère, puis on remplace la ligne `server` avec `nano` :

```bash
grep -r "^server" /etc/glpi-agent/
nano /etc/glpi-agent/conf.d/00-install.cfg
```

```text
server = http://192.168.0.225/plugins/glpiinventory/
```

```bash
systemctl restart glpi-agent
```

Les deux agents interrogent désormais le plugin GLPI Inventory, ce qui leur permet de récupérer les tâches de déploiement.

### Démarrage forcé des tâches

Les tâches et leur suivi se trouvent dans le menu **Tâches** du plugin, avec **Gestion des tâches** et **Supervision / Logs** :

<p align="center"><img src="captures/206-demarrage-force.png" alt="demarrage-force" width="135"></p>

Dans chaque tâche, le bouton **Forcer le démarrage** ⚡ apparaît à côté de **Sauvegarder** dès que la tâche est active. GLPI prépare alors un job pour chaque agent concerné. Dans **Supervision / Logs**, un clic sur le nom de chaque tâche affiche ses compteurs (**Préparé**, **En cours**, **Succès**, **En erreur**) : le job est d’abord au statut **Préparé**, en attendant que l’agent vienne le chercher.

### Exécution par les agents

Les agents sont ensuite lancés sur chaque poste. Sur le poste Windows, dans l’Invite de commandes en administrateur :

```bat
"C:\Program Files\GLPI-Agent\glpi-agent.bat" --force
```

Sur tp1-vm01, en root :

```bash
glpi-agent --force
grep -i deploy /var/log/glpi-agent.log | tail -n 20
```

```text
[Mon Nov 30 16:13:39 2026][info] running task Deploy
[Mon Nov 30 16:13:39 2026][debug] File part URL: http://192.168.0.225/plugins/glpiinventory/b/deploy/?action=getFilePart&file=/a/a9/a94f2282…
[Mon Nov 30 16:13:44 2026][debug] Free space on /var/lib/glpi-agent/http:__192.168.0.225_plugins_glpiinventory/deploy: 5895
[Mon Nov 30 16:13:47 2026][debug] target server0: init event for Deploy task
```

Chaque agent contacte le plugin, récupère son job, télécharge les fichiers du paquet depuis le serveur GLPI, puis exécute le script d’installation. Le journal de l’agent Linux montre ces étapes : lancement de la tâche Deploy, téléchargement du fichier du paquet et vérification de l’espace disque disponible (en Mo).

### Vérification

Dans **Supervision / Logs**, le job Windows **Installer 7-Zip** est passé au statut **Succès** :

<p align="center"><img src="captures/207-verification-du-deploiement.png" alt="verification-du-deploiement" width="750"></p>

Tout comme le job Linux **Installer htop** :

<p align="center"><img src="captures/208-verification-du-deploiement.png" alt="verification-du-deploiement" width="672"></p>

Sur le poste Windows, 7-Zip est bien installé dans `C:\Program Files\7-Zip` :

<p align="center"><img src="captures/209-verification-du-deploiement.png" alt="verification-du-deploiement" width="598"></p>

Sur tp1-vm01, la commande `htop` se lance :

<p align="center"><img src="captures/210-verification-du-deploiement.png" alt="verification-du-deploiement" width="750"></p>

Les deux déploiements ont réussi : 7-Zip est installé sur le poste Windows et htop sur le poste Linux, sans aucune intervention directe sur les postes. La supervision de GLPI permet de suivre le résultat de chaque déploiement, poste par poste.

**Conclusion de la partie IV**

Le module de déploiement du plugin GLPI Inventory a permis d’installer un logiciel à distance sur un poste Windows et sur un poste Linux, à l’aide de scripts batch et shell. Les fichiers sont centralisés sur le serveur GLPI, les paquets décrivent les actions à réaliser, et les tâches les associent aux groupes d’ordinateurs. Le service informatique peut ainsi installer ou mettre à jour un logiciel sur tout le parc depuis une seule interface, avec un suivi du résultat poste par poste.

---

[← III. Plugin GLPI Inventory](Partie-III-plugin-glpi-inventory.md) · [Sommaire](README.md) · [V. Bonus : autres plugins →](Partie-V-bonus-plugins.md)
