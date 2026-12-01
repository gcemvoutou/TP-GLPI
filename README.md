# GLPI — Gestion de parc et helpdesk

![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-VE-E57000?logo=proxmox&logoColor=white)
![GLPI](https://img.shields.io/badge/GLPI-11.0.13-0B5394)
![Apache](https://img.shields.io/badge/Apache-2.4-D22128?logo=apache&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-11.8.9-003545?logo=mariadb&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.4.28-777BB4?logo=php&logoColor=white)
![GLPI Agent](https://img.shields.io/badge/GLPI%20Agent-1.21-0B5394)
![Fields](https://img.shields.io/badge/Fields-1.24.7-0B5394)
![Data Injection](https://img.shields.io/badge/Data%20Injection-2.15.12-0B5394)

## Présentation du projet

Ce TP consiste à installer **GLPI** (Gestionnaire Libre de Parc Informatique) de A à Z sur une machine virtuelle Debian hébergée sur Proxmox, puis à l’utiliser dans le contexte d’une entreprise fictive, **Alpinov Logistique** (85 salariés, deux sites).

Après l’installation du serveur LAMP et de GLPI, l’outil est adapté à l’organisation de l’entreprise : comptes et droits, cycle de vie d’un ticket selon ITIL, FAQ, personnalisation, gabarits et sauvegarde. Le plugin **GLPI Inventory** et des agents GLPI sont ensuite déployés sur un poste Windows et un poste Linux, pour l’inventaire automatique du parc puis le déploiement de logiciels à distance. Enfin, deux autres plugins sont testés : **Fields** et **Data Injection**.

## Objectifs

- Installer et sécuriser un serveur GLPI sur une pile LAMP.
- Gérer les profils, les comptes et les droits selon le principe du moindre privilège.
- Suivre le parcours complet d’un ticket selon les bonnes pratiques ITIL.
- Mettre en place une FAQ, des gabarits de saisie et de solution, et personnaliser l’interface.
- Sauvegarder la base de données, tester sa restauration et automatiser la sauvegarde.
- Inventorier automatiquement des postes Windows et Linux avec le plugin GLPI Inventory.
- Déployer un logiciel à distance à l’aide d’un script batch et d’un script shell.
- Tester d’autres plugins : champs supplémentaires (Fields) et import CSV (Data Injection).

## Environnement

| Élément | Valeur |
|---|---|
| Hyperviseur | Proxmox VE — `pve100` |
| Serveur GLPI | VM Debian 13 — `glpi` (192.168.0.225) |
| Client Windows | Poste Windows 11 — `DESKTOP-1QLEJ6F` |
| Client Linux | VM Debian 13 — `tp1-vm01` |
| Logiciels | GLPI 11.0.13, Apache 2.4, MariaDB 11.8.9, PHP 8.4.28, plugin GLPI Inventory 1.6.12, GLPI Agent 1.21, plugins Fields 1.24.7 et Data Injection 2.15.12 |
| Outils | Navigateur web, SSH / PowerShell, nano, Éditeur du Registre, Bloc-notes |

## Sommaire

| Partie | Contenu |
|---|---|
| [I. Introduction et installation](Partie-I-introduction-et-installation.md) | Historique, concurrents et fonctionnalités de GLPI, création de la VM, installation de Debian, du serveur LAMP et de GLPI, sécurisation. |
| [II. Virtualisation](Partie-II-virtualisation.md) | Contexte de l’entreprise, interfaces et profils, comptes et droits, parcours d’un ticket ITIL, FAQ, personnalisation, gabarits et sauvegarde de la base de données. |
| [III. Plugin GLPI Inventory](Partie-III-plugin-glpi-inventory.md) | Installation du plugin et des agents Windows et Linux, groupes d’ordinateurs, informations administratives, valeur nette comptable et journaux. |
| [IV. Déploiement](Partie-IV-deploiement.md) | Modules de l’agent, préparation des paquets, création des tâches et déploiement de 7-Zip (Windows) et de htop (Linux). |
| [V. Bonus : autres plugins](Partie-V-bonus-plugins.md) | Plugin Fields (champ « Bureau / étage » sur les ordinateurs) et plugin Data Injection (import de postes depuis un fichier CSV). |

## Organisation du dépôt

```text
TP-GLPI/
├── README.md
├── Partie-I-introduction-et-installation.md
├── Partie-II-virtualisation.md
├── Partie-III-plugin-glpi-inventory.md
├── Partie-IV-deploiement.md
├── Partie-V-bonus-plugins.md
└── captures/
```
