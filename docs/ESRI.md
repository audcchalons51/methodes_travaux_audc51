# Géodatabase d'entreprise ESRI sur PostgreSQL 17

> Notes de formation : installer PostgreSQL, créer une **géodatabase d'entreprise** depuis ArcGIS Pro, puis organiser les **utilisateurs, rôles et privilèges**.

| | |
|---|---|
| **SGBD** | PostgreSQL 17 (administré avec pgAdmin 4) |
| **Client SIG** | ArcGIS Pro 3.6 (interface en français) |
| **Type spatial retenu** | PostGIS |
| **Base créée dans l'exemple** | `bd_idgeo_production` |
| **Port de l'instance** | `5433` |
| **Ressource complémentaire** | [L'accès aux données dans l'environnement ESRI (Google Slides)](https://docs.google.com/presentation/d/1h2u4TdTLifdzwgx3nXv1epmjPcYg477N/edit?slide=id.p90#slide=id.p90), voir page 70 |

> [!WARNING]
> **Aucun mot de passe dans ce dépôt.** Les identifiants de la version Word d'origine ont été retirés. Voir [Sécurité et bonnes pratiques](#9-sécurité-et-bonnes-pratiques). Si l'ancien mot de passe a déjà été publié ou committé quelque part, changez-le.

---

## 1. Vue d'ensemble

Une **géodatabase d'entreprise** est une géodatabase stockée dans un SGBD relationnel (ici PostgreSQL) et partagée par plusieurs utilisateurs. ArcGIS ajoute au SGBD un **référentiel** (le schéma `sde`) qui gère les classes d'entités, les domaines, la topologie, le versionnement, etc.

```mermaid
flowchart LR
    subgraph Clients
        A[ArcGIS Pro]
        Q[QGIS]
        P[pgAdmin 4]
    end
    subgraph Serveur["Serveur PostgreSQL 17 (port 5433)"]
        subgraph DB["Base bd_idgeo_production"]
            S["Schéma sde<br/>référentiel de la géodatabase"]
            O["Schéma du data owner<br/>classes d'entités, tables"]
            X["Extension PostGIS"]
        end
    end
    A -->|"fichier de connexion .sde"| DB
    Q -.->|"connexion PostGIS (lecture)"| DB
    P -->|"administration SQL"| DB
```

**Le principe en une phrase :** PostgreSQL stocke, `sde` administre la géodatabase, un *data owner* possède les données, et les autres comptes reçoivent des droits.

### Ordre des opérations

```mermaid
flowchart TD
    A["1. Installer PostgreSQL, ArcGIS Pro et les prérequis"] --> B["2. Vérifier PostgreSQL dans pgAdmin"]
    B --> C["3. Copier st_geometry.dll dans le dossier lib de PostgreSQL"]
    C --> D["4. ArcGIS Pro : outil Créer une géodatabase d'entreprise"]
    D --> E["5. Se connecter en sde à la nouvelle base"]
    E --> F["6. Créer le data owner, les rôles et les utilisateurs"]
    F --> G["7. Affecter les privilèges"]
    G --> H["8. Charger les données dans des jeux de classes d'entités"]
```

---

## 2. Concepts : formats et types de géodatabase

### Formats propriétaires et ouverts

- **Géodatabase** : format de stockage propre à l'écosystème ESRI. Un dossier `.gdb` ouvert depuis l'explorateur Windows est presque illisible (fichiers binaires `.gdbtable`, `.gdbtablx`, etc.).
- **Shapefile (SHP)** : format historique d'ESRI. Sa spécification est publiée, il est lisible par presque tous les logiciels, mais il est limité (noms de champs de 10 caractères, pas de domaines, pas de topologie, 2 Go maximum).
- **QGIS** n'a pas de format propriétaire : il s'appuie sur des formats ouverts (GeoPackage, PostGIS, GeoJSON, etc.).

### Les trois types de géodatabase

Dans l'écosystème ESRI, le stockage des données géographiques repose sur la géodatabase, sous trois formes :

```mermaid
flowchart TD
    G["Géodatabase"] --> F["Géodatabase fichier<br/>dossier .gdb"]
    G --> E["Géodatabase d'entreprise<br/>SGBD : PostgreSQL, Oracle, SQL Server..."]
    G --> M["Géodatabase mobile<br/>fichier SQLite unique"]
```

| Type | Stockage | Multi-utilisateurs | Usage typique |
|---|---|---|---|
| **Fichier** | Dossier `.gdb` | Limité (un éditeur à la fois par jeu de données) | Travail individuel, échanges de données |
| **Entreprise** | Base de données (ici PostgreSQL) | Oui, avec gestion fine des droits et versionnement | Production partagée, base de référence d'une structure |
| **Mobile** | Fichier SQLite unique | Non | Terrain, mode déconnecté, applications mobiles |

---

## 3. Types de données et organisation interne

### Les trois types de données

1. **Table** (CSV, DBF, etc.) : données attributaires sans géométrie.
2. **Feature class** (*classe d'entités*) : données vectorielles de type **point**, **ligne** ou **polygone**.
3. **Raster dataset** : données matricielles (images, MNT, etc.).

> [!NOTE]
> **Bonne pratique :** ne pas mélanger raster et vecteur dans une même géodatabase d'entreprise. Créer **autant de géodatabases d'entreprise que nécessaire**, par exemple une pour le vecteur et une pour le raster. Les rasters sont volumineux et pèsent sur les sauvegardes et les performances.

### Hiérarchie des objets

```mermaid
flowchart TD
    GDB["Géodatabase d'entreprise<br/>(base PostgreSQL)"] --> FD["Jeu de classes d'entités<br/>feature dataset"]
    GDB --> T["Tables"]
    GDB --> R["Raster datasets"]
    FD --> FC1["Classe d'entités : points"]
    FD --> FC2["Classe d'entités : lignes"]
    FD --> FC3["Classe d'entités : polygones"]
    GDB --> FC4["Classes d'entités autonomes"]
```

### Correspondance avec PostgreSQL

| Dans ArcGIS | Côté PostgreSQL |
|---|---|
| Classe d'entités | **Table** (avec colonne géométrique) |
| Jeu de classes d'entités | Regroupement logique dans le référentiel `sde` (toutes ses classes partagent le même système de coordonnées) |
| Propriétaire des données (*data owner*) | Utilisateur PostgreSQL et **schéma** du même nom |

> [!NOTE]
> **Nuance sur le schéma.** Dans les notes d'origine : « jeu de classes d'entités (schéma), classe d'entités (table) ». La seconde équivalence est exacte. La première est une simplification : dans PostgreSQL, c'est le **schéma** qui correspond à l'espace de noms d'un *data owner* (créé avec l'utilisateur), alors que le **jeu de classes d'entités** est un regroupement logique géré par la géodatabase, à l'intérieur de ce schéma.

### Nouveauté ArcGIS Pro

Un même **projet** ArcGIS Pro peut maintenant contenir **plusieurs cartes** (avec un catalogue pour y accéder), alors que l'ancien ArcMap avait un document, une carte.

---

## 4. Installation des composants

Les installeurs téléchargés pour ce projet se trouvent dans le dossier `Téléchargements\Esri_install`.

![Dossier Esri_install : installeurs PostgreSQL, ArcGIS Pro, correctif et prérequis](./images/01_installeurs_esri.png)

*Figure 1. Contenu du dossier d'installation (captures du 29/01/2026).*

| Fichier | Rôle |
|---|---|
| `PostgreSQL_DBMS_for_Windows_175_...exe` | Installeur PostgreSQL 17.5 fourni par ESRI (version déduite du nom de fichier) |
| `PostgreSQL_DBMS_for_Windows_169_...exe` | Installeur PostgreSQL 16.9, également présent |
| `ArcGISPro_36_fr_...exe` | ArcGIS Pro 3.6, installation principale |
| `ArcGISProLP_36_fr_...exe` | Pack de langue française |
| `ArcGIS_Pro_361_...msp` | Correctif vers la version 3.6.1 |
| `VC_redist.x64.exe` | Bibliothèques Visual C++ requises |
| `windowsdesktop-runtime-8.0.13-win-x64.exe` | Environnement d'exécution .NET Desktop 8 |

> [!TIP]
> Installer d'abord PostgreSQL et les prérequis (Visual C++, .NET), puis ArcGIS Pro, puis le pack de langue et le correctif `.msp`.

---

## 5. Vérifier PostgreSQL et tester une connexion

### 5.1 Contrôle dans pgAdmin 4

Après l'installation, pgAdmin liste deux serveurs : **PostgreSQL 17** (celui utilisé ici) et PostgreSQL 18. Sur le serveur 17, deux bases existent : `postgres` (base par défaut) et `postgis_35_sample` (base d'exemple PostGIS 3.5).

![pgAdmin : serveur PostgreSQL 17 avec les bases postgis_35_sample et postgres](./images/02_pgadmin_postgis_sample.png)

*Figure 2. Tableau de bord pgAdmin : PostgreSQL 17 connecté à `postgis_35_sample`.*

> [!NOTE]
> **Après chaque création de base de données, il faut se connecter dessus** dans pgAdmin (clic sur la base) pour voir son arborescence (schémas, extensions, etc.).

### 5.2 Première connexion depuis ArcGIS Pro

Dans le **Catalogue**, clic droit sur **Bases de données** puis *Nouvelle connexion à une base de données*. Paramètres de l'exemple :

| Champ | Valeur |
|---|---|
| Plateforme de la base de données | PostgreSQL |
| Instance | `5433` |
| Type d'authentification | Authentification de base de données |
| Nom d'utilisateur | `postgres` |
| Mot de passe | *(à saisir, ne pas versionner)* |
| Base de données | `postgis_35_sample` |

![ArcGIS Pro : fenêtre Connexion à la base de données vers postgis_35_sample](./images/03_pro_connexion_postgis_sample.png)

*Figure 3. Création du fichier de connexion vers `postgis_35_sample` avec le compte `postgres`.*

Le fichier de connexion `PostgreSQL-5433-postgis_35_sample(postgres).sde` apparaît alors dans le Catalogue. Il liste les tables de la base : `pointcloud_columns`, `us_gaz`, `tiger.addr`, `tiger.county`, etc.

![ArcGIS Pro : catalogue montrant les tables de la base postgis_35_sample](./images/04_pro_catalogue_sde_postgis_sample.png)

*Figure 4. Contenu de `postgis_35_sample` vu depuis le Catalogue.*

> [!NOTE]
> Cette base est une base **PostGIS classique** : ArcGIS y voit des tables, mais ce n'est **pas encore une géodatabase**. Il manque le référentiel `sde`, créé à l'étape suivante.

---

## 6. Créer la géodatabase d'entreprise

### 6.1 Préparer la bibliothèque ST_Geometry

Pour pouvoir manipuler les données spatiales avec le type **ST_Geometry** d'ESRI, il faut copier la bibliothèque `st_geometry.dll` dans le dossier `lib` de PostgreSQL.

1. **Copier** `st_geometry.dll` depuis le paquet ESRI :
   `Téléchargements\Esri\ArcGISPro_36_ST_Geometry_PostgreSQL_...\PostgreSQL\17\Windows64`

![Explorateur Windows : copie de st_geometry.dll](./images/05_copie_st_geometry_dll.png)

*Figure 5. Copie de `st_geometry.dll` (menu contextuel, bouton Copier).*

2. **Coller** dans `C:\Program Files\PostgreSQL\17\lib` (droits administrateur requis).

![Explorateur Windows : collage de st_geometry.dll dans PostgreSQL\17\lib](./images/06_collage_dans_lib_postgresql.png)

*Figure 6. Collage dans le dossier `lib` de PostgreSQL 17 : le fichier `st_geometry.dll` (45 062 Ko) apparaît en bas de liste.*

> [!NOTE]
> Cette étape est nécessaire si vous choisissez le type spatial ST_Geometry. Dans l'exemple, le type retenu ensuite est PostGIS, mais copier la bibliothèque ne gêne pas et laisse le choix ouvert.

### 6.2 Lancer l'outil *Créer une géodatabase d'entreprise*

Dans ArcGIS Pro : fenêtre **Géotraitement** puis outil **Créer une géodatabase d'entreprise**.

| Paramètre | Valeur de l'exemple | Explication |
|---|---|---|
| Plateforme de base de données | PostgreSQL | |
| Instance | `5433` | Instance PostgreSQL 17 |
| Base de données | `bd_idgeo_production` | Créée si elle n'existe pas |
| Administrateur de base de données | `postgres` | Super-administrateur PostgreSQL |
| Mot de passe de l'administrateur de base de données | *(secret)* | Mot de passe de `postgres` |
| Mot de passe de l'administrateur de la géodatabase | *(secret)* | Mot de passe qui sera donné à l'utilisateur `sde` |
| Nom de l'espace de table | *(vide)* | Optionnel, espace par défaut sinon |
| Fichier d'autorisation | `...\Partage_Data_Stagiaires\key...` | Fichier de clés de licence ESRI (*keycodes*) |
| Type spatial | **PostGIS** | Alternative : ST_Geometry |

![ArcGIS Pro : outil Créer une géodatabase d'entreprise avec ses paramètres](./images/07_pro_creer_geodatabase_entreprise.png)

*Figure 7. Paramètres de l'outil de géotraitement, prêt à être exécuté.*

Après exécution, la base apparaît dans pgAdmin. Le serveur 17 compte maintenant **3 bases** : `bd_idgeo_production`, `postgis_35_sample` et `postgres`.

![pgAdmin : base bd_idgeo_production dépliée avec ses schémas et extensions](./images/08_pgadmin_bd_idgeo_production.png)

*Figure 8. `bd_idgeo_production` dans l'arborescence pgAdmin (Catalogs, Extensions, Schemas...).*

### 6.3 Se connecter en tant que `sde`

Créer un nouveau fichier de connexion vers la base, cette fois avec l'utilisateur **`sde`** (administrateur de la géodatabase).

| Champ | Valeur |
|---|---|
| Nom d'utilisateur | `sde` |
| Base de données | `bd_idgeo_production` |
| Nom du fichier de connexion | `@admin_SDE_bd-idgeo_production` |

![ArcGIS Pro : connexion en sde à bd_idgeo_production](./images/09_pro_connexion_sde_bd_idgeo_production.png)

*Figure 9. Connexion `sde` vers `bd_idgeo_production`. Le nom de fichier `@admin_SDE_...` indique clairement qu'il s'agit d'un compte administrateur.*

> [!IMPORTANT]
> **`sde` est l'administrateur de la géodatabase d'entreprise.** Son rôle est de **créer les rôles et d'affecter les droits**. Il ne doit pas servir à stocker ni à éditer les données au quotidien.

---

## 7. Utilisateurs, rôles et privilèges

Après la création de la géodatabase : créer le **data owner**, les **rôles** et leurs **affectations**. On peut aussi créer des utilisateurs, des groupes, et accorder ou retirer des privilèges.

### 7.1 Les profils

```mermaid
flowchart TD
    DBA["Database administrator<br/>postgres, super-admin<br/>installe, crée les bases"] --> SDE["Geodatabase administrator<br/>sde<br/>crée les rôles, affecte les droits"]
    SDE --> OWN["Data owner<br/>propriétaire des données<br/>crée les classes d'entités"]
    SDE --> W["Data writer<br/>peut modifier les données"]
    SDE --> RD["Data reader<br/>lecture seule"]
    OWN -.->|"accorde des privilèges"| W
    OWN -.->|"accorde des privilèges"| RD
```

| Profil | Compte type | Peut faire | Ne devrait pas faire |
|---|---|---|---|
| **Database administrator** | `postgres` | Créer les bases, installer les extensions, sauvegarder | Servir de compte applicatif |
| **Geodatabase administrator** | `sde` | Créer les rôles et utilisateurs, affecter les droits, mettre à jour la géodatabase | Détenir les données métier |
| **Data owner** | ex. `dataowner` | Créer et modifier les classes d'entités, donner des droits sur ses données | Administrer les autres comptes |
| **Data writer** | ex. `editeur_x` | Modifier les données existantes | Créer ou supprimer des classes d'entités |
| **Data reader** | ex. `lecteur_x` | Consulter, utiliser dans des cartes | Modifier |

> Le profil *data reader* est ajouté ici en complément des notes d'origine (database administrator, data owner, data writer), car il est très courant en pratique.

### 7.2 Mise en place pas à pas

```mermaid
sequenceDiagram
    actor Admin as Administrateur SIG
    participant Pro as ArcGIS Pro
    participant PG as PostgreSQL
    Admin->>Pro: Connexion en sde
    Admin->>Pro: Créer le data owner (utilisateur et schéma)
    Pro->>PG: Création du rôle de connexion et du schéma
    Admin->>Pro: Créer les rôles (editeurs, lecteurs)
    Admin->>Pro: Créer les utilisateurs et les rattacher aux rôles
    Admin->>Pro: Modifier les privilèges (lecture, écriture)
    Pro->>PG: GRANT sur les classes d'entités
    Admin->>Pro: Se connecter en data owner pour charger les données
```

Les outils de géotraitement correspondants se trouvent dans la boîte à outils **Gestion des données > Géodatabase** : création d'un utilisateur de base de données, création d'un rôle de base de données, modification des privilèges. Les intitulés exacts varient légèrement selon la version et la langue.

> [!TIP]
> Privilégier ces outils plutôt que du SQL direct : ils créent le schéma du propriétaire et les objets attendus par la géodatabase, et gardent le référentiel cohérent.

### 7.3 Matrice de droits type

| Objet | `sde` | data owner | data writer | data reader |
|---|:-:|:-:|:-:|:-:|
| Créer une classe d'entités | ✅ | ✅ | ❌ | ❌ |
| Modifier les données | ✅ | ✅ | ✅ | ❌ |
| Lire les données | ✅ | ✅ | ✅ | ✅ |
| Créer des rôles et utilisateurs | ✅ | ❌ | ❌ | ❌ |
| Accorder des droits sur ses données | ✅ | ✅ | ❌ | ❌ |

*Matrice indicative à adapter à votre politique interne.*

---

## 8. Requêtes SQL utiles pour contrôler

À exécuter dans l'**outil de requête** de pgAdmin, une fois connecté à la base voulue.

```sql
-- Version de PostgreSQL
SELECT version();

-- Bases présentes sur le serveur
SELECT datname FROM pg_database WHERE NOT datistemplate ORDER BY datname;

-- Comptes et leurs attributs
SELECT rolname, rolsuper, rolcanlogin
FROM pg_roles
WHERE rolname NOT LIKE 'pg\_%'
ORDER BY rolname;

-- Schémas de la base courante (on doit voir sde et celui du data owner)
SELECT nspname
FROM pg_namespace
WHERE nspname NOT LIKE 'pg\_%' AND nspname <> 'information_schema'
ORDER BY nspname;

-- Version de PostGIS (base avec l'extension PostGIS)
SELECT postgis_full_version();

-- Tables géométriques déclarées dans PostGIS
SELECT f_table_schema, f_table_name, type, srid
FROM geometry_columns
ORDER BY 1, 2;
```

```sql
-- Contenu du référentiel de la géodatabase (schéma sde)
-- Les noms des tables internes peuvent varier selon la version de la géodatabase.
SELECT name, physicalname
FROM sde.gdb_items
LIMIT 20;
```

---

## 9. Sécurité et bonnes pratiques

- **Ne jamais écrire de mot de passe dans un dépôt Git** (notes, README, scripts). Utiliser un gestionnaire de mots de passe, ou pour les outils en ligne de commande le fichier `pgpass.conf` (Windows : `%APPDATA%\postgresql\`).
- **Ne pas travailler avec `postgres` au quotidien** : l'utiliser pour installer et créer les bases, rien d'autre.
- **Ne pas stocker de données dans le schéma `sde`** : créer un *data owner* dédié.
- **Un compte par personne**, rattaché à un rôle, plutôt qu'un compte partagé.
- **Séparer raster et vecteur** dans des géodatabases d'entreprise distinctes.
- **Nommer clairement les fichiers de connexion** (`@admin_SDE_...`, `@owner_...`, `@lecteur_...`) pour savoir quel compte est utilisé.
- **Sauvegarder** régulièrement la base (outils `pg_dump` ou `pg_basebackup`), pas seulement les fichiers de projet.
- Le fichier de licence (*keycodes*) et les fichiers de connexion `.sde` contiennent des informations sensibles : à ne pas committer.

Contenu conseillé pour le `.gitignore` du dépôt :

```gitignore
# Connexions et licences ArcGIS
*.sde
*.ecp
*keycodes*

# Secrets
.env
pgpass.conf
```

---

## 10. Problèmes fréquents

| Symptôme | Cause probable | Piste |
|---|---|---|
| L'outil échoue sur ST_Geometry ou « library not found » | `st_geometry.dll` absente du dossier `lib` | Recopier la DLL (étape 6.1), puis redémarrer le service PostgreSQL |
| Connexion refusée | Mauvais port | Vérifier le port de l'instance (ici `5433`, pas le `5432` par défaut) |
| Échec d'authentification | Mot de passe incorrect ou règle `pg_hba.conf` | Tester le même compte dans pgAdmin |
| Erreur sur le fichier d'autorisation | Fichier de clés absent, invalide ou périmé | Réexporter le fichier depuis le compte ESRI de l'organisation |
| La base n'apparaît pas dans pgAdmin | Arborescence non rafraîchie | Clic droit sur *Databases* puis *Refresh*, puis connexion à la base |
| ArcGIS affiche des tables mais pas de classes d'entités | Base PostGIS non « activée » comme géodatabase | Utiliser *Créer* ou *Activer une géodatabase d'entreprise* |
| Un utilisateur ne voit pas les données | Privilèges non accordés | Modifier les privilèges depuis le data owner ou `sde` |

---

## 11. Glossaire

| Français | Anglais | Définition |
|---|---|---|
| Géodatabase | Geodatabase | Conteneur ESRI de données géographiques |
| Géodatabase d'entreprise | Enterprise geodatabase | Géodatabase hébergée dans un SGBD, multi-utilisateurs |
| Classe d'entités | Feature class | Ensemble d'objets de même géométrie (point, ligne, polygone) |
| Jeu de classes d'entités | Feature dataset | Regroupement de classes d'entités partageant un système de coordonnées |
| Jeu de données raster | Raster dataset | Données matricielles |
| Propriétaire des données | Data owner | Compte qui possède les données et leur schéma |
| Administrateur de la géodatabase | Geodatabase administrator | Compte `sde` |
| Administrateur de base de données | Database administrator | Compte `postgres` |
| Fichier de connexion | Connection file | Fichier `.sde` qui mémorise une connexion |
| Espace de table | Tablespace | Emplacement physique de stockage dans PostgreSQL |
| Type spatial | Spatial type | Type de stockage de la géométrie : PostGIS ou ST_Geometry |

---

*Notes mises en forme pour Git. Les captures d'écran sont celles du document d'origine, non retouchées.*
