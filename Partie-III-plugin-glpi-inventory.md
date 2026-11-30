# III. Plugin GLPI Inventory

[← II. Virtualisation](Partie-II-virtualisation.md) · [Sommaire](README.md) · [IV. Déploiement →](Partie-IV-deploiement.md)

**Dans cette partie :**

- [1) Installation du plugin et des agents](#1-installation-du-plugin-et-des-agents)
- [2) Intégration des clients dans des groupes](#2-intégration-des-clients-dans-des-groupes)
- [3) Informations administratives des fiches](#3-informations-administratives-des-fiches)
- [4) Vérification du calcul de la valeur nette comptable](#4-vérification-du-calcul-de-la-valeur-nette-comptable)
- [5) Fiches de logs, y compris pour l’agent](#5-fiches-de-logs-y-compris-pour-lagent)

---

Chez Alpinov Logistique, le parc compte environ 90 postes répartis sur deux sites. Les saisir à la main, même avec un gabarit, prendrait du temps, et les fiches deviendraient vite fausses (logiciels installés, mémoire ajoutée, changement d’utilisateur…). On met donc en place l’**inventaire automatique** :

- un **agent GLPI** est installé sur chaque poste. Il collecte les informations matérielles et logicielles de la machine (processeur, mémoire, disques, système d’exploitation, logiciels, cartes réseau…) et les envoie régulièrement au serveur GLPI ;
- GLPI reçoit ces informations et crée ou met à jour automatiquement la fiche de chaque poste ;
- le **plugin GLPI Inventory** ajoute des fonctions avancées : groupes de machines, tâches planifiées, découverte et inventaire du réseau, déploiement de logiciels.

Depuis GLPI 10, l’inventaire de base est intégré à GLPI (inventaire natif) : le plugin GLPI Inventory, successeur de FusionInventory, ajoute les fonctions avancées.

## 1) Installation du plugin et des agents

### Activation de l’inventaire natif

Avant tout, GLPI doit être autorisé à recevoir des inventaires : cette fonction est désactivée par défaut. Dans **Administration → Inventaire**, on coche **Activer l’inventaire**, puis on sauvegarde :

<p align="center"><img src="captures/134-activation-de-l-inventaire.png" alt="activation-de-l-inventaire" width="486"></p>

GLPI accepte désormais les inventaires envoyés par les agents.

### Installation du plugin GLPI Inventory

Le Marketplace intégré à GLPI nécessite un enregistrement GLPI Network. Le plugin est donc installé manuellement, à partir de l’archive officielle publiée sur GitHub. On choisit la version **1.6.12**, prévue pour GLPI 11 (de la version 11.0.2 à 11.0.x) ; la version 1.7 vise GLPI 12.

Sur la VM, en root, on installe l’outil de décompression bzip2, puis on télécharge l’archive :

```bash
apt install -y bzip2
cd /tmp
wget https://github.com/glpi-project/glpi-inventory-plugin/releases/download/1.6.12/glpi-glpiinventory-1.6.12.tar.bz2
```

<p align="center"><img src="captures/135-installation-du-plugin.png" alt="installation-du-plugin" width="750"></p>

L’archive est décompressée dans le dossier des plugins de GLPI, puis les fichiers sont donnés à l’utilisateur d’Apache :

```bash
tar -xjf glpi-glpiinventory-1.6.12.tar.bz2 -C /var/www/glpi/plugins/
ls /var/www/glpi/plugins/
chown -R www-data:www-data /var/www/glpi/plugins/glpiinventory
```

<p align="center"><img src="captures/136-installation-du-plugin.png" alt="installation-du-plugin" width="399"></p>

Dans GLPI, le plugin apparaît dans **Configuration → Plugins**, onglet **Installé**. On clique sur **Installer**, puis sur **Activer** :

<p align="center"><img src="captures/137-installation-du-plugin.png" alt="installation-du-plugin" width="534"></p>

Le plugin est activé, et un nouveau menu **Administration → GLPI Inventory** est apparu :

<p align="center"><img src="captures/138-installation-du-plugin.png" alt="installation-du-plugin" width="186"></p>

### Installation de l’agent sur un poste Windows

Le client Windows est un poste de travail situé sur le même réseau que le serveur GLPI. On utilise la dernière version de l’agent, **GLPI Agent 1.21**, téléchargée depuis la [page des versions du projet](https://github.com/glpi-project/glpi-agent/releases) : `GLPI-Agent-1.21-x64.msi`.

L’installation est lancée avec les options par défaut et le type **Typical** :

<p align="center"><img src="captures/139-agent-windows.png" alt="agent-windows" width="424"></p>

À l’écran **Choose Targets**, le champ **Remote Targets** indique à l’agent l’adresse du serveur auquel envoyer ses inventaires par le réseau : ici, l’adresse IP fixe du serveur GLPI, `http://192.168.0.225/`. Le champ **Local Target**, qui permet d’enregistrer l’inventaire dans un fichier, n’est pas utilisé.

<p align="center"><img src="captures/140-agent-windows.png" alt="agent-windows" width="470"></p>

L’option **Quick installation** est cochée lorsqu’elle est proposée, puis l’installation est lancée avec **Install**.

Une fois l’installation terminée, l’agent fonctionne en tant que service Windows. Au premier lancement, il ne contacte pas immédiatement le serveur : il planifie son premier envoi après un délai aléatoire, pour éviter que tous les postes d’un parc envoient leur inventaire au même moment. Un premier inventaire est donc forcé depuis la page web locale de l’agent, `http://localhost:62354`, avec le lien **Force an inventory** :

<p align="center"><img src="captures/141-agent-windows.png" alt="agent-windows" width="549"></p>

Le même résultat s’obtient en ligne de commande, depuis l’Invite de commandes en administrateur. Les options `--logger=stderr` et `--debug` affichent alors le fonctionnement détaillé de l’agent : collecte des informations du poste (logiciels, stockage, périphériques, utilisateurs…), puis envoi au serveur.

```bat
"C:\Program Files\GLPI-Agent\glpi-agent.bat" --logger=stderr --debug --force
```

Le poste apparaît alors dans **Parc → Ordinateurs** :

<p align="center"><img src="captures/142-agent-windows.png" alt="agent-windows" width="750"></p>

GLPI a renseigné automatiquement son fabricant, son modèle, son numéro de série et son système d’exploitation, sans aucune saisie manuelle. Contrairement au poste PC-ALP-001, saisi avec le gabarit, ces informations proviennent directement de la machine et seront mises à jour à chaque inventaire. La fiche contient aussi ses **composants** :

<p align="center"><img src="captures/143-agent-windows.png" alt="agent-windows" width="750"></p>

Ses **logiciels** installés :

<p align="center"><img src="captures/144-agent-windows.png" alt="agent-windows" width="750"></p>

Et son **système d’exploitation** :

<p align="center"><img src="captures/145-agent-windows.png" alt="agent-windows" width="750"></p>

### Installation de l’agent sur un poste Linux

Le client Linux est la VM **TP1-VM01**, sous Debian 13, déjà présente sur l’hyperviseur Proxmox. Avant d’installer l’agent, on vérifie qu’elle peut communiquer avec le serveur GLPI. Dans **Matériel → Carte réseau (net0)**, sa carte est bien reliée au pont **vmbr0**, sans VLAN, comme la VM GLPI :

<p align="center"><img src="captures/146-agent-linux.png" alt="agent-linux" width="605"></p>

Dans la VM, l’adresse IP est bien de la forme `192.168.0.x/24`, comme celle du serveur :

```bash
ip a
```

<p align="center"><img src="captures/147-agent-linux.png" alt="agent-linux" width="750"></p>

Les tests de ping confirment que la VM joint le serveur GLPI et Internet :

```bash
ping -c 2 192.168.0.225
ping -c 2 deb.debian.org
```

<p align="center"><img src="captures/148-agent-linux.png" alt="agent-linux" width="467"></p>

<p align="center"><img src="captures/149-agent-linux.png" alt="agent-linux" width="532"></p>

Le paquet `openssh-server` étant déjà installé, le service SSH est simplement activé (`systemctl enable --now ssh`) pour administrer la VM depuis le PC. On installe ensuite les outils nécessaires et on télécharge l’installeur Linux de l’agent :

```bash
apt install -y perl wget
wget https://github.com/glpi-project/glpi-agent/releases/download/1.21/glpi-agent-1.21-linux-installer.pl
```

<p align="center"><img src="captures/150-agent-linux.png" alt="agent-linux" width="750"></p>

L’installation est lancée en indiquant l’adresse du serveur GLPI, avec un premier inventaire immédiat :

```bash
perl glpi-agent-1.21-linux-installer.pl --server=http://192.168.0.225/ --runnow
```

<p align="center"><img src="captures/151-agent-linux.png" alt="agent-linux" width="750"></p>

L’installeur configure l’adresse du serveur et crée le service `glpi-agent`, lancé automatiquement au démarrage :

```bash
systemctl status glpi-agent
```

<p align="center"><img src="captures/152-agent-linux.png" alt="agent-linux" width="750"></p>

Le poste **tp1-vm01** apparaît dans **Parc → Ordinateurs**, à côté du poste Windows :

<p align="center"><img src="captures/153-agent-linux.png" alt="agent-linux" width="750"></p>

Sa fiche contient elle aussi ses composants, ses logiciels et son système d’exploitation :

<p align="center"><img src="captures/154-agent-linux.png" alt="agent-linux" width="750"></p>

<p align="center"><img src="captures/155-agent-linux.png" alt="agent-linux" width="750"></p>

<p align="center"><img src="captures/156-agent-linux.png" alt="agent-linux" width="750"></p>

**Conclusion du point 1**

L’inventaire natif est activé, le plugin GLPI Inventory installé, et un agent GLPI déployé sur un poste Windows et sur un poste Linux. Les deux machines remontent automatiquement dans le parc, avec des informations mises à jour à chaque inventaire.

## 2) Intégration des clients dans des groupes

Chez Alpinov Logistique, les postes Windows et Linux ne se gèrent pas de la même façon : ce ne sont pas les mêmes logiciels à déployer, ni les mêmes mises à jour ou scripts. Le plugin GLPI Inventory permet donc de rassembler les ordinateurs dans des **groupes**, qui servent ensuite de cible à ses tâches (inventaire planifié, déploiement de logiciels…).

Le plugin propose deux types de groupes :

- le **groupe statique** : on ajoute les ordinateurs **un par un, à la main**. La liste ne change que si un technicien la modifie ;
- le **groupe dynamique** : on définit des **critères de recherche** (par exemple, le système d’exploitation). GLPI ajoute et retire automatiquement les ordinateurs qui correspondent aux critères.

Pour illustrer les deux, on crée un groupe statique pour le poste Windows et un groupe dynamique pour les postes Linux.

### Groupe statique « Postes Windows »

Les groupes se gèrent dans **Administration → GLPI Inventory**, menu **Général → Groupe d’ordinateurs** :

<p align="center"><img src="captures/157-groupe-statique.png" alt="groupe-statique" width="186"></p>

On crée le groupe `Postes Windows`, de type **Groupe statique** :

<p align="center"><img src="captures/158-groupe-statique.png" alt="groupe-statique" width="673"></p>

Dans l’onglet **Critères**, on coche le poste **DESKTOP-1QLEJ6F**, puis on choisit l’action **Ajouter au groupe statique** :

<p align="center"><img src="captures/159-groupe-statique.png" alt="groupe-statique" width="262"></p>

Le groupe affiche alors le poste rattaché :

<p align="center"><img src="captures/160-groupe-statique.png" alt="groupe-statique" width="171"></p>

<p align="center"><img src="captures/161-groupe-statique.png" alt="groupe-statique" width="750"></p>

Le groupe statique Postes Windows contient le poste DESKTOP-1QLEJ6F, ajouté manuellement par une action de masse. Il ne changera que si un technicien y ajoute ou en retire des ordinateurs.

### Groupe dynamique « Postes Linux »

On crée ensuite le groupe `Postes Linux`, de type **Groupe dynamique** :

<p align="center"><img src="captures/162-groupe-dynamique.png" alt="groupe-dynamique" width="537"></p>

Tant qu’aucun critère n’est défini, un groupe dynamique contient tous les ordinateurs du parc. Dans l’onglet **Critères**, on définit donc le critère **Système d’exploitation - Nom** **contient** `Debian` :

<p align="center"><img src="captures/163-groupe-dynamique.png" alt="groupe-dynamique" width="464"></p>

Après l’enregistrement du critère, l’onglet **Éléments rattachés** ne contient plus que la VM tp1-vm01, dont le système est Debian GNU/Linux 13 (trixie) :

<p align="center"><img src="captures/164-groupe-dynamique.png" alt="groupe-dynamique" width="750"></p>

Le poste Windows et le poste saisi manuellement, qui ne correspondent pas au critère, ont été automatiquement exclus. Tout nouveau poste Debian équipé de l’agent rejoindra ce groupe dès son premier inventaire, sans intervention du technicien.

**Conclusion du point 2**

Les deux clients ont été intégrés dans des groupes d’ordinateurs du plugin GLPI Inventory : le poste Windows dans un groupe statique, géré manuellement, et le poste Linux dans un groupe dynamique, alimenté automatiquement selon le système d’exploitation. Le groupe dynamique est le plus adapté à un parc qui évolue, car il reste à jour sans intervention du technicien.

## 3) Informations administratives des fiches

L’inventaire automatique renseigne les informations **techniques** d’un ordinateur, mais pas les informations **administratives et financières** : à qui il a été acheté, combien il a coûté, quand il a été mis en service, jusqu’à quand il est garanti. Ces informations sont pourtant indispensables pour :

- savoir si un poste en panne est encore **sous garantie** ;
- retrouver la **facture** ou le **bon de commande** d’un matériel ;
- préparer le **budget de renouvellement** du parc ;
- suivre la **valeur comptable** des équipements.

Dans GLPI, elles se trouvent dans l’onglet **Gestion** de chaque fiche, qu’il faut d’abord activer avec le bouton **Activer les informations financières et administratives** :

<p align="center"><img src="captures/165-informations-administratives.png" alt="informations-administratives" width="347"></p>

### Création du fournisseur

Le fournisseur fictif `Bureau Pro Grenoble`, revendeur informatique habituel d’Alpinov Logistique, est créé dans **Gestion → Fournisseurs**, avec le type de tiers `Revendeur informatique` et une adresse fictive :

<p align="center"><img src="captures/166-creation-du-fournisseur.png" alt="creation-du-fournisseur" width="750"></p>

Il pourra être associé à tous les matériels qu’il a vendus.

### Informations administratives du poste Windows

Dans l’onglet **Gestion** du poste **DESKTOP-1QLEJ6F**, on clique sur **Activer les informations financières et administratives** :

<p align="center"><img src="captures/167-poste-windows.png" alt="poste-windows" width="358"></p>

Les champs sont ensuite remplis :

| Champ | Valeur |
|---|---|
| Fournisseur | Bureau Pro Grenoble |
| Numéro de commande | CMD-2024-012 |
| Numéro d’immobilisation | IMM-2024-031 |
| Date d’achat | 15/01/2024 |
| Date de mise en service | 22/01/2024 |
| Valeur | 900 € |
| Numéro de facture | FAC-2024-0157 |
| Type d’amortissement | Linéaire |
| Durée d’amortissement | 3 ans |
| Date de début de garantie | 15/01/2024 |
| Durée de garantie | 36 mois |

<p align="center"><img src="captures/168-poste-windows.png" alt="poste-windows" width="750"></p>

La fiche contient désormais ses informations d’achat, sa date de mise en service, sa garantie et son mode d’amortissement. GLPI calcule automatiquement la date de fin de garantie et la valeur nette comptable.

### Informations administratives du poste Linux

La fiche de **tp1-vm01** est complétée de la même manière, mais avec un amortissement **dégressif** :

| Champ | Valeur |
|---|---|
| Fournisseur | Bureau Pro Grenoble |
| Numéro de commande | CMD-2025-004 |
| Numéro d’immobilisation | IMM-2025-009 |
| Date d’achat | 03/03/2025 |
| Date de mise en service | 10/03/2025 |
| Valeur | 1 200 € |
| Numéro de facture | FAC-2025-0042 |
| Type d’amortissement | Dégressif |
| Durée d’amortissement | 5 ans |
| Coefficient d’amortissement | 1,75 |
| Date de début de garantie | 03/03/2025 |
| Durée de garantie | 24 mois |

<p align="center"><img src="captures/169-poste-linux.png" alt="poste-linux" width="750"></p>

Le coefficient de 1,75 correspond au coefficient fiscal applicable en France pour une durée d’amortissement de cinq ou six ans.

**Conclusion du point 3**

Les fiches des deux postes, créées automatiquement par l’inventaire, ont été complétées avec leurs informations administratives et financières. Le service informatique dispose ainsi, en un seul endroit, des informations techniques et administratives de chaque matériel : garantie, facture, fournisseur et valeur. Deux méthodes d’amortissement ont été utilisées : linéaire sur trois ans pour le poste Windows, et dégressif sur cinq ans pour le poste Linux.

L’**amortissement** consiste à répartir le coût d’un matériel sur sa durée d’utilisation, pour tenir compte de son usure. En **linéaire**, le matériel perd la même valeur chaque année. En **dégressif**, il perd une forte valeur les premières années, puis de moins en moins, ce qui correspond mieux à la dépréciation rapide du matériel informatique. Ce qui reste s’appelle la **valeur nette comptable** : c’est le prix d’achat diminué des amortissements déjà constatés. Elle permet notamment d’identifier les équipements entièrement amortis, à renouveler en priorité.

## 4) Vérification du calcul de la valeur nette comptable

GLPI calcule automatiquement la valeur nette comptable (VNC) de chaque matériel. Pour vérifier ce calcul, on refait le tableau d’amortissement à la main et on le compare avec la valeur affichée par GLPI.

GLPI découpe l’amortissement par **exercice fiscal**, c’est-à-dire par année comptable de l’entreprise. Dans **Configuration → Générale**, onglet **Parc**, le champ **Fin de l’année fiscale** est réglé sur le **31 décembre** (valeur par défaut, affichée sous la forme 2005-12-31 : seuls le jour et le mois comptent) :

<p align="center"><img src="captures/170-exercice-fiscal.png" alt="exercice-fiscal" width="486"></p>

Chaque année d’amortissement va donc du 1er janvier au 31 décembre.

### Poste Windows : amortissement linéaire

Données : valeur 900 €, durée 3 ans, mise en service le 22/01/2024.

L’annuité complète est de 900 ÷ 3 = **300 € par an**. La première année est réduite au **prorata temporis** : le poste n’a été utilisé que du 22 janvier au 31 décembre 2024. GLPI compte les mois comme des mois de 30 jours, soit 11 mois et 9 jours = 339 jours sur 360. La première annuité est donc de 300 × 339 ÷ 360 = **282,50 €**.

| Année | Valeur en début d’année | Annuité | VNC en fin d’année |
|---|---|---|---|
| 2024 | 900,00 € | 282,50 € (prorata) | 617,50 € |
| 2025 | 617,50 € | 300,00 € | 317,50 € |
| 2026 | 317,50 € | 300,00 € | **17,50 €** |
| 2027 | 17,50 € | 17,50 € (solde) | 0,00 € |

L’onglet **Gestion** du poste DESKTOP-1QLEJ6F affiche la valeur calculée par GLPI :

<p align="center"><img src="captures/171-vnc-lineaire.png" alt="vnc-lineaire" width="221"></p>

GLPI affiche une valeur nette comptable de **17,50 €**, identique au calcul manuel. En amortissement linéaire, GLPI affiche la valeur à la fin de l’exercice en cours (2026). Le solde de 17,50 €, dû au prorata de la première année, sera amorti en 2027.

### Poste Linux : amortissement dégressif

Données : valeur 1 200 €, durée 5 ans, coefficient 1,75, achat le 03/03/2025.

Le taux dégressif est de (100 % ÷ 5) × 1,75 = **35 %**. En dégressif, le prorata se calcule en **mois entiers**, à partir du mois d’achat : de mars à décembre 2025, soit **10 mois**. Les trois premières années sont amorties en dégressif, puis les deux dernières en linéaire, quand le taux linéaire sur la durée restante devient plus intéressant.

| Année | Valeur en début d’année | Annuité | VNC en fin d’année |
|---|---|---|---|
| 2025 | 1 200,00 € | 1 200 × 35 % × 10/12 = 350,00 € | 850,00 € |
| 2026 | 850,00 € | 850 × 35 % = 297,50 € | 552,50 € |
| 2027 | 552,50 € | 552,50 × 35 % = 193,38 € | 359,13 € |
| 2028 | 359,13 € | 359,13 ÷ 2 = 179,56 € (linéaire) | 179,56 € |
| 2029 | 179,56 € | 179,56 € (solde) | 0,00 € |

L’onglet **Gestion** du poste tp1-vm01 affiche :

<p align="center"><img src="captures/172-vnc-degressif.png" alt="vnc-degressif" width="215"></p>

GLPI affiche une valeur nette comptable de **850,00 €**. En dégressif, tant que la fin de l’exercice en cours (31/12/2026) n’est pas atteinte, GLPI affiche la valeur en début d’exercice, soit la valeur à la fin de 2025. Elle passera à 552,50 € après le 31 décembre 2026. Le résultat est conforme au calcul manuel.

**Conclusion du point 4**

Le calcul manuel confirme donc les valeurs affichées par GLPI, en linéaire comme en dégressif. Il a aussi permis de comprendre comment GLPI applique le prorata la première année (en jours pour le linéaire, en mois pour le dégressif) et à quelle date il arrête la valeur affichée.

## 5) Fiches de logs, y compris pour l’agent

Les **journaux** (logs) enregistrent ce qui se passe sur un système : connexions, modifications, erreurs, inventaires reçus. Ils sont indispensables pour **diagnostiquer** un problème (par exemple, un poste qui ne remonte plus dans le parc), **tracer** les actions des utilisateurs et des administrateurs, et **détecter** un comportement anormal, comme des tentatives de connexion répétées.

Pour l’inventaire automatique, les journaux existent à deux endroits : **dans GLPI**, côté serveur, et **dans l’agent**, sur chaque poste. On configure et on consulte les deux.

### Niveau de journalisation de GLPI

GLPI enregistre plus ou moins d’événements selon son **niveau de journalisation**, de 1 (seulement les erreurs de connexion) à 5 (tout). Dans **Configuration → Générale**, onglet **Système**, on choisit le niveau **4 – Notices (add, delete, tracking)** :

<p align="center"><img src="captures/173-niveau-de-journalisation.png" alt="niveau-de-journalisation" width="750"></p>

GLPI enregistre désormais, en plus des connexions, les ajouts, les suppressions et le suivi des éléments. Le niveau 5 n’est pas retenu, car il produirait un volume de journaux trop important pour un usage quotidien.

### Journaux d’événements de GLPI

Les journaux se consultent dans **Administration → Journaux**. Dans GLPI 11, cette page liste les fichiers de journaux du serveur ; le fichier **event.log** contient les événements de l’application :

<p align="center"><img src="captures/174-journaux-d-evenements.png" alt="journaux-d-evenements" width="499"></p>

Chaque entrée indique la date, le service concerné (par exemple `login`), le niveau d’importance et un message. On y retrouve notamment les connexions des comptes du TP (glpi, l.bernard, t.martin), avec l’adresse IP du poste depuis lequel ils se sont connectés :

<p align="center"><img src="captures/175-journaux-d-evenements.png" alt="journaux-d-evenements" width="332"></p>

<p align="center"><img src="captures/176-journaux-d-evenements.png" alt="journaux-d-evenements" width="380"></p>

<p align="center"><img src="captures/177-journaux-d-evenements.png" alt="journaux-d-evenements" width="391"></p>

Le journal liste chronologiquement les actions réalisées sur le serveur, comme les connexions et les modifications d’éléments. Les inventaires envoyés par les agents n’y apparaissent pas : leur trace se trouve dans l’historique des fiches et dans les fiches des agents.

### Historique des fiches inventoriées

Chaque fiche d’ordinateur possède son propre historique, dans l’onglet **Historique** :

<p align="center"><img src="captures/178-historique-des-fiches.png" alt="historique-des-fiches" width="750"></p>

L’historique du poste DESKTOP-1QLEJ6F enregistre chaque modification avec sa date, son auteur, le champ modifié, l’ancienne et la nouvelle valeur. On y retrouve les informations financières ajoutées par l’administrateur (date d’achat, fournisseur, valeur, facture, garantie, amortissement), ainsi que l’ajout du poste au groupe Postes Windows. Certaines valeurs apparaissent sous forme de codes internes : le type d’amortissement **2** correspond au linéaire, et le fournisseur **1** à l’identifiant de Bureau Pro Grenoble. Le premier import réalisé par l’agent n’est pas historisé ligne par ligne, pour ne pas surcharger l’historique : seules les modifications détectées lors des inventaires suivants y apparaîtront.

### Fiches des agents dans GLPI

GLPI crée automatiquement une fiche pour chaque agent qui lui envoie un inventaire. Elle permet de vérifier que les agents fonctionnent et contactent régulièrement le serveur. Les agents sont listés dans **Administration → GLPI Inventory**, menu **Général → Gestion des agents** :

<p align="center"><img src="captures/179-fiches-des-agents.png" alt="fiches-des-agents" width="538"></p>

Fiche de l’agent du poste Windows **DESKTOP-1QLEJ6F** :

<p align="center"><img src="captures/180-fiches-des-agents.png" alt="fiches-des-agents" width="626"></p>

<p align="center"><img src="captures/181-fiches-des-agents.png" alt="fiches-des-agents" width="224"></p>

Fiche de l’agent du poste Linux **tp1-vm01** :

<p align="center"><img src="captures/182-fiches-des-agents.png" alt="fiches-des-agents" width="557"></p>

<p align="center"><img src="captures/183-fiches-des-agents.png" alt="fiches-des-agents" width="240"></p>

Chaque fiche indique la version de l’agent, l’ordinateur lié, l’adresse IP depuis laquelle il contacte le serveur, son port d’écoute et la date de son dernier contact. Elle liste aussi les tâches qu’il prend en charge. La comparaison des deux fiches montre une différence : l’agent Linux déclare sa version (1.21-1) et son port d’écoute (62354), alors que ces champs sont vides ou à 0 pour l’agent Windows. L’inventaire du poste Windows a en effet été envoyé par une commande manuelle exécutée au premier plan, qui ne transmet pas ces informations ; elles sont complétées au premier contact du service. Les deux agents utilisent bien la même version : le suffixe **-1** sous Linux correspond à la révision du paquet.

### Journaux de l’agent Windows

Sous Windows, la configuration de l’agent est stockée dans le Registre, sous la clé `HKEY_LOCAL_MACHINE\SOFTWARE\GLPI-Agent`. L’agent y écrit déjà ses journaux dans un fichier :

| Valeur | Contenu | Rôle |
|---|---|---|
| logger | File | Les journaux sont écrits dans un fichier |
| logfile | C:\Program Files\GLPI-Agent\logs\glpi-agent.log | Emplacement du fichier de journal |
| logfile-maxsize | 4 | Taille maximale du fichier, en Mo |
| debug | 1 | Niveau de détail augmenté (0 par défaut) |

La valeur **debug** est passée de 0 à 1 pour obtenir des journaux plus détaillés :

<p align="center"><img src="captures/184-journaux-agent-windows.png" alt="journaux-agent-windows" width="144"></p>

Le service de l’agent est redémarré pour prendre en compte le réglage, puis un inventaire est forcé :

```bat
net stop glpi-agent
net start glpi-agent
"C:\Program Files\GLPI-Agent\glpi-agent.bat" --force
notepad "C:\Program Files\GLPI-Agent\logs\glpi-agent.log"
```

<p align="center"><img src="captures/185-journaux-agent-windows.png" alt="journaux-agent-windows" width="750"></p>

Le fichier `glpi-agent.log`, limité en taille pour ne pas remplir le disque, montre maintenant chaque étape de l’inventaire, jusqu’à l’envoi au serveur.

### Journaux de l’agent Linux

Sous Linux, l’agent n’écrit pas dans un fichier par défaut : ses messages sont envoyés au journal système. On le configure pour qu’il écrive dans un fichier dédié, en créant `/etc/glpi-agent/conf.d/logs.cfg` :

```text
logger = file
logfile = /var/log/glpi-agent.log
logfile-maxsize = 4
debug = 1
```

<p align="center"><img src="captures/186-journaux-agent-linux.png" alt="journaux-agent-linux" width="338"></p>

Le fichier est placé dans le dossier `conf.d`, prévu pour les réglages personnalisés, afin de ne pas modifier le fichier de configuration principal de l’agent. Le service est redémarré, puis un inventaire est forcé :

```bash
systemctl restart glpi-agent
glpi-agent --force
tail -n 30 /var/log/glpi-agent.log
```

<p align="center"><img src="captures/187-journaux-agent-linux.png" alt="journaux-agent-linux" width="750"></p>

Le journal détaillé de l’agent est horodaté, avec le niveau **debug** sur chaque ligne. On y suit l’exécution des modules de collecte (processeur, cartes graphiques, virtualisation…), puis la comparaison avec le précédent inventaire : seules les sections ENVS et PROCESSES ont changé. L’agent applique alors un inventaire partiel (« Full inventory postponed: 2/14 ») : il n’envoie que les informations modifiées et ne transmet un inventaire complet qu’une fois sur quatorze, ce qui limite la charge sur le réseau et sur le serveur GLPI.

**Conclusion du point 5**

Les journaux sont désormais configurés côté serveur comme côté agents. En cas de problème, le technicien dispose ainsi des deux points de vue : ce que le serveur a reçu, et ce que l’agent a fait. En production, le niveau **debug** serait remis à 0 une fois les tests terminés, pour limiter la taille des journaux.

---

[← II. Virtualisation](Partie-II-virtualisation.md) · [Sommaire](README.md) · [IV. Déploiement →](Partie-IV-deploiement.md)
