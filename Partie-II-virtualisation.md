# II. Virtualisation

[← I. Introduction et installation](Partie-I-introduction-et-installation.md) · [Sommaire](README.md) · [III. Plugin GLPI Inventory →](Partie-III-plugin-glpi-inventory.md)

**Dans cette partie :**

- [Contexte de l’entreprise](#contexte-de-lentreprise)
- [1) Présentation des interfaces Administrateur, Technicien et Post-Only](#1-présentation-des-interfaces-administrateur-technicien-et-post-only)
- [2) Création d’un compte technicien et Post-Only, et gestion de leurs droits](#2-création-dun-compte-technicien-et-post-only-et-gestion-de-leurs-droits)
- [3) Parcours complet d’un ticket (ITIL)](#3-parcours-complet-dun-ticket-itil)
- [4) Article de FAQ visible par l’utilisateur Post-Only](#4-article-de-faq-visible-par-lutilisateur-post-only)
- [5) Personnalisation de l’interface](#5-personnalisation-de-linterface)
- [6) Gabarit de saisie des postes](#6-gabarit-de-saisie-des-postes)
- [7) Gabarit de solution pour clore les tickets](#7-gabarit-de-solution-pour-clore-les-tickets)
- [8) Sauvegarde de la base de données](#8-sauvegarde-de-la-base-de-données)

---

## Contexte de l’entreprise

**Alpinov Logistique** est une PME fictive de transport et de logistique installée dans l’agglomération grenobloise. Elle compte **85 salariés**, répartis sur deux sites :

| Site | Bâtiment | Services | Salariés |
|---|---|---|---|
| Siège – Grenoble | Bâtiment A (bureaux) | Direction, RH, comptabilité, commercial, service informatique | 35 |
| Siège – Grenoble | Bâtiment B (entrepôt) | Préparation de commandes, quais de chargement | 30 |
| Agence – Chambéry | Bâtiment unique | Exploitation transport, accueil clients | 20 |

Le **service informatique** compte trois personnes : un responsable (administrateur GLPI) et deux techniciens. Le parc comprend environ 90 postes de travail, 15 imprimantes, des terminaux de scan dans l’entrepôt et le matériel réseau des deux sites.

Jusqu’ici, les demandes de dépannage arrivaient par téléphone ou par mail, sans suivi. La direction a donc décidé de mettre en place **GLPI** pour centraliser l’inventaire du parc et gérer les demandes des salariés sous forme de tickets.

## 1) Présentation des interfaces Administrateur, Technicien et Post-Only

Dans GLPI, chaque utilisateur se voit attribuer un **profil**, c’est-à-dire un ensemble de droits qui détermine ce qu’il peut voir et faire dans l’application. Le profil définit aussi le type d’interface affichée : l’**interface standard**, complète et destinée au service informatique, ou l’**interface simplifiée**, réservée aux utilisateurs qui ont seulement besoin de déclarer des demandes.

Chez Alpinov Logistique, trois types d’utilisateurs vont se servir de GLPI : le responsable informatique, qui administre l’outil ; les techniciens, qui traitent les demandes et gèrent le parc ; et les salariés des différents services, qui signalent leurs problèmes. GLPI fournit par défaut un compte pour chacun de ces usages : **glpi** (profil Super-Admin), **tech** (profil Technician) et **post-only** (profil Self-Service).

On se connecte successivement avec les trois comptes pour comparer les menus affichés. Avec le compte **glpi** :

<p align="center"><img src="captures/055-presentation-des-interfaces.png" alt="presentation-des-interfaces" width="205"></p>

Avec le compte **tech** :

<p align="center"><img src="captures/056-presentation-des-interfaces.png" alt="presentation-des-interfaces" width="192"></p>

Avec le compte **post-only** :

<p align="center"><img src="captures/057-presentation-des-interfaces.png" alt="presentation-des-interfaces" width="750"></p>

Le type d’interface de chaque profil se lit dans **Administration → Profils**, champ **Interface du profil**.

### Interface Administrateur (Super-Admin)

<p align="center"><img src="captures/058-interface-administrateur.png" alt="interface-administrateur" width="713"></p>

La fiche du profil Super-Admin indique qu’il utilise l’**interface standard**. L’administrateur dispose de l’ensemble des menus : en plus de Parc, Assistance, Gestion et Outils, il est le seul à accéder aux menus **Administration** (utilisateurs, groupes, profils, entités, règles) et **Configuration** (paramètres généraux, intitulés, notifications, plugins). C’est donc lui qui crée les comptes, attribue les droits et paramètre GLPI selon les besoins de l’entreprise.

### Interface Technicien (Technician)

<p align="center"><img src="captures/059-interface-technicien.png" alt="interface-technicien" width="723"></p>

La fiche du profil Technician indique lui aussi l’**interface standard**. Le technicien utilise cette interface, mais les menus Administration et Configuration ne lui sont pas ouverts. Contrairement au profil Super-Admin, dont le champ est grisé et verrouillé, le type d’interface du profil Technician peut être modifié par l’administrateur. Le technicien peut consulter et mettre à jour l’inventaire du parc, prendre en charge les tickets de tous les utilisateurs (attribution, suivis, tâches, solutions) et rédiger des articles dans la base de connaissances. En revanche, il ne peut ni créer de comptes ni modifier le fonctionnement de l’application.

### Interface Post-Only (Self-Service)

<p align="center"><img src="captures/060-interface-post-only.png" alt="interface-post-only" width="708"></p>

La fiche du profil Self-Service indique l’**interface simplifiée**, pensée pour les salariés non informaticiens. Dans GLPI 11, elle prend la forme d’un portail d’assistance : une barre de recherche et des tuiles permettent de consulter les articles d’aide et la FAQ, de signaler un incident, de demander un service, de suivre ses tickets et de réserver du matériel. L’utilisateur ne voit que ses propres tickets et n’a aucun accès au parc ni aux paramètres. Chez Alpinov, c’est l’interface qu’utiliseront par exemple les préparateurs de l’entrepôt ou le personnel de l’agence de Chambéry.

### Comparaison des trois profils

| Fonction | Administrateur | Technicien | Post-Only |
|---|---|---|---|
| Type d’interface | Standard | Standard | Simplifiée (portail d’assistance) |
| Consulter et modifier le parc | ✔ | ✔ | ✘ |
| Créer un ticket | ✔ | ✔ | ✔ |
| Voir tous les tickets | ✔ | ✔ | ✘ (seulement les siens) |
| Traiter et résoudre un ticket | ✔ | ✔ | ✘ |
| Rédiger dans la base de connaissances | ✔ | ✔ | ✘ |
| Consulter la FAQ | ✔ | ✔ | ✔ |
| Gérer les utilisateurs et les profils | ✔ | ✘ | ✘ |
| Configurer GLPI | ✔ | ✘ | ✘ |

**Conclusion**

Ces trois interfaces montrent que GLPI applique le **principe du moindre privilège** : chaque utilisateur n’accède qu’aux fonctions nécessaires à son rôle. Cela limite les erreurs de manipulation et les risques de sécurité, tout en offrant aux salariés une interface simple pour signaler leurs problèmes.

## 2) Création d’un compte technicien et Post-Only, et gestion de leurs droits

Les comptes fournis par défaut servent seulement de démonstration : dans une vraie entreprise, chaque personne doit avoir **son propre compte nominatif**. Cela permet de savoir qui a fait quoi dans GLPI (traçabilité) et de n’attribuer à chacun que les droits dont il a besoin.

Chez Alpinov Logistique, deux comptes sont créés :

- **Thomas Martin**, technicien au service informatique, qui traitera les tickets et gérera le parc ;
- **Léa Bernard**, comptable au siège (bâtiment A), qui utilisera GLPI uniquement pour signaler ses problèmes.

Avant de créer les comptes, on prépare le groupe du service informatique et un profil technicien adapté à l’entreprise.

### Création du groupe « Support informatique »

Un **groupe** rassemble plusieurs utilisateurs. Il permet d’attribuer un ticket à toute l’équipe informatique plutôt qu’à une seule personne : si un technicien est absent, un collègue peut reprendre le ticket.

Le groupe est créé depuis **Administration → Groupes**, avec le nom `Support informatique`. Les options **Peut être demandeur**, **Peut être attribué** et **Peut être en charge des éléments** sont laissées sur **Oui** :

<p align="center"><img src="captures/061-groupe-support-informatique.png" alt="groupe-support-informatique" width="221"></p>

<p align="center"><img src="captures/062-groupe-support-informatique.png" alt="groupe-support-informatique" width="310"></p>

Le groupe Support informatique est créé. Il pourra être attribué aux tickets et désigné comme responsable des équipements du parc.

### Création d’un profil technicien personnalisé

Plutôt que de modifier le profil **Technician** d’origine, on en crée une copie : le profil d’origine reste intact, ce qui permet de revenir en arrière en cas d’erreur. Dans **Administration → Profils**, on coche **Technician**, puis **Actions → Cloner** :

<p align="center"><img src="captures/063-profil-technicien-alpinov.png" alt="profil-technicien-alpinov" width="300"></p>

Le profil copié est renommé `Technicien Alpinov`. Ses droits sont ensuite réglés onglet par onglet, selon le tableau suivant :

| Onglet | Élément | Droits | Justification |
|---|---|---|---|
| Parc | Ordinateurs, Moniteurs, Imprimantes… | Voir tous, Éditer tous, Créer ✔ / Supprimer, Purger ✘ | Le technicien gère le parc mais ne peut pas effacer d’équipements |
| Assistance | Tickets | Voir tous les tickets, Mettre à jour, Créer, Être en charge, Assigner ✔ / Supprimer, Purger ✘ | Il traite et répartit les tickets, sans pouvoir les supprimer |
| Assistance | Suivis, Tâches | Ajouter, Voir (y compris les privés de son groupe) ✔ / Purger ✘ | Il échange avec les utilisateurs et trace ses interventions |
| Outils | Base de connaissances | Lecture, Mettre à jour, Créer, Publier dans la FAQ ✔ / Purger ✘ | Il rédige les articles et la FAQ |
| Administration | Utilisateurs, Groupes, Entités | Lecture ✔ uniquement | Il consulte les fiches sans les modifier |
| Administration | Profils | Tout ✘ | Il ne peut pas modifier les droits |
| Configuration | Tous les éléments (sauf Personnalisation et SLM) | Tout ✘ | Seul l’administrateur configure GLPI | Chaque onglet présente un tableau de cases à cocher : en lignes, les éléments de GLPI (ordinateurs, tickets…) ; en colonnes, les droits possibles (voir, éditer, créer, supprimer, purger…).

Le droit **Supprimer** place un élément dans la corbeille, d’où il peut être restauré, tandis que le droit **Purger** l’efface définitivement de la base de données. Ces deux droits sont réservés à l’administrateur.

**Onglet Parc**

<p align="center"><img src="captures/064-profil-technicien-alpinov.png" alt="profil-technicien-alpinov" width="750"></p>

Les droits **Supprimer** et **Purger** ont été retirés sur l’ensemble des équipements. Le technicien peut voir, éditer et créer des éléments du parc, ainsi que leurs notes, mais ne peut plus les supprimer, ce qui évite les pertes de données par erreur.

**Onglet Assistance**

<p align="center"><img src="captures/065-profil-technicien-alpinov.png" alt="profil-technicien-alpinov" width="750"></p>

Le technicien peut voir tous les tickets, les créer, les mettre à jour, les prendre en charge et les **assigner** à un collègue ou au groupe Support informatique. Les droits Supprimer et Purger restent désactivés afin de conserver l’historique complet des demandes. Le droit Purger est conservé sur les **coûts** : ces lignes sont saisies par le technicien pour chiffrer ses interventions et n’ont pas de corbeille.

<p align="center"><img src="captures/066-profil-technicien-alpinov.png" alt="profil-technicien-alpinov" width="750"></p>

Dans la partie **Suivis / Tâches**, le technicien peut ajouter et consulter les suivis et les tâches, y compris les éléments **privés** de son groupe, qui ne sont visibles que par l’équipe informatique. Le droit Purger a été retiré afin que les échanges et les interventions restent toujours tracés dans le ticket.

**Onglet Outils**

<p align="center"><img src="captures/067-profil-technicien-alpinov.png" alt="profil-technicien-alpinov" width="750"></p>

Le technicien peut consulter, créer et mettre à jour les articles de la base de connaissances, et les **publier dans la FAQ** pour les rendre accessibles aux utilisateurs. Le droit Purger a été retiré, et l’administration de la base de connaissances reste réservée à l’administrateur.

**Onglet Administration**

<p align="center"><img src="captures/068-profil-technicien-alpinov.png" alt="profil-technicien-alpinov" width="750"></p>

Le technicien dispose uniquement d’un accès en lecture aux utilisateurs, aux groupes et aux entités. Il ne peut ni créer ni modifier de comptes, ni se connecter à la place d’un autre utilisateur (droit **Personnifier**), ni modifier les profils, ce qui l’empêche de s’attribuer des droits supplémentaires.

**Onglet Configuration**

<p align="center"><img src="captures/069-profil-technicien-alpinov.png" alt="profil-technicien-alpinov" width="750"></p>

<p align="center"><img src="captures/070-profil-technicien-alpinov.png" alt="profil-technicien-alpinov" width="750"></p>

Le technicien ne peut modifier aucun paramètre de GLPI. Il conserve seulement le droit de personnaliser son propre affichage (**Personnalisation**) et de consulter et appliquer les niveaux de service (**SLM**) aux tickets. Les intitulés, catégories, gabarits et notifications restent gérés par l’administrateur.

Le profil Technicien Alpinov permet ainsi au technicien de faire tout son travail au quotidien, sans pouvoir supprimer d’équipements ni modifier la configuration ou les droits.

### Vérification du profil Self-Service

Le profil **Self-Service** convient déjà à l’usage de Léa Bernard. On vérifie seulement qu’il contient les droits nécessaires, notamment l’accès à la FAQ, utilisé plus loin. L’onglet **Profil** confirme qu’il utilise l’interface simplifiée :

<p align="center"><img src="captures/071-profil-self-service.png" alt="profil-self-service" width="585"></p>

**Onglet Assistance**

<p align="center"><img src="captures/072-profil-self-service.png" alt="profil-self-service" width="653"></p>

Le profil Self-Service permet de créer des tickets et de suivre uniquement ses propres demandes. L’utilisateur peut lire les suivis et tâches publics et répondre au technicien, mais les échanges privés de l’équipe informatique lui restent invisibles. Il ne peut associer à ses tickets que ses propres équipements.

**Onglet Outils**

<p align="center"><img src="captures/073-profil-self-service.png" alt="profil-self-service" width="750"></p>

Le profil Self-Service peut uniquement **lire la FAQ**, et non l’ensemble de la base de connaissances réservée au service informatique. L’utilisateur peut aussi réserver du matériel de prêt et consulter les notes et flux RSS publics. Ces droits lui permettent de résoudre seul les problèmes simples grâce à la FAQ.

| Onglet | Élément | Droits | Justification |
|---|---|---|---|
| Assistance | Tickets | Voir mes tickets, Créer ✔ | L’utilisateur déclare et suit uniquement ses propres demandes |
| Assistance | Suivis | Voir les publics, Ajouter (demandeur) ✔ | Il lit les réponses du technicien et peut lui répondre |
| Outils | Base de connaissances | Lire la FAQ ✔ | Il consulte les articles publiés pour se dépanner seul |
| Outils | Éléments réservables | Faire une réservation ✔ | Il réserve du matériel de prêt |
| Parc, Administration, Configuration | — | Onglets absents | L’interface simplifiée ne donne pas accès au parc ni aux paramètres |

### Création du compte technicien

Le compte de Thomas Martin est créé dans **Administration → Utilisateurs → Ajouter**, avec le profil **Technicien Alpinov** :

| Champ | Valeur |
|---|---|
| Identifiant | `t.martin` |
| Nom / Prénom | Martin / Thomas |
| Actif | Oui |
| Courriel | t.martin@alpinov.local |
| Profil (Habilitation) | Technicien Alpinov |
| Entité | Entité racine, Récursif : Oui |

<p align="center"><img src="captures/074-compte-technicien.png" alt="compte-technicien" width="148"></p>

<p align="center"><img src="captures/075-compte-technicien.png" alt="compte-technicien" width="750"></p>

L’identifiant suit la convention **initiale du prénom + nom**, ce qui rend les comptes faciles à identifier. L’option **Récursif** permet au technicien d’intervenir sur l’entité racine et sur ses éventuelles sous-entités.

Dans l’onglet **Groupes** de sa fiche, le technicien est ajouté au groupe **Support informatique** :

<p align="center"><img src="captures/076-compte-technicien.png" alt="compte-technicien" width="244"></p>

### Création du compte Post-Only

Léa Bernard utilise GLPI uniquement pour signaler ses problèmes informatiques et suivre leur traitement. Son compte reçoit donc le profil **Self-Service** :

| Champ | Valeur |
|---|---|
| Identifiant | `l.bernard` |
| Nom / Prénom | Bernard / Léa |
| Actif | Oui |
| Courriel | l.bernard@alpinov.local |
| Profil (Habilitation) | Self-Service |
| Entité | Entité racine |

<p align="center"><img src="captures/077-compte-post-only.png" alt="compte-post-only" width="750"></p>

Léa Bernard n’est ajoutée à aucun groupe du service informatique, car elle ne traite pas de tickets : elle se contente de déclarer ses demandes et de suivre leur avancement.

### Vérification des comptes

Connecté avec `t.martin`, le menu **Administration → Utilisateurs** affiche la liste des comptes, mais aucun bouton **Ajouter** n’est proposé, contrairement à la vue de l’administrateur :

<p align="center"><img src="captures/078-verification-des-comptes.png" alt="verification-des-comptes" width="750"></p>

Le technicien peut donc consulter les utilisateurs, mais pas en créer. Connectée avec `l.bernard`, l’utilisatrice arrive directement sur le portail d’assistance :

<p align="center"><img src="captures/079-verification-des-comptes.png" alt="verification-des-comptes" width="750"></p>

Aucun accès au parc ni aux paramètres n’est proposé : seules les actions autorisées par le profil Self-Service apparaissent sous forme de tuiles.

## 3) Parcours complet d’un ticket (ITIL)

**ITIL** (Information Technology Infrastructure Library) est un ensemble de bonnes pratiques pour gérer les services informatiques. GLPI suit ces recommandations dans la gestion des tickets. ITIL distingue deux types de tickets :

- l’**incident** : un service qui fonctionnait ne fonctionne plus (une imprimante en panne, un PC qui ne démarre plus) ;
- la **demande de service** : un besoin nouveau (un accès à un dossier, l’installation d’un logiciel).

Au cours de son traitement, un ticket passe par plusieurs **statuts** :

| Statut | Signification |
|---|---|
| Nouveau | Le ticket vient d’être créé, personne ne l’a encore pris en charge |
| En cours (Attribué) | Un technicien ou un groupe est chargé du ticket |
| En cours (Planifié) | Une intervention est programmée |
| En attente | Le traitement est suspendu (réponse de l’utilisateur, pièce…) |
| Résolu | Le technicien a apporté une solution |
| Clos | L’utilisateur a validé la solution, le ticket est terminé |

La **priorité** du ticket est calculée automatiquement par GLPI à partir de l’**urgence** (indiquée par l’utilisateur) et de l’**impact** (évalué par le technicien), selon une matrice.

Pour illustrer ce parcours, on suit un scénario chez Alpinov Logistique : l’imprimante du service comptabilité, au 1er étage du bâtiment A, n’imprime plus, alors que Léa Bernard doit imprimer des factures avant la fin de la journée.

### Préparation des catégories ITIL

Les **catégories** permettent de classer les tickets par type de problème. Elles facilitent le tri, les statistiques et l’attribution au bon groupe. Elles sont créées par l’administrateur dans **Configuration → Intitulés → Catégories ITIL** :

<p align="center"><img src="captures/080-categories-itil.png" alt="categories-itil" width="400"></p>

La catégorie `Matériel` est rendue visible dans l’interface simplifiée, pour les incidents comme pour les demandes, avec le groupe **Support informatique** comme groupe responsable :

<p align="center"><img src="captures/081-categories-itil.png" alt="categories-itil" width="750"></p>

La catégorie `Imprimante` est créée de la même façon, avec **Comme enfant de : Matériel** :

<p align="center"><img src="captures/082-categories-itil.png" alt="categories-itil" width="750"></p>

<p align="center"><img src="captures/083-categories-itil.png" alt="categories-itil" width="313"></p>

La catégorie Imprimante est une sous-catégorie de Matériel, ce qui donne l’arborescence **Matériel > Imprimante** et permet de classer les tickets de façon précise. Elle est visible dans l’interface simplifiée pour que les utilisateurs puissent la sélectionner.

### Déclaration de l’incident → statut Nouveau

Avec ITIL, toute demande doit passer par un ticket, même si l’utilisateur pourrait appeler directement : la demande est ainsi enregistrée, suivie et mesurée.

Connectée avec `l.bernard`, l’utilisatrice clique sur la tuile **Signaler un incident** et remplit le formulaire : catégorie **Matériel > Imprimante**, urgence **Haute**, titre « Imprimante de la comptabilité en panne » et une description du problème (« L’imprimante du bureau comptabilité affiche « Erreur papier » et n’imprime plus. Je dois imprimer les factures avant ce soir. »).

<p align="center"><img src="captures/084-declaration-de-l-incident.png" alt="declaration-de-l-incident" width="750"></p>

Dans **Voir vos tickets**, le ticket n°1 apparaît avec le statut **Nouveau** :

<p align="center"><img src="captures/085-declaration-de-l-incident.png" alt="declaration-de-l-incident" width="750"></p>

Le ticket est enregistré, mais n’a pas encore été pris en charge par le service informatique.

### Qualification et attribution → statut En cours (Attribué)

Le technicien **qualifie** le ticket : il vérifie son type et sa catégorie, puis évalue son **impact**, c’est-à-dire le nombre de personnes ou de services touchés. GLPI croise cet impact avec l’urgence indiquée par l’utilisatrice pour calculer la **priorité**. Le ticket est ensuite **attribué** à la personne qui va le traiter.

Connecté avec `t.martin`, le technicien ouvre le ticket depuis **Assistance → Tickets** :

<p align="center"><img src="captures/086-qualification-et-attribution.png" alt="qualification-et-attribution" width="750"></p>

Dans le panneau de droite, il vérifie le type (Incident) et la catégorie (Matériel > Imprimante) :

<p align="center"><img src="captures/087-qualification-et-attribution.png" alt="qualification-et-attribution" width="473"></p>

L’impact est réglé sur **Moyen**, car un seul service est touché, et la priorité est recalculée automatiquement :

<p align="center"><img src="captures/088-qualification-et-attribution.png" alt="qualification-et-attribution" width="407"></p>

Dans la partie **Acteurs**, le technicien s’attribue le ticket, avec le groupe Support informatique. Après la sauvegarde, le statut passe automatiquement à **En cours (Attribué)** :

<p align="center"><img src="captures/089-qualification-et-attribution.png" alt="qualification-et-attribution" width="750"></p>

Le ticket n°1 est attribué à Thomas Martin, et sa priorité a été calculée à **Haute** à partir de l’urgence haute et de l’impact moyen.

### Échange avec l’utilisateur → statut En attente

Pour diagnostiquer la panne, le technicien a besoin d’une précision. Il l’obtient par un **suivi**, un message visible par l’utilisatrice (« Bonjour, pouvez-vous me confirmer si un voyant orange est allumé sur l’imprimante ? »), et place le ticket **En attente** :

<p align="center"><img src="captures/090-echange-avec-l-utilisateur.png" alt="echange-avec-l-utilisateur" width="680"></p>

Le statut **En attente** suspend le décompte des délais de traitement, car le retard ne dépend plus du service informatique. Côté portail, Léa Bernard voit son ticket en attente :

<p align="center"><img src="captures/091-echange-avec-l-utilisateur.png" alt="echange-avec-l-utilisateur" width="125"></p>

Elle répond directement depuis le ticket (« Oui, le voyant orange clignote. ») :

<p align="center"><img src="captures/092-echange-avec-l-utilisateur.png" alt="echange-avec-l-utilisateur" width="278"></p>

<p align="center"><img src="captures/093-echange-avec-l-utilisateur.png" alt="echange-avec-l-utilisateur" width="750"></p>

Dès que l’utilisatrice a répondu, GLPI a automatiquement repassé le ticket au statut **En cours (Attribué)** : le technicien sait ainsi qu’il peut reprendre le traitement, et le décompte des délais redémarre. L’échange reste enregistré dans le ticket.

### Intervention → statut En cours (Planifié)

Le technicien enregistre son intervention sous forme de **tâche**. Contrairement au suivi, qui est un échange avec l’utilisatrice, la tâche décrit une **action technique** et le **temps passé**, ce qui permet au service informatique de mesurer sa charge de travail.

Depuis le bouton **Répondre → Tâche**, il décrit l’intervention (« Intervention sur site : retrait d’une feuille coincée dans le bac 2, test d’impression OK. »), renseigne la durée et planifie la tâche. Dans GLPI 11, les champs de la tâche sont représentés par des icônes :

| Icône | Champ |
|---|---|
| Pile de feuilles | Gabarit de tâche |
| Calendrier | Date de la tâche |
| Étiquette | Catégorie de tâche |
| Liste cochée | Statut de la tâche (À faire / Fait) |
| Œil barré | Tâche privée (invisible pour l’utilisatrice) |
| Chronomètre | Durée |
| Personne / Groupe | Technicien et groupe |

<p align="center"><img src="captures/094-intervention.png" alt="intervention" width="690"></p>

La planification de la tâche fait passer le ticket au statut **En cours (Planifié)** :

<p align="center"><img src="captures/095-intervention.png" alt="intervention" width="556"></p>

Le temps passé est conservé dans le ticket et pourra être exploité dans les statistiques du service.

### Résolution → statut Résolu

Une fois l’intervention réalisée, la tâche est marquée comme faite (case cochée), puis le technicien ajoute une **solution** depuis **Répondre → Solution**. La solution décrit la cause de la panne et l’action réalisée : elle informe l’utilisatrice et sert de référence si le même problème se reproduit.

<p align="center"><img src="captures/096-resolution.png" alt="resolution" width="691"></p>

<p align="center"><img src="captures/097-resolution.png" alt="resolution" width="644"></p>

Le ticket n°1 passe au statut **Résolu**. Il n’est pas encore clos : la clôture dépend de la validation de l’utilisatrice.

### Validation par l’utilisateur → statut Clos

Selon ITIL, c’est l’utilisateur qui confirme que son problème est réglé : le technicien ne ferme pas le ticket lui-même. Depuis le portail, Léa Bernard lit la solution et clique sur **Approuver la solution** :

<p align="center"><img src="captures/098-validation-par-l-utilisateur.png" alt="validation-par-l-utilisateur" width="338"></p>

Le ticket passe au statut **Clos** :

<p align="center"><img src="captures/099-validation-par-l-utilisateur.png" alt="validation-par-l-utilisateur" width="615"></p>

Si l’utilisatrice avait refusé la solution, elle aurait dû expliquer pourquoi, et le ticket serait repassé en cours de traitement.

### Historique du ticket

GLPI enregistre automatiquement chaque action réalisée sur un ticket. Cet **historique** assure la **traçabilité** : il permet de contrôler le travail du service informatique, de justifier les délais et de reconstituer le déroulement d’une intervention. L’onglet **Historique** n’est pas visible avec le compte `t.martin`, car ce droit n’est pas accordé au profil Technicien Alpinov : il est consulté avec le compte `glpi`.

<p align="center"><img src="captures/100-historique-du-ticket.png" alt="historique-du-ticket" width="750"></p>

L’historique retrace chaque action avec sa date, son auteur et le champ modifié. On y voit par exemple l’ajout de la solution et l’enregistrement de la date de résolution par Thomas Martin à 13 h 10, puis l’approbation par Léa Bernard à 13 h 13 : le statut passe de Résolu à Clos, la date de clôture est enregistrée et un suivi d’approbation est ajouté automatiquement.

**Conclusion de la partie 3**

Ce scénario a permis de suivre le cycle de vie complet d’un incident selon ITIL : Nouveau, En cours (Attribué), En attente, En cours (Planifié), Résolu, puis Clos. GLPI calcule automatiquement la priorité, distingue les échanges avec l’utilisatrice (suivis) des actions techniques (tâches), et laisse à l’utilisatrice la validation finale de la solution.

## 4) Article de FAQ visible par l’utilisateur Post-Only

La **base de connaissances** rassemble les procédures et les solutions rédigées par le service informatique. Une partie de ces articles peut être publiée dans la **FAQ** (Foire aux questions), visible depuis le portail d’assistance. Les utilisateurs peuvent ainsi résoudre seuls les problèmes simples, et les techniciens capitalisent leurs solutions. Chez Alpinov Logistique, le bourrage papier traité dans le ticket n°1 est un problème fréquent : on rédige donc un article à partir de ce ticket.

### Rédaction de l’article

Pour permettre au technicien de classer ses articles, le droit de créer et de modifier les **catégories de la base de connaissances** a été ajouté à l’onglet Configuration du profil Technicien Alpinov. Ce droit concerne uniquement l’organisation des articles.

L’article est créé depuis **Outils → Base de connaissances → Ajouter**. Il est classé dans la catégorie `Imprimantes`, placé dans la FAQ (**Placer cet élément dans la FAQ : Oui**), et sa cible est définie sur l’**entité racine** et ses sous-entités. Le contenu explique la marche à suivre :

> Si l’imprimante affiche « Erreur papier » ou si un voyant orange clignote, il s’agit probablement d’un bourrage papier.
> 1. Ouvrir le bac à papier indiqué par l’imprimante.
> 2. Retirer doucement la feuille coincée, sans la déchirer.
> 3. Vérifier qu’il ne reste pas de morceau de papier dans le bac.
> 4. Refermer le bac et relancer l’impression.
>
> Si le problème persiste, créer un ticket depuis le portail d’assistance, dans la catégorie Matériel > Imprimante.

<p align="center"><img src="captures/101-redaction-de-l-article.png" alt="redaction-de-l-article" width="750"></p>

L’article « Que faire en cas de bourrage papier sur une imprimante ? » est rédigé à partir de la solution du ticket n°1. Placé dans la FAQ et ciblé sur l’entité racine, il est accessible à tous les salariés d’Alpinov Logistique, y compris les utilisateurs Self-Service via le portail d’assistance.

### Lien avec le ticket résolu

On relie ensuite l’article au ticket n°1, pour indiquer d’où vient la procédure. Dans l’onglet **Éléments associés** de l’article, on ajoute le ticket **Imprimante de la comptabilité en panne** :

<p align="center"><img src="captures/102-lien-avec-le-ticket.png" alt="lien-avec-le-ticket" width="622"></p>

Depuis l’onglet **Éditer**, un lien direct vers le ticket est aussi ajouté à la fin du contenu, avec l’outil d’insertion de lien de l’éditeur (`http://192.168.0.225/front/ticket.form.php?id=1`) :

<p align="center"><img src="captures/103-lien-avec-le-ticket.png" alt="lien-avec-le-ticket" width="750"></p>

Le lien fonctionne dans les deux sens. Depuis le ticket, l’onglet **Base de connaissances** affiche l’article :

<p align="center"><img src="captures/104-lien-avec-le-ticket.png" alt="lien-avec-le-ticket" width="750"></p>

Et depuis l’article, l’onglet **Éléments associés** affiche le ticket :

<p align="center"><img src="captures/105-lien-avec-le-ticket.png" alt="lien-avec-le-ticket" width="750"></p>

### Vérification avec le compte Post-Only

Connectée avec `l.bernard`, l’utilisatrice ouvre la tuile **Parcourir les articles d’aide** : l’article apparaît, et le lien du ticket de référence ouvre bien le ticket n°1.

<p align="center"><img src="captures/106-verification-post-only.png" alt="verification-post-only" width="750"></p>

La barre de recherche du portail propose aussi l’article dès que l’on tape « bourrage » :

<p align="center"><img src="captures/107-verification-post-only.png" alt="verification-post-only" width="538"></p>

L’article est bien visible depuis le portail d’assistance, dans la liste des articles d’aide et par la barre de recherche. Le lien vers le ticket n°1 fonctionne, car il s’agit du propre ticket de Léa Bernard. Un autre utilisateur Self-Service verrait l’article, mais pas le ticket, puisqu’il n’a accès qu’à ses propres demandes.

## 5) Personnalisation de l’interface

Personnaliser GLPI aux couleurs de l’entreprise permet aux salariés de reconnaître immédiatement leur outil d’assistance interne. Cela renforce aussi la confiance : un portail avec le logo de l’entreprise est moins susceptible d’être confondu avec une page de phishing.

Dans sa version gratuite, GLPI ne propose pas de champ pour changer le logo. L’éditeur propose pour cela le [plugin Branding](https://help.glpi-project.org/faq/fr/plugins/branding), réservé aux instances Cloud ou aux abonnements « basic ». On remplace donc directement les images du logo sur le serveur.

### Envoi et remplacement des logos

Le logo fictif d’Alpinov Logistique a été préparé dans les trois tailles utilisées par GLPI : 100x55 pixels pour le menu, 40x40 pixels pour la barre latérale repliée et 220x130 pixels pour la page de connexion. Les fichiers sont envoyés du PC vers la VM avec `scp`, qui copie des fichiers à travers une connexion SSH chiffrée :

```powershell
scp logo-alpinov-100x55-blanc.png logo-alpinov-40x40.png logo-alpinov-220x130-sombre.png clara@192.168.0.225:/tmp/
```

Sur la VM, on liste d’abord les fichiers de logo de GLPI, pour connaître les noms à remplacer :

```bash
ls /var/www/glpi/public/pics/logos/
```

<p align="center"><img src="captures/108-envoi-des-logos.png" alt="envoi-des-logos" width="729"></p>

Puis, en root, les logos d’origine sont sauvegardés, puis remplacés par ceux d’Alpinov en conservant les noms de fichiers attendus par GLPI :

```bash
cp -r /var/www/glpi/public/pics/logos /root/logos-origine
cp /tmp/logo-alpinov-100x55-blanc.png /var/www/glpi/public/pics/logos/logo-GLPI-100-white.png
cp /tmp/logo-alpinov-40x40.png /var/www/glpi/public/pics/logos/logo-G-100-white.png
cp /tmp/logo-alpinov-220x130-sombre.png /var/www/glpi/public/pics/logos/logo-GLPI-250-black.png
chown -R www-data:www-data /var/www/glpi/public/pics/logos
```

<p align="center"><img src="captures/109-remplacement-des-logos.png" alt="remplacement-des-logos" width="750"></p>

GLPI fournit chaque logo en trois couleurs (black, grey et white) et choisit celle qui se voit le mieux selon le fond. On remplace la version **white** pour le menu (fond foncé) et la version **black** pour la page de connexion (fond clair).

Après un rechargement de la page avec **Ctrl + F5** (pour vider le cache du navigateur), le logo d’Alpinov Logistique s’affiche à la place de celui de GLPI :

<p align="center"><img src="captures/110-verification-du-logo.png" alt="verification-du-logo" width="328"></p>

### Changement de la palette de couleurs

GLPI permet aussi de changer les couleurs de l’interface sans toucher aux fichiers du serveur. Pour un utilisateur, la palette se choisit dans **Mes préférences → Personnalisation** :

<p align="center"><img src="captures/111-palette-de-couleurs.png" alt="palette-de-couleurs" width="750"></p>

Cette palette ne s’applique qu’à l’utilisateur connecté. Pour la définir pour tous les utilisateurs, l’administrateur la choisit dans **Configuration → Générale**, onglet **Valeurs par défaut** :

<p align="center"><img src="captures/112-palette-de-couleurs.png" alt="palette-de-couleurs" width="750"></p>

Les utilisateurs gardent la possibilité de la changer dans leurs préférences.

**Conclusion de la partie 5**

L’interface de GLPI est désormais personnalisée avec le logo d’Alpinov Logistique et une palette adaptée. Limite à retenir : les fichiers remplacés seront écrasés à la prochaine mise à jour de GLPI. Pour une solution durable, on pourrait utiliser un plugin, comme le plugin gratuit [UI Branding](https://github.com/i-Vertix/glpi-modifications) d’i-Vertix, adapté à GLPI 11.

## 6) Gabarit de saisie des postes

Chez Alpinov Logistique, les postes de bureau sont achetés par lots et sont presque tous identiques : même fabricant, même modèle, même type. Les saisir un par un serait long et source d’erreurs.

Un **gabarit** est un modèle de fiche dans lequel les champs communs sont déjà remplis. Quand le technicien ajoute un nouveau poste à partir du gabarit, il n’a plus qu’à compléter ce qui change d’un poste à l’autre. GLPI peut aussi **numéroter automatiquement** le nom et le numéro d’inventaire de chaque poste.

### Création du gabarit

Le gabarit est créé depuis **Parc → Ordinateurs**, avec le bouton **Gabarits**, puis **Ajouter un gabarit**. Le bouton **Ajouter** créerait un vrai ordinateur et non un modèle : on reconnaît un gabarit au champ **Nom du gabarit**, présent en haut du formulaire.

| Champ | Valeur pré-remplie |
|---|---|
| Nom du gabarit | Poste bureautique Alpinov |
| Nom | `<PC-ALP-###>` |
| Statut | En service |
| Type | Poste fixe |
| Fabricant | Dell |
| Modèle | OptiPlex 7010 |
| Lieu | Grenoble > Bâtiment A |
| Groupe responsable | Support informatique |
| Numéro d’inventaire | `<INV-ALP-###>` |

Les valeurs qui n’existent pas encore (statut, type, fabricant, modèle, lieu) sont créées avec le bouton **+** à côté de chaque champ.

<p align="center"><img src="captures/113-creation-du-gabarit.png" alt="creation-du-gabarit" width="750"></p>

Les icônes en forme de baguette magique à côté des champs **Nom** et **Numéro d’inventaire** indiquent que la numérotation automatique est activée : les valeurs entre chevrons sont remplacées par un numéro incrémenté à chaque nouveau poste (PC-ALP-001, PC-ALP-002…). Le numéro de série et l’utilisateur restent vides, puisqu’ils changent pour chaque poste.

### Utilisation du gabarit

Pour enregistrer le nouveau poste de Léa Bernard, on clique sur **Ajouter** dans **Parc → Ordinateurs**, puis on choisit le gabarit **Poste bureautique Alpinov**. Les champs sont déjà remplis :

<p align="center"><img src="captures/114-utilisation-du-gabarit.png" alt="utilisation-du-gabarit" width="750"></p>

Il ne reste qu’à compléter le numéro de série (`SN-7010-48213`) et l’utilisateur :

<p align="center"><img src="captures/115-utilisation-du-gabarit.png" alt="utilisation-du-gabarit" width="750"></p>

Le poste de Léa Bernard a été ajouté au parc en ne saisissant que deux champs. Le nom **PC-ALP-001** et le numéro d’inventaire **INV-ALP-001** ont été générés automatiquement, et toutes les autres informations proviennent du gabarit.

**Conclusion de la partie 6**

Le gabarit de saisie permet d’ajouter rapidement de nouveaux postes au parc, avec des informations homogènes et une numérotation automatique. Il réduit le temps de saisie et les risques d’erreur, ce qui est particulièrement utile lors du déploiement d’un lot de postes identiques.

## 7) Gabarit de solution pour clore les tickets

Certains incidents reviennent souvent : bourrage papier, mot de passe oublié, session bloquée… Un **gabarit de solution** est un texte prêt à l’emploi qu’il suffit de sélectionner au moment de résoudre le ticket. Il fait gagner du temps aux techniciens et garantit des réponses homogènes et complètes, quel que soit le technicien. Les gabarits sont créés par l’administrateur, car le profil Technicien Alpinov n’a pas de droits sur les gabarits.

### Création d’un type de solution

Le **type de solution** indique comment le problème a été résolu (à distance, sur site, par l’utilisateur lui-même…) et permet de produire des statistiques sur le mode d’intervention. Le type `Intervention sur site` est créé dans **Configuration → Intitulés → Types de solution** :

<p align="center"><img src="captures/116-type-de-solution.png" alt="type-de-solution" width="750"></p>

### Création du gabarit de solution

Le gabarit est créé dans **Configuration → Intitulés → Gabarits de solution**, avec le nom `Imprimante – bourrage papier`, le type **Intervention sur site** et le contenu suivant :

> Un bourrage papier a été constaté. La feuille coincée a été retirée, le bac a été vérifié et un test d’impression a été réalisé avec succès. L’imprimante est de nouveau opérationnelle. Pour la prochaine fois, la procédure est disponible dans les articles d’aide du portail : « Que faire en cas de bourrage papier sur une imprimante ? ».

<p align="center"><img src="captures/117-gabarit-de-solution.png" alt="gabarit-de-solution" width="750"></p>

Le gabarit renvoie l’utilisateur vers l’article de FAQ créé précédemment, pour qu’il puisse se dépanner seul la prochaine fois.

### Utilisation du gabarit pour clore un ticket

Pour tester le gabarit, Léa Bernard signale un nouvel incident identique au premier (« Imprimante de la comptabilité bloquée ») :

<p align="center"><img src="captures/118-utilisation-du-gabarit-de-solution.png" alt="utilisation-du-gabarit-de-solution" width="513"></p>

Le technicien s’attribue ce nouveau ticket, puis ouvre **Répondre → Solution** et sélectionne le gabarit **Imprimante – bourrage papier** :

<p align="center"><img src="captures/119-utilisation-du-gabarit-de-solution.png" alt="utilisation-du-gabarit-de-solution" width="734"></p>

Le texte et le type de solution se remplissent automatiquement :

<p align="center"><img src="captures/120-utilisation-du-gabarit-de-solution.png" alt="utilisation-du-gabarit-de-solution" width="459"></p>

Après l’ajout de la solution, le ticket passe au statut **Résolu** :

<p align="center"><img src="captures/121-utilisation-du-gabarit-de-solution.png" alt="utilisation-du-gabarit-de-solution" width="536"></p>

L’utilisatrice approuve ensuite la solution depuis le portail :

<p align="center"><img src="captures/122-utilisation-du-gabarit-de-solution.png" alt="utilisation-du-gabarit-de-solution" width="419"></p>

<p align="center"><img src="captures/123-utilisation-du-gabarit-de-solution.png" alt="utilisation-du-gabarit-de-solution" width="668"></p>

En sélectionnant le gabarit, le technicien a obtenu une solution complète en un clic, avec le bon type de solution, et le ticket a été clos après l’approbation de l’utilisatrice.

**Conclusion de la partie 7**

Le gabarit de solution permet de clore rapidement les tickets récurrents avec une réponse standardisée et de qualité. Il harmonise les solutions entre techniciens, réduit le temps de traitement et, grâce au renvoi vers la FAQ, encourage les utilisateurs à résoudre seuls les problèmes simples.

## 8) Sauvegarde de la base de données

La base **glpidb** contient toutes les informations de GLPI : le parc, les tickets, les utilisateurs, les droits et la FAQ. Sa perte (panne de disque, erreur de manipulation, attaque par rançongiciel) ferait perdre tout l’historique du service informatique. Il faut donc la **sauvegarder régulièrement** et vérifier que la sauvegarde peut être restaurée.

On utilise l’outil **mariadb-dump**, fourni avec MariaDB. Il exporte la base dans un fichier texte `.sql` qui contient toutes les instructions nécessaires pour la recréer à l’identique.

### Réalisation de la sauvegarde

Sur la VM, en root, on crée un dossier dédié, puis on exporte la base dans un fichier daté :

```bash
mkdir -p /root/sauvegardes
mariadb-dump --single-transaction glpidb > /root/sauvegardes/glpidb_$(date +%F).sql
ls -lh /root/sauvegardes/
```

<p align="center"><img src="captures/124-realisation-de-la-sauvegarde.png" alt="realisation-de-la-sauvegarde" width="592"></p>

La commande `$(date +%F)` ajoute la date du jour au nom du fichier, ce qui permet de conserver plusieurs sauvegardes sans les écraser. L’option `--single-transaction` garantit une sauvegarde cohérente sans bloquer GLPI pendant l’export. La commande est lancée en root, qui se connecte à MariaDB sans mot de passe grâce à l’authentification par socket Unix de Debian.

On affiche le début du fichier :

```bash
head -n 20 /root/sauvegardes/glpidb_2026-11-26.sql
```

<p align="center"><img src="captures/125-realisation-de-la-sauvegarde.png" alt="realisation-de-la-sauvegarde" width="750"></p>

On y trouve l’en-tête **MariaDB dump**, la version du serveur, la base **glpidb**, puis les instructions de recréation des tables, en commençant par `glpi_agents`. La ligne **enable the sandbox mode**, ajoutée par les versions récentes de MariaDB, empêche l’exécution de commandes système lors de la restauration.

### Test de restauration

Une sauvegarde n’a de valeur que si elle peut être restaurée. Pour le vérifier sans toucher à la base de production, on la restaure dans une **base de test** temporaire :

```bash
mariadb -e "CREATE DATABASE glpidb_test;"
mariadb glpidb_test < /root/sauvegardes/glpidb_2026-11-26.sql
mariadb -e "SELECT id, name FROM glpidb_test.glpi_tickets;"
```

<p align="center"><img src="captures/126-test-de-restauration.png" alt="test-de-restauration" width="561"></p>

La requête affiche les deux tickets créés pendant le TP : le ticket n°1 « Imprimante de la comptabilité en panne » et le ticket n°2 créé pour tester le gabarit de solution. Les données ont donc été restaurées intégralement. La base de test est ensuite supprimée :

```bash
mariadb -e "DROP DATABASE glpidb_test;"
```

En cas de perte réelle, la restauration se ferait dans la base de production avec `mariadb glpidb < fichier.sql`.

### Copie de la sauvegarde hors du serveur

Une sauvegarde qui reste sur le même serveur est perdue en même temps que lui en cas de panne ou d’attaque. Le fichier est donc copié dans le dossier de l’utilisateur `clara`, puis récupéré sur le PC :

```bash
cp /root/sauvegardes/glpidb_2026-11-26.sql /home/clara/
chown clara:clara /home/clara/glpidb_2026-11-26.sql
```

```powershell
scp clara@192.168.0.225:/home/clara/glpidb_2026-11-26.sql .
```

<p align="center"><img src="captures/127-copie-hors-du-serveur.png" alt="copie-hors-du-serveur" width="750"></p>

<p align="center"><img src="captures/128-copie-hors-du-serveur.png" alt="copie-hors-du-serveur" width="587"></p>

La copie a été transférée sur le PC par une connexion SSH chiffrée. Le fichier est d’abord copié dans le dossier de `clara`, car la connexion SSH directe en root est interdite et le dossier `/root` n’est pas accessible aux autres utilisateurs.

### Automatisation de la sauvegarde avec cron

Une sauvegarde manuelle dépend de la mémoire du technicien : un oubli suffit pour perdre plusieurs jours de données. **cron** est le planificateur de tâches de Linux : il exécute automatiquement des commandes à des horaires définis. On l’utilise pour sauvegarder la base **chaque nuit à 2 h**, quand personne n’utilise l’application.

Les commandes sont regroupées dans un script, `/usr/local/bin/sauvegarde-glpi.sh` :

```bash
#!/bin/bash
# Sauvegarde automatique de la base GLPI

DOSSIER=/root/sauvegardes
DATE=$(date +%F_%Hh%M)

# Export de la base dans un fichier daté
mariadb-dump --single-transaction glpidb > $DOSSIER/glpidb_$DATE.sql

# Suppression des sauvegardes de plus de 7 jours
find $DOSSIER -name "glpidb_*.sql" -mtime +7 -delete
```

Le script est rendu exécutable uniquement par root, puis testé à la main :

```bash
chmod 700 /usr/local/bin/sauvegarde-glpi.sh
/usr/local/bin/sauvegarde-glpi.sh
ls -lh /root/sauvegardes/
```

<p align="center"><img src="captures/129-automatisation-avec-cron.png" alt="automatisation-avec-cron" width="675"></p>

Le script exporte la base dans un fichier daté à la minute près et supprime automatiquement les sauvegardes de plus de 7 jours : on garde ainsi une semaine d’historique sans remplir le disque.

La tâche est ensuite planifiée dans la table de root avec `crontab -e` (à la première ouverture, l’éditeur **nano** est choisi) :

<p align="center"><img src="captures/130-automatisation-avec-cron.png" alt="automatisation-avec-cron" width="565"></p>

```text
0 2 * * * /usr/local/bin/sauvegarde-glpi.sh
```

On vérifie qu’elle est bien enregistrée avec `crontab -l` :

<p align="center"><img src="captures/131-automatisation-avec-cron.png" alt="automatisation-avec-cron" width="653"></p>

| Champ | Valeur | Signification |
|---|---|---|
| Minute | 0 | à la minute 0 |
| Heure | 2 | à 2 h du matin |
| Jour du mois | * | tous les jours |
| Mois | * | tous les mois |
| Jour de la semaine | * | tous les jours de la semaine |
| Commande | /usr/local/bin/sauvegarde-glpi.sh | le script à exécuter |

Pour ne pas attendre 2 h du matin, la ligne est modifiée temporairement pour s’exécuter toutes les 2 minutes (`*/2 * * * *`). Deux minutes plus tard, une nouvelle sauvegarde est apparue :

<p align="center"><img src="captures/132-automatisation-avec-cron.png" alt="automatisation-avec-cron" width="665"></p>

Le journal de cron confirme l’exécution automatique du script :

```bash
journalctl -u cron --since "10 minutes ago"
```

<p align="center"><img src="captures/133-automatisation-avec-cron.png" alt="automatisation-avec-cron" width="750"></p>

Le journal montre le rechargement de la table de root à 13 h 23, puis l’exécution de `sauvegarde-glpi.sh` à 13 h 24. Le fichier `glpidb_2026-11-30_13h24.sql` a été créé par cron, sans intervention. La ligne définitive `0 2 * * *` est ensuite remise en place.

**Conclusion de la partie 8**

La base de GLPI est sauvegardée, sa restauration a été testée, une copie est conservée hors du serveur, et la sauvegarde est désormais automatique chaque nuit, avec sept jours d’historique. Pour aller plus loin, il faudrait aussi sauvegarder les dossiers `/var/www/glpi/files` (documents joints aux tickets) et `/var/www/glpi/config` (configuration), et envoyer automatiquement une copie hors du serveur, selon la règle du **3-2-1** : trois copies, sur deux supports différents, dont une hors site.

---

[← I. Introduction et installation](Partie-I-introduction-et-installation.md) · [Sommaire](README.md) · [III. Plugin GLPI Inventory →](Partie-III-plugin-glpi-inventory.md)
