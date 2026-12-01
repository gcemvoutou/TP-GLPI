# V. Bonus : tester d’autres plugins intéressants

[← IV. Déploiement](Partie-IV-deploiement.md) · [Sommaire](README.md)

**Dans cette partie :**

- [1) Plugin Fields](#1-plugin-fields)
- [2) Plugin Data Injection](#2-plugin-data-injection)
- [Conclusion de la partie V](#conclusion-de-la-partie-v)

---

En plus de GLPI Inventory, de nombreux plugins étendent les fonctionnalités de GLPI. Deux plugins utiles pour Alpinov Logistique sont testés ici :

- **Fields** ajoute des champs supplémentaires sur les éléments gérés par GLPI (tickets, ordinateurs, utilisateurs…). On l’utilise pour ajouter un champ « Bureau / étage » sur les fiches des ordinateurs, afin de localiser rapidement un poste lors d’une intervention. La version installée est la **1.24.7**, compatible de GLPI 11.0.2 à 11.0.99.
- **Data Injection** importe des données dans GLPI à partir de fichiers CSV. On l’utilise pour importer d’un coup une liste de postes, au lieu de les saisir un par un. Il faut une version récente : la version 2.15.6 contenait une faille d’injection SQL, corrigée dans la 2.15.7.

Ces deux plugins sont disponibles sans abonnement GLPI Network. Comme GLPI Inventory, ils sont installés manuellement sur le serveur.

## 1) Plugin Fields

### Installation du plugin

En SSH sur la VM `glpi`, en root, on télécharge l’archive, on l’extrait dans le dossier des plugins et on la donne à Apache :

```bash
cd /tmp
wget https://github.com/pluginsGLPI/fields/releases/download/1.24.7/glpi-fields-1.24.7.tar.bz2
tar -xjf glpi-fields-1.24.7.tar.bz2 -C /var/www/glpi/plugins/
chown -R www-data:www-data /var/www/glpi/plugins/fields
ls -l /var/www/glpi/plugins/
```

<p align="center"><img src="captures/211-installation-fields.png" alt="installation-fields" width="750"></p>

Le `ls` affiche les dossiers `fields` et `glpiinventory` :

<p align="center"><img src="captures/212-installation-fields.png" alt="installation-fields" width="626"></p>

Avec le compte `glpi`, dans **Configuration → Plugins**, on coche la ligne **Additional fields** :

<p align="center"><img src="captures/213-installation-fields.png" alt="installation-fields" width="355"></p>

On choisit ensuite l’action **Installer**, puis on active le plugin :

<p align="center"><img src="captures/214-installation-fields.png" alt="installation-fields" width="162"></p>

### Création du bloc

Le plugin ajoute le menu **Configuration → Champs supplémentaires** :

<p align="center"><img src="captures/215-creation-du-bloc.png" alt="creation-du-bloc" width="174"></p>

Avec **+ Ajouter**, on crée un bloc nommé `Localisation du poste`, de type **Insertion dans le formulaire (avant le bouton sauvegarder)**, pour que le champ s’affiche directement dans la fiche. Il est associé aux **Ordinateurs** et activé :

<p align="center"><img src="captures/216-creation-du-bloc.png" alt="creation-du-bloc" width="750"></p>

### Création du champ

Dans l’onglet **Champs** du bloc, on ajoute le champ `Bureau / étage`, de type **Texte (une ligne)**, activé, non obligatoire et non en lecture seule :

<p align="center"><img src="captures/217-creation-du-champ.png" alt="creation-du-champ" width="750"></p>

On clique ensuite sur **Régénérer les fichiers des blocs**, puis on se déconnecte de GLPI et on se reconnecte. GLPI charge les droits du profil à la connexion : sans reconnexion, le nouveau champ reste en lecture seule sur les fiches.

### Test sur une fiche

Dans **Parc → Ordinateurs**, on ouvre le poste **PC-ALP-001** :

<p align="center"><img src="captures/218-test-du-champ.png" alt="test-du-champ" width="734"></p>

Le champ **Bureau / étage** apparaît en bas du formulaire. On y saisit `Comptabilité – 1er étage`, puis on clique sur **Sauvegarder** :

<p align="center"><img src="captures/219-test-du-champ.png" alt="test-du-champ" width="750"></p>

Le champ apparaît désormais sur la fiche de chaque ordinateur. Pour PC-ALP-001, il indique `Comptabilité – 1er étage`, ce qui permet au technicien de localiser le poste avant de se déplacer.

**Conclusion sur Fields**

Le plugin Fields adapte les fiches de GLPI aux besoins de l’entreprise sans modifier le code. Ici, un simple champ texte complète l’information de lieu déjà présente avec la localisation précise du poste dans le bâtiment.

## 2) Plugin Data Injection

### Installation du plugin

Les branches 2.14, 2.15 et 2.16 du plugin évoluent en parallèle. La branche **2.15** correspond à GLPI 11 : on installe donc la **2.15.12**, bien postérieure à la 2.15.7 qui corrigeait la faille d’injection SQL.

```bash
cd /tmp
wget https://github.com/pluginsGLPI/datainjection/releases/download/2.15.12/glpi-datainjection-2.15.12.tar.bz2
tar -xjf glpi-datainjection-2.15.12.tar.bz2 -C /var/www/glpi/plugins/
chown -R www-data:www-data /var/www/glpi/plugins/datainjection
ls -l /var/www/glpi/plugins/
```

<p align="center"><img src="captures/220-installation-datainjection.png" alt="installation-datainjection" width="750"></p>

Le `ls` affiche `datainjection`, `fields` et `glpiinventory` :

<p align="center"><img src="captures/221-installation-datainjection.png" alt="installation-datainjection" width="635"></p>

Dans GLPI, on ouvre **Configuration → Plugins** :

<p align="center"><img src="captures/222-installation-datainjection.png" alt="installation-datainjection" width="115"></p>

Sur la ligne **Data injection** (version 2.15.12), on clique sur **Installer** :

<p align="center"><img src="captures/223-installation-datainjection.png" alt="installation-datainjection" width="478"></p>

Puis on active le plugin : l’interrupteur passe au vert.

<p align="center"><img src="captures/224-installation-datainjection.png" alt="installation-datainjection" width="135"></p>

Comme pour Fields, on se déconnecte puis on se reconnecte pour charger les droits du nouveau plugin.

### Préparation du fichier CSV

Sur le PC, le fichier `postes-alpinov.csv` est créé dans le Bloc-notes et enregistré en **UTF-8**. Il contient une ligne d’en-tête, puis une ligne par poste, avec le nom, le numéro de série et le numéro d’inventaire séparés par des points-virgules :

<p align="center"><img src="captures/225-fichier-csv.png" alt="fichier-csv" width="340"></p>

### Création du modèle d’import

Le plugin est accessible depuis le menu **Outils → Data Injection**. On clique sur **Modèles**, puis sur **+ Ajouter** :

<p align="center"><img src="captures/226-modele-import.png" alt="modele-import" width="144"></p>

Le modèle `Import postes Alpinov` importe des **Ordinateurs**. La création des lignes est autorisée, mais pas leur mise à jour, pour ne pas modifier les postes déjà présents. Le modèle est aussi disponible dans les sous-entités :

<p align="center"><img src="captures/227-modele-import.png" alt="modele-import" width="750"></p>

Dans les options du fichier, on indique le type **CSV**, la présence d’un en-tête et le séparateur `;`.

### Correspondances et validation

Dans l’onglet **Fichier à injecter**, on charge `postes-alpinov.csv` avec l’encodage **UTF-8**, afin que GLPI lise correctement les caractères accentués :

<p align="center"><img src="captures/228-correspondances.png" alt="correspondances" width="513"></p>

Dans l’onglet **Correspondances**, chaque colonne du CSV est associée à un champ de la table Ordinateur : `nom` → **Nom**, `numero_serie` → **Numéro de série**, `numero_inventaire` → **Numéro d’inventaire**. Le **Nom** sert de champ de liaison : pour chaque ligne, le plugin vérifie si un ordinateur porte déjà ce nom avant de le créer.

<p align="center"><img src="captures/229-correspondances.png" alt="correspondances" width="750"></p>

Après l’enregistrement, on clique sur **Valider le modèle** dans l’onglet **Validation** :

<p align="center"><img src="captures/230-correspondances.png" alt="correspondances" width="326"></p>

### Import des postes

Dans **Outils → Data Injection**, on choisit le modèle **Import postes Alpinov**, le fichier `postes-alpinov.csv` et l’encodage **UTF-8**, puis on clique sur **Procéder à l’import** :

<p align="center"><img src="captures/231-import.png" alt="import" width="550"></p>

GLPI affiche l’avancement et le résultat : les 3 lignes sont importées et l’importation a réussi.

<p align="center"><img src="captures/232-import.png" alt="import" width="415"></p>

### Vérification

Dans **Parc → Ordinateurs**, les postes **PC-ALP-002**, **PC-ALP-003** et **PC-ALP-004** apparaissent, avec leur numéro de série et leur numéro d’inventaire :

<p align="center"><img src="captures/233-verification-import.png" alt="verification-import" width="750"></p>

Les autres champs (statut, fabricant, lieu…) restent vides, car ils ne figurent pas dans le fichier : il suffirait d’ajouter des colonnes au CSV et les correspondances au modèle pour les remplir.

**Conclusion sur Data Injection**

Le plugin Data Injection ajoute de nombreux éléments en une seule opération à partir d’un fichier CSV. Le modèle peut être réutilisé à chaque arrivée d’un lot de postes, ce qui évite une saisie manuelle longue et source d’erreurs. Il doit être réservé aux administrateurs et maintenu à jour, une ancienne version ayant contenu une faille d’injection SQL.

## Conclusion de la partie V

Les plugins Fields et Data Injection complètent GLPI sans modifier son code. Fields adapte les fiches aux besoins de l’entreprise, et Data Injection accélère l’alimentation de la base. Comme GLPI Inventory, ils s’installent manuellement sur le serveur, et leur version doit être choisie en fonction de celle de GLPI.

---

[← IV. Déploiement](Partie-IV-deploiement.md) · [Sommaire](README.md)
