---
title: "Dossier de conception technique - Accessibilité, Losse-en-Gelaisse"
---

<p align="center">
  <img src="../images/EDC_A3_page_garde.png" alt="Illustration 2">
</p>

# Dossier de conception technique : exploiter des données à dominante géographique

**Projet stratégique visant la conformité à la Loi d’Orientation des Mobilités (LOM)**

CP Géomaticien, évaluation activité 3 (RNCP39877BC03), organisme de formation : IDGEO  
Client : Communauté d’Agglomération de Losse-en-Gelaisse  
Équipe projet (Cabinet ACMM Géomatique) : ABDI AHMED Chafii, DJIMOYEL ALLAHNDIGTA Mardochée, GUENE Abdou Lahat, MOSCA Manon

## Remerciements

Nos remerciements s’adressent en premier lieu à la Ville d’Anglet, dont l’engagement en faveur de l’ouverture des données publiques a rendu cette étude possible. En mettant à notre disposition ses données d’accessibilité de la voirie, elle nous a offert le territoire d’expérimentation sans lequel notre méthode n’aurait pu être éprouvée.

Nous sommes particulièrement reconnaissants à Monsieur Christophe Harnie, chef de projet TIC et usages numériques et référent accessibilité numérique à la Direction de la Communication, pour son accueil lors de notre première visioconférence et pour l’attention qu’il a portée à nos besoins comme à nos questions. Nous remercions également Monsieur Adrien Mittau-Dupreuilh, responsable du service Système d’Information Géographique – Valorisation des Données à la Direction des Systèmes d’Information, qui a répondu à nos questions techniques et nous a transmis les données utiles à nos analyses.

Nous remercions également Limoges Métropole, et tout particulièrement Madame Aurélie Bordas, dont les conseils sur les questions d’aménagement et sur les spécificités liées aux personnes à mobilité réduite ont considérablement enrichi notre réflexion. Nous tenons également à remercier Monsieur Alexandre Jérôme, du service Système d’Information Géographique, pour nous avoir fourni le Plan de Corps de Rue Simplifié (PCRS), une donnée précieuse qui a contribué à la réalisation de notre étude.

Ce projet doit aussi beaucoup au Syndicat des Mobilités Pays Basque-Adour, à l’INSEE, ainsi qu’aux sociétés qui ont réalisé le relevé d’Anglet (ADERA, ACCECIA, AG CARTO, ARCATHEME et AXESIG), dont les données ouvertes l’ont nourri.

Enfin, Madame Cécilia Leduc, responsable pédagogique, ainsi que l’équipe pédagogique de l’IDGEO, trouveront ici l’expression de notre sincère reconnaissance pour leur accompagnement et leurs conseils tout au long de ce projet.

## 1. Introduction

Garantir à chacun la possibilité de se déplacer librement dans l’espace public constitue aujourd’hui un enjeu central des politiques de mobilité et d’inclusion. Pour une personne en situation de handicap ou à mobilité réduite, la réussite d’un trajet dépend de la continuité de l’ensemble de la chaîne de déplacement : un trottoir trop étroit, une pente trop forte, un obstacle mal positionné ou une traversée non aménagée peuvent suffire à rendre un itinéraire difficile, voire impraticable. C’est dans ce contexte que l’agglomération de Losse-en-Gelaisse a engagé une démarche de connaissance fine de l’accessibilité de son territoire. Le présent rapport s’inscrit dans cette démarche. Il vise à proposer une méthode d’exploitation des données d’accessibilité collectées, depuis leur intégration et leur contrôle qualité jusqu’à leur analyse, leur cartographie et leur diffusion auprès des services de la collectivité, des partenaires et du public concerné. L’enjeu n’est donc pas uniquement de stocker des données, mais de les transformer en informations fiables, interprétables et mobilisables pour l’aide à la décision.

### 1.1 Contexte : Loi d’Orientation des Mobilités (LOM) et données d’accessibilité

Disposant de la compétence d’Autorité Organisatrice de la Mobilité, l’agglomération de Losse-en-Gelaisse est concernée par les obligations issues de la LOM. Ces obligations visent notamment à structurer, harmoniser et diffuser les informations relatives à l’accessibilité de la voirie et des transports afin de faciliter les déplacements des personnes en situation de handicap ou à mobilité réduite. Les données produites par les prestataires portent principalement sur les cheminements piétons situés dans un rayon d’environ 200 mètres autour des points d’arrêt prioritaires, ainsi que sur certains établissements recevant du public emblématique. Elles décrivent les conditions de déplacement à travers plusieurs éléments : tronçons de cheminement, obstacles, pentes, largeurs, traversées, équipements et points de connexion avec l’offre de transport. Ces informations sont stockées dans une base PostgreSQL/PostGIS conforme au standard Conseil National de l’Information Géolocalisée (CNIG) Accessibilité. Cette base constitue le socle de la présente mission, centrée sur l’exploitation, le contrôle et la diffusion des données. L’objectif est désormais d’en tirer une lecture opérationnelle des difficultés d’accessibilité, d’en vérifier la fiabilité et de proposer des outils permettant de prioriser les interventions sur le territoire.

### 1.2 Expression du besoin et périmètre du projet

L’agglomération exprime un besoin articulé autour de deux missions complémentaires.

La première mission consiste à concevoir un outil web d’analyse des problèmes d’accessibilité. Cet outil devra croiser les données d’accessibilité de la voirie avec l’offre de transport, la densité de population et les zones de travaux afin d’identifier les secteurs à traiter en priorité. Il devra également permettre la production de cartographies thématiques et d’indicateurs exploitables par les agents de la collectivité, mais aussi lors de présentations auprès des associations de personnes à mobilité réduite. La solution attendue devra être open source, réutilisable par d’autres territoires, responsive et conforme au référentiel RGAA.

La seconde mission porte sur la définition d’une méthodologie de contrôle qualité des données livrées par les prestataires. Il s’agit de vérifier leur conformité au modèle de données, leur complétude, leur cohérence attributaire et géométrique, puis de les confronter à des sources externes de référence tels que le Modèle Numérique de Terrain (MNT), le  Light Detection And Ranging (LiDAR HD), les orthophotographies ou les données topographiques. Cette démarche doit permettre d’identifier les anomalies potentielles et de sécuriser l’exploitation des résultats. À ces deux missions s’ajoute un volet de diffusion, à travers la proposition d’un portail Open Data conforme aux standards de diffusion et d’un SIG web intégrant des fonctionnalités d’analyse et de calcul d’itinéraires accessibles.

Le périmètre de la prestation est donc centré sur la chaîne de traitement, les analyses, les indicateurs, les cartographies thématiques, les contrôles qualité, le catalogage des données et la proposition d’une solution de diffusion web. Les volets relatifs à la détection de changements par intelligence artificielle et à la simulation d’aménagements seront abordés à titre prospectif, afin d’évaluer leur intérêt pour les futures mises à jour du système. En revanche, le projet n’inclut pas la collecte terrain initiale, confiée à des sociétés spécialisées, ni la production des référentiels externes mobilisés, tels que le MNT, le LiDAR HD, les orthophotographies ou les données topographiques. L’hébergement en production, la maintenance à long terme et l’administration complète des comptes utilisateurs seront également considérés comme des éléments à préciser dans une phase ultérieure.

### 1.3 Cadre légal et standards mobilisés

Le projet s’appuie sur plusieurs références réglementaires et techniques. La LOM, le standard CNIG et le profil NeTEx Accessibilité France constituent le cadre principal pour la structuration et la diffusion des données d’accessibilité. Les données de transport relèvent quant à elles du format GTFS, en lien avec les pratiques de diffusion du Point d’Accès National. À ces références s’ajoutent les normes et cadres relatifs à la qualité, aux métadonnées et à l’interopérabilité des données géographiques :

- ISO 19157 pour la qualité des données,
- ISO 19115 et ISO 19139 pour les métadonnées,
- la directive INSPIRE pour la diffusion des données géographiques,
- les exigences liées au RGPD et au RGAA pour les aspects web et accessibilité numérique. L’ensemble des choix techniques proposés dans ce rapport s’inscrit dans ce cadre.

Pour répondre à la commande, le rapport suit le cycle d’exploitation de la donnée. Il présente d’abord les sources mobilisées et leur rôle dans le projet, puis les étapes d’intégration, de structuration et d’harmonisation des données au sein de la base de données géographique. Il décrit ensuite la démarche de contrôle qualité destinée à garantir la fiabilité des données. Le rapport expose également la chaîne de traitement proposée, les analyses spatiales, les indicateurs et les cartographies thématiques permettant de répondre aux besoins de la collectivité. Enfin, il aborde les perspectives d’évolution liées à l’intelligence artificielle et à la simulation d’aménagements, avant de présenter les solutions de diffusion web, de catalogage et d’ouverture des données.

## 2. Base de données et ressources mobilisées

### 2.1. Présentation des données mobilisées

Le projet repose sur plusieurs jeux de données intégrés dans PostgreSQL/PostGIS afin d’analyser l’accessibilité des cheminements piétons pour les personnes à mobilité réduite (PMR), de prendre en compte les perturbations liées aux travaux et de réaliser des analyses territoriales.

Les données d’accessibilité de la ville d’Anglet constituent le jeu de données test utilisé pour développer et valider les traitements avant leur application à Losse-en-Gelaisse. Elles sont complétées par des données de travaux, de transport collectif, de démographie et de contrôle qualité.

| Catégorie | Source | Contenu principal | Utilité dans le projet | Licence |
|---|---|---|---|---|
| Accessibilité PMR | Ville d’Anglet, data.gouv.fr | Nœuds, tronçons, obstacles, traversées, rampes et équipements | Structurer le réseau piéton et analyser son accessibilité | Licence Ouverte 2.0 |
| Travaux | Ville d’Anglet , arrêtés municipaux | Chantiers, emprises, statuts, types de travaux et impactes chantiers sur les tronçons et noeuds | Identifier les perturbations temporaires | Selon les sources utilisées |
| Transport | transport.data.go uv.fr | Arrêts, lignes, courses et horaires GTFS | Relier les arrêts au réseau piéton accessible | ODbL et conditions particulières |
| Démographie | INSEE | Carroyage de 200 m et données sociodémographiques | Calculer la densité de population et repérer les secteurs prioritaires | Licence Ouverte 2.0, à confirmer pour le fichier utilisé |
| MNT | Ville d’Anglet | Modèle numérique de terrain (MNT) d’une résolution spatiale de 0,5 m | Analyse des pentes et des contraintes topographiques | Données non diffusées publique |
| PCRS | Limoges Métropole | Référentiel cartographique du corps de rue | Contrôler la cohérence géographique | Accès restreint aux ayants droit du PCRS. Diffusion non publique. Réutilisation soumise à l'autorisation de Limoges Métropole. |
| Photographies de terrain | Collecte terrain du projet | Photos horodatées des tronçons, obstacles et équipements | Assurer la traçabilité et le contrôle qualité | Selon les droits applicables |

Liens du tableau : <https://www.data.gouv.fr/> · <https://transport.data.gouv.fr/> · <https://www.insee.fr/fr/statistiques/8735162?sommaire=8735243>

Tableau 2.1 : Données mobilisées

Les données d’accessibilité d’Anglet sont structurées selon le standard CNIG Accessibilité. Le jeu utilisé a été mis à jour le 17 octobre 2025 et a été créé par un groupement comprenant ADERA, ACCECIA, AG CARTO, ARCATHEME et AXESIG.

Les données GTFS, publiées par le Syndicat des Mobilités Pays Basque-Adour, couvrent la période du 22 juillet 2026 au 4 juillet 2027 et ont été mises à jour le 14 août 2026. Le carroyage INSEE utilisé correspond au millésime 2021, avec des carreaux de 200 m de côté.

La densité de population est calculée à partir de la variable `ind`, qui représente le nombre d'individus par carreau. La formule `ind / ($area / 1000000)` permet de diviser ce nombre par la superficie du carreau exprimée en km². Le coefficient 1 000 000 sert à convertir les mètres carrés en kilomètres carrés. Le résultat correspond à la densité de population en habitants par km².

Le croisement de ces données avec le réseau PMR permet de repérer les secteurs densément peuplés présentant une accessibilité insuffisante.

### 2.2. Architecture de la base de données

La base PostgreSQL/PostGIS est organisée en quatre schémas métiers, permettant de séparer les données selon leur fonction tout en facilitant leur croisement.

| Schéma | Périmètre fonctionnel | Tables principales |
|---|---|---|
| Geostandard | Données d'accessibilité CNIG outdoor - cœur réglementaire du modèle. | Noeud, Troncon_Cheminement, Circulation, Traversee, Obstacle, Rampe, Escalier, Escalator, TapisRoulant, Ascenseur, Elevateur, PassageSelectif, Entree, Quai, Stationnement_PMR, Cheminement, CheminementTronconCheminement |
| Transport | Données GTFS (offre de transport public) | arret, routes, trips, stop |
| Travaux | Gestion temporelle des chantiers et leur impact sur tronçons et nœud | Chantier, moa, typetx, statut, etatReseau, impact_chantier |
| Densité | Données de démographie | Carreaux_200m_anglet |

Tableau 2.2 : Architecture de la base de données

Les droits d’accès sont organisés autour des profils `SuperAdmin` et `DataUser`, avec des autorisations adaptées aux différents schémas. Cette séparation facilite également la maintenance et l’actualisation indépendante des jeux de données.

### 2.3. Intégration et harmonisation des données

Les données ont été importées dans PostgreSQL/PostGIS à l’aide de **QGIS, de scripts SQL, de GTFS Go** et de **procédures automatisées**. Les données géographiques et attributaires ont ensuite été réparties dans les quatre schémas métiers.

Les données CNIG ont été harmonisées par la vérification des noms et types d’attributs, des identifiants, des géométries et des relations entre objets. Une couche complémentaire d’obstacles transmise par la Ville d’Anglet a notamment été utilisée pour améliorer leur représentation. Les relations entre tronçons, nœuds et quais ont été conservées pour les analyses de réseau.

Les données de travaux ont été organisées selon le modèle conceptuel de données (MCD). Les emprises initialement en EPSG:2154 disposent d’une géométrie complémentaire en EPSG:3943, obtenue avec `ST_Transform()`, afin de permettre leur croisement avec le réseau PMR.

Les données GTFS ont été importées à l’aide de GTFS Go, de QGIS et de scripts adaptés. Les identifiants standards, notamment `stop_id`, `route_id` et `trip_id`, assurent la conservation des relations entre arrêts, lignes, courses et horaires. Les arrêts ont ensuite été rapprochés des accès prioritaires transmis par la Ville d’Anglet et des quais du réseau accessible. Les correspondances incertaines nécessitent une vérification complémentaire.

Enfin, une colonne `photo` a été ajoutée aux tables concernées afin de référencer les photographies de terrain horodatées et hébergées à distance. Cette solution assure la traçabilité des observations sans modifier la structure générale du modèle CNIG.

### 2.4. Actualisation des données

Les modalités d’actualisation dépendent de la nature des données et de leur fréquence d’évolution.

- **Accessibilité PMR :**  mises à jour lorsqu'une modification physique du réseau est constatée ou lorsque de nouvelles données viennent compléter les cheminements existants en préservant autant que possible les identifiants et les relations existantes.
- **Travaux :** ajout des nouveaux chantiers et mise à jour de leur statut. La fonction `ST_Intersects()` permet de présélectionner les tronçons et nœuds situés dans les emprises ; les impacts réels doivent ensuite être confirmés. [code sql](https://github.com/chafiiabdi/analyse_iso15min_FRPMR/blob/main/impact_chantier.sql) de mise à jour.
- **Transport :** récupération périodique des fichiers GTFS, comparaison des versions et vérification des correspondances entre arrêts, accès prioritaires et quais. En complément, le dispositif GTFS-RT permet de récupérer des informations plus récentes sur les passages et les éventuelles perturbations du réseau.
- **Carroyage :** intégration des nouveaux millésimes INSEE en conservant les références temporelles nécessaires aux comparaisons.

Ces procédures combinent automatisation, analyses spatiales et vérifications manuelles afin de maintenir la cohérence et la fiabilité de la base. (Le détail en annexe)

[![Figure](images/edc_a3_fig01.png)](images/edc_a3_fig01.png)

Figure 2.4: Chaîne d’actualisation des données géographique

## 3.Contrôle qualité des données d'accessibilité

Les données d'accessibilité livrées par le prestataire constituent le socle de toutes les analyses de l'étude : graphe piéton, enclavement à quinze minutes en fauteuil roulant électrique, accessibilité par quartier, puis diffusion au format NeTEx. Un défaut non détecté à ce stade se propage à l'ensemble de la chaîne : un tronçon orphelin interrompt un itinéraire, une pente sous-estimée rend praticable un cheminement qui ne l'est pas. Le contrôle qualité ne relève donc pas d'une vérification de forme ; il conditionne la validité des résultats présentés en partie 4. Cette partie expose le cadre méthodologique retenu, les contrôles par comparaison à des sources externes, le MNT et le PCRS, les contrôles internes des attributs et de la topologie et la décision d'acceptation, puis la validation du socle de données avant les analyses.

### 3.1 Cadre méthodologique

#### 3.1.1 Référentiel normatif

La démarche s'appuie sur la norme ISO 19157-1 (Information géographique  - Qualité des données), articulée avec la norme de métadonnées ISO 19115. Ce choix répond à deux exigences. La norme fournit d'abord un vocabulaire commun (éléments, mesures, résultats de conformité), directement réutilisable dans le rapport qualité des fiches de métadonnées ISO 19139 (partie 6.1). Elle distingue ensuite l'évaluation interne, fondée sur les seules données livrées, de l'évaluation externe, qui les confronte à des sources de référence indépendantes. Le référentiel de conformité est le standard CNIG Accessibilité, dans lequel les données ont été livrées et sont conservées dans la base de l'étude (partie 2).

Le tableau 3.1.1 précise la portée de chacun des cinq éléments de qualité pour des données destinées au calcul d'itinéraires accessibles, et le nombre de contrôles qui s'y rattachent.

| Élément ISO 19157 | Sous-éléments retenus | Traduction pour les données PMR | Évaluation | Contrôles |
|---|---|---|---|---|
| Complétude | Omission, excédent | Objets manquants ou en double ; attributs CNIG non renseignés (pente, largeur utile, identifiant NeTEx) ; objet descriptif absent pour un type de tronçon ; objets livrés absents de la base | Interne, et comparaison à d'autres sources | 44 |
| Cohérence logique | Conceptuelle, de domaine, de format, topologique | Respect du modèle CNIG (relations nœud-tronçon, listes de valeurs, types) ; géométries valides ; réseau connexe | Interne | 50 |
| Exactitude de positionnement | Exactitude absolue | Position plausible des nœuds, des arrêts et des jeux de la Ville ; altitude comparée au MNT | Interne et externe | 3 |
| Exactitude thématique | Classification, attributs quantitatifs | Plausibilité des largeurs, pentes et ressauts ; pente déclarée comparée à la pente du terrain | Interne et externe | 10 |
| Qualité temporelle | Cohérence, validité | Dates antérieures à la livraison ; validité de l'offre de transport ; dates de chantier | Interne | 11 |

Tableau 3.1.1 : Éléments de qualité ISO 19157 appliqués aux données d'accessibilité

L'aptitude à l'usage, que la norme ajoute à ces cinq éléments, correspond ici à la décision d'acceptation présentée en 3.3 : les données permettent-elles de calculer des itinéraires fiables pour une personne à mobilité réduite ?

#### 3.1.2 Un contrôle inscrit dans le cycle de vie de la donnée

Le contrôle n'est pas une opération ponctuelle, réalisée une fois les données en place. Il intervient à chaque étape de leur cycle de vie, dans la base de données PostgreSQL/PostGIS de l'étude.

[![Figure](images/edc_a3_fig02.png)](images/edc_a3_fig02.png)

Figure 3.2:  Étapes du contrôle et nombre de contrôles exécutés Deux principes structurent cette organisation. Le premier est que **la recette conditionne l'intégration** : intégrer des données non qualifiées conduirait à corriger en interne des défauts relevant du prestataire, et à perdre la trace de ce qu'il a effectivement livré. La livraison est donc conservée à l'identique, en lecture seule, et toute correction intervient à l'intégration. Le second est la **non-destructivité** : les contrôles sont des requêtes de lecture, qui ne modifient pas les données contrôlées ; seuls leurs résultats sont écrits. La base de travail ne garde pas l'historique de ses modifications : c'est la comparaison systématique avec la livraison qui en tient lieu ; tout objet ajouté, supprimé ou déplacé, toute valeur mesurée modifiée, est relevé et peut être attribué.

#### 3.1.3 Une chaîne de contrôle automatisée

À chaque étape, le contrôle suit la même séquence, entièrement scriptée en SQL : exécution de l'ensemble des contrôles de l'étape par une fonction unique ; consignation de chaque anomalie sous une forme normalisée, avec la géométrie de l'objet ; calcul, pour chaque contrôle, du nombre d'objets non conformes et du taux de conformité, comparé au seuil ; proposition automatique d'une décision, puis décision retenue et justifiée par une personne.

Chaque contrôle est décrit par une ligne d'un catalogue : code, étape, élément ISO, gravité, seuil, requête des anomalies et requête de la population contrôlée. Les codes, de la forme CQ-&lt;domaine>-&lt;critère>-&lt;n°>, sont stables d'une exécution à l'autre ; ils assurent la traçabilité entre la requête, l'anomalie, le rapport et le retour au producteur. Par exemple “CQ-GEO-COMP-08” traduit le huitième contrôle qualité appliqué au schéma geostandard sur la complétude (CQ = contrôle qualité ; GEO = geostandard ; COMP = complétude ; 08 = numéro). Ajouter un contrôle revient à ajouter une ligne au catalogue. En savoir plus dans l’annexe A.13.

La gravité fixe le seuil. Un contrôle critique porte sur un défaut qui empêche l'usage, par exemple un tronçon relié à un nœud inexistant : il n'est conforme qu'avec 100 % d'objets conformes. Un contrôle majeur porte sur un défaut qui dégrade le résultat sans le bloquer, comme une entrée sans largeur de passage : le seuil est de 95 %. Un contrôle mineur documente les données, par exemple le nombre de valeurs conventionnelles, et n'a pas de seuil. La règle de décision en découle : la livraison est refusée si un contrôle critique est non conforme, acceptée avec réserves si un contrôle majeur l'est, acceptée sinon. Ces seuils sont des propositions de l'étude et ils devraient être validés par la collectivité et inscrits au cahier des charges de la prochaine collecte.

Le contrôle interne est **exhaustif** : chaque requête porte sur la totalité des objets. Seuls les contrôles externes coûteux, qui supposent une photo-interprétation ou une vérification de terrain, procèdent par échantillonnage.

### 3.2 Topologie : Contrôle par comparaison à des sources externes

La qualité des données d’accessibilité constitue un enjeu important pour garantir la fiabilité des informations mises à disposition des usagers et des collectivités. Les données produites par les prestataires peuvent présenter différentes anomalies, telles que des valeurs manquantes, des erreurs de mesure, des incohérences géométriques ou l’absence de certains éléments nécessaires à l’analyse de l’accessibilité.

Afin de contrôler ces données, nous avons mis en place une démarche reposant sur leur comparaison avec des sources externes indépendantes. L’objectif est de vérifier la cohérence des informations renseignées, de détecter d’éventuels écarts et d’identifier les données nécessitant une vérification complémentaire.

Deux approches complémentaires sont étudiées. La première repose sur l’exploitation du modèle numérique de terrain (MNT) d’Anglet pour contrôler les valeurs de pente et de dévers des cheminements. Ce contrôle s’appuie sur des requêtes SQL permettant d’extraire les altitudes au niveau des nœuds, ainsi que sur un modèle développé dans le Modeleur graphique de QGIS, qui complète cette première démarche en automatisant le calcul de ces indicateurs à l’échelle des tronçons et en plusieurs points le long des cheminements. La seconde approche utilise le Plan de corps de rue simplifié (PCRS), associé à un modèle de détection d’objets, afin d’identifier certains éléments urbains, notamment les passages piétons et le mobilier urbain.

Ces approches permettent de contrôler différentes dimensions de la qualité des données, notamment l’exactitude des valeurs renseignées, la complétude des objets recensés et leur cohérence avec des sources externes.

Les résultats obtenus ne constituent toutefois pas une référence absolue. Les écarts observés peuvent également provenir des limites des sources utilisées, comme la résolution du MNT, les caractéristiques du PCRS, les performances du modèle de détection ou les différences de date entre les données. Ces contrôles servent donc d’aide à la validation, en permettant de repérer les anomalies potentielles et de cibler les données à vérifier avant toute correction.

#### 3.2.1 Calcul de pente et dévers avec la couche MNT

Dans le cadre du contrôle des données d’accessibilité, nous avons utilisé la couche **MNT Anglet** afin de disposer d’une source altimétrique indépendante des données collectées sur le terrain. L’objectif était d’exploiter ces informations pour contrôler les valeurs de **pente et de dévers** associées aux cheminements.

Le traitement a été réalisé directement en **SQL avec PostGIS**, au sein de PostgreSQL. Plusieurs requêtes ont été développées afin d’extraire les altitudes du MNT au niveau des nœuds de cheminement, puis de les intégrer aux données existantes. Les nœuds sont stockés dans `geo_standards.noeud_cheminement`, en **EPSG:3943**, tandis que le MNT (`mnt.mnt_anglet`) est en **EPSG:2154**. Une reprojection est donc nécessaire pour effectuer les traitements.

**Synthèse des étapes de traitement :**

| Étape | Traitement réalisé | Objectif |
|---|---|---|
| 1. Reprojection des nœuds | Utilisation de ST_Transform() pour passer de l’EPSG:3943 à l’EPSG:2154. | Mettre les géométries dans le même système de coordonnées que le MNT. |
| 2. Extraction des altitudes | Jointure spatiale avec les tuiles raster à l’aide de ST_ConvexHull(m.rast) && n.geom_2154, puis extraction des valeurs avec ST_Value(). | Récupérer l’altitude du MNT à la position de chaque nœud. |
| 3. Vérification des résultats | Test sur un échantillon de 50 nœuds avant toute modification. | Vérifier la cohérence des coordonnées et des altitudes extraites. |
| 4. Mise à jour des données | Mise à jour de la colonne altitude de geo_standards.noeud_cheminement à partir des valeurs du MNT. Conversion en texte avec ::text, car la colonne est de type VARCHAR. | Compléter les données altimétriques des nœuds. |
| 5. Calcul de la pente | Calcul de la différence d’altitude entre deux nœuds, rapportée à leur distance horizontale. | Comparer les pentes estimées aux valeurs issues de la collecte terrain. |
| 6. Estimation du dévers | Calcul de la différence d’altitude entre deux points transversaux au cheminement, rapportée à leur distance. | Contrôler les valeurs de dévers à partir du MNT. |
| 7. Contrôle des résultats | Comparaison des valeurs calculées avec les données existantes et identification des écarts importants. | Repérer les cheminements nécessitant une vérification complémentaire. |

Tableau 3.2.1 : Synthèse des étapes de traitement

Les calculs reposent sur les formules suivantes :

- **Pente (%)** = (différence d’altitude / distance horizontale) × 100
- **Dévers (%)** = (différence d’altitude transversale / distance transversale) × 100

Cette première approche permet d’utiliser le MNT comme **source de contrôle indépendante** pour vérifier les données d’accessibilité collectées sur le terrain. Toutefois, le calcul du dévers nécessite de disposer de points situés de part et d’autre du cheminement.

Afin de compléter cette approche et d’automatiser les calculs à une échelle plus détaillée, nous avons développé une chaîne de traitement dans le **Modeleur graphique de QGIS**. Contrairement aux requêtes SQL précédentes, cette chaîne permet de calculer la pente longitudinale à l’échelle des tronçons et d’estimer le dévers en plusieurs points le long des cheminements. La section suivante présente son fonctionnement, les données utilisées en entrée, les traitements réalisés et les résultats obtenus.

##### 3.2.1.1.  Modélisation de la chaîne : outil de modélisation, paramètres d’entrée et de sortie

- La chaîne calcule, à partir du MNT, des valeurs indépendantes de **pente longitudinale** (dans le sens du déplacement) et de **dévers** (perpendiculairement), pour contrôler celles déjà renseignées dans la table des tronçons. Ces indicateurs aident à repérer les tronçons susceptibles de poser une difficulté à une personne en fauteuil roulant électrique.
- Elle est construite dans le **Modeleur graphique de QGIS**, qui relie les opérations sous forme de blocs, de leurs entrées à leurs sorties. Ce choix rend la chaîne automatisée, reproductible, traçable et facile à relancer à chaque mise à jour des données.

**Données d’entrée :** Le modèle utilise trois entrées principales.

| Entrée | Source | Contenu utilisé |
|---|---|---|
| Nœuds de cheminement | geo_standards.noeud_cheminement | Géométries ponctuelles, attributs, identifiant id_netex |
| Tronçons de cheminement | geo_standards.troncon_chemineme nt | Identifiant, géométrie linéaire, from, to, longueur |
| Modèle Numérique de Terrain | mnt.mnt_anglet | Altitude en tout point couvert par le raster |

Tableau 3.2.1.1 : Données d’entrée du modèle **Nœuds de cheminement**

Cette table fournit les géométries ponctuelles des nœuds ainsi que leurs attributs. Le champ id_netex représente l’identifiant métier utilisé pour établir la correspondance avec les tronçons.

**Tronçons de cheminement**

La table contient notamment l’identifiant du tronçon, la géométrie linéaire, le champ from qui désigne le nœud de départ, le champ to qui désigne le nœud d’arrivée, et le champ longueur.

La distinction entre nœud de départ et nœud d’arrivée n’est pas portée par la couche des nœuds. Elle est définie pour chaque tronçon par les relations suivantes :

`tronçon.from = n`œ`ud.id_netex` `tronçon.to   = n`œ`ud.id_netex`

Un même nœud peut donc être le nœud d’arrivée d’un tronçon et le nœud de départ d’un autre.

**Modèle Numérique de Terrain**

Le MNT, stocké dans `mnt.mnt_anglet`, permet d’extraire une altitude en tout point couvert par le raster. Les couches vectorielles et le MNT doivent être correctement superposés et exprimés dans des systèmes de coordonnées compatibles.

**Modèle graphique et résultats :** La figure 3.2.1.1 présente la chaîne complète. Elle comporte **14 traitements** répartis en deux voies qui partent des mêmes entrées :

- **Voie A (pente longitudinale)** : le MNT est échantillonné aux nœuds, ces altitudes sont jointes à chaque tronçon (nœud de départ via `from`, nœud d’arrivée via `to`), puis le dénivelé et la pente en pourcentage sont calculés. Le calcul de la pente retourne une valeur nulle si la longueur est nulle ou absente.
- **Voie B (dévers)** : des points sont générés tous les 5 m le long de chaque tronçon (avec un décalage de 1 m au début et à la fin), puis deux points latéraux sont créés à 0,5 m de part et d’autre de l’axe, à − 90° et + 90°. Le MNT est échantillonné sur chacun d’eux, les altitudes sont jointes sur l’identifiant du point, et l’écart entre le côté droit et le côté gauche donne le dénivelé transversal.

[![Figure](images/edc_a3_fig03.png)](images/edc_a3_fig03.png)

[**Figure 3.2.1.1 :** 🔗 **Voir le schéma de l'ETL en plein écran**](https://abdou123-guene.github.io/etl/index.html) · [Code source sur GitHub](https://github.com/abdou123-guene/abdou123-guene.github.io/blob/main/docs/etl/index.html)

#### 3.2.2 Télédétection des éléments urbains à partir du PCRS pour le contrôle des

données d’accessibilité

##### 3.2.2.1 Principe de détection des passages piétons et du mobilier urbain

La détection automatique d’objets à partir d’images aériennes constitue aujourd’hui une approche utilisée pour l’identification et le suivi d’équipements urbains. Les progrès récents de la vision par ordinateur et de l’apprentissage profond permettent de détecter et localiser automatiquement des objets présents dans l’espace public à partir d’images à haute résolution. Les modèles de la famille YOLO (You Only Look Once) sont particulièrement utilisés dans ce contexte en raison de leur capacité à détecter simultanément plusieurs objets dans une même image tout en conservant des temps d’exécution réduits. Les travaux de Redmon et al.1 ont notamment démontré l’efficacité de cette approche pour la détection d’objets en temps réel.

Plusieurs études ont également appliqué ces méthodes au domaine des infrastructures de transport. L’étude Automated GIS-Based Framework for Detecting Crosswalk Changes from Bi-Temporal High-Resolution Aerial Images2 propose par exemple une méthode automatisée permettant de détecter les évolutions de passages piétons à partir d’images aériennes acquises à différentes dates. Les auteurs montrent que cette approche peut contribuer à maintenir à jour les inventaires d’équipements routiers tout en réduisant les opérations de relevé manuel. Cette démarche présente un intérêt particulier dans un contexte de contrôle de complétude et de mise à jour des données géographiques.

Une autre étude3 récente s'appuie sur YOLOv8 pour la reconnaissance automatisée des passages piétons dans un contexte de surveillance urbaine intelligente. Les résultats obtenus montrent le potentiel de ces modèles pour identifier rapidement les infrastructures dédiées aux déplacements piétons et alimenter les processus de gestion et de maintenance des voiries. Dans le cadre de cette étude, le Plan de Corps de Rue Simplifié (PCRS) a été retenu comme source d’imagerie de référence. Ce référentiel, produit à très grande échelle, présente une précision géométrique pouvant atteindre 10 cm et constitue un support particulièrement adapté à l’identification d’objets présents dans l’espace public. L’objectif n’est pas de produire directement une donnée d’accessibilité, mais d’évaluer le potentiel d’une détection automatique des passages piétons et du mobilier urbain comme outil d’aide au contrôle de la complétude des données. Les objets détectés pourraient ainsi constituer une source complémentaire permettant de repérer des éléments potentiellement absents ou nécessitant une vérification dans les bases de données d’accessibilité.

##### 3.2.2.2 Résultats obtenus et potentiel pour le contrôle qualité

Avant d’analyser les résultats obtenus, il est important de préciser que ceux-ci reposent sur les scripts Python développés dans le cadre de cette étude, dont le détail est présenté dans la partie 5.1.

1 [[1506.02640] On ne regarde qu’une seule fois : détection unifiée et en temps réel des objets](https://arxiv.org/abs/1506.02640) 2 Antwi, R.B., Takyi, S., Karaer, A., Ozguven, E.E., Kimollo, M., Moses, R., Dulebenets, M.A. & Sando, T. (2024). Automated GIS-Based Framework for Detecting Crosswalk Changes from Bi-Temporal High-Resolution Aerial Images.

3 Kandavel, M., Sureshkumar, A. & Dhanaraj, R.K. (2025). Autonomous Traffic-Monitoring Pedestrian Crossing Detection with Motion Sensors and Maintenance Decision Systems in Smart Cities Using YOLOv8. lien : [Autonomous Traffic-Monitoring Pedestrian Crossing Detection with Motion Sensors and Maintenance](https://www.mdpi.com/2673-4591/118/1/92) [Decision Systems in Smart Cities Using YOLOV8](https://www.mdpi.com/2673-4591/118/1/92) Pour le choix du mobilier urbain à détecter, nous avons fait le choix de travailler sur les places de stationnement réservées aux personnes en situation de handicap. L’objectif était de tester la capacité du modèle à identifier un objet urbain présentant des caractéristiques visuelles spécifiques. Les résultats obtenus montrent que les passages piétons se détectent facilement. Leur forme est très répétitive et homogène, ce qui facilite leur apprentissage par le modèle. Malgré certaines limites méthodologiques, le modèle a réussi à détecter correctement la quasi-totalité des passages piétons présents sur les zones testées.

À l’inverse, les résultats obtenus pour les places PMR sont plus mitigés. Bien que le nombre d’exemples utilisés pour l’entraînement soit relativement similaire à celui des passages piétons, les performances sont moins bonnes. Les places PMR présentent en effet une plus grande variabilité visuelle et sont parfois difficiles à distinguer d’autres éléments présents dans l’environnement urbain. Nous avons donc rencontré beaucoup moins de difficultés avec la détection des passages piétons qu’avec celle des places PMR. Cette expérimentation montre que la réussite de la détection ne dépend pas uniquement du nombre d’objets utilisés pour l’entraînement, mais également de leur diversité et de la facilité avec laquelle leurs caractéristiques visuelles peuvent être apprises par le modèle.

Malgré ces limites, les résultats obtenus sont encourageants. Ils montrent qu’une approche basée sur l’intelligence artificielle peut constituer une aide intéressante pour le contrôle de la complétude des données d’accessibilité, notamment pour les objets présentant des caractéristiques visuelles facilement identifiables comme les passages piétons.

##### 3.2.2.3 Limites et perspectives d'amélioration

Plusieurs limites ont été observées au cours de cette expérimentation. Tout d’abord, le découpage du PCRS en tuiles de 640 × 640 pixels n’était pas toujours optimal. Avec des tuiles plus grandes, de l’ordre de 1024 × 1024 pixels, le modèle aurait probablement bénéficié d’un contexte plus important lors de l’apprentissage. Dans plusieurs cas, un même passage piéton a été découpé entre deux tuiles, ce qui a conduit à des détections fragmentées en deux parties au lieu d’une seule.

Concernant les places PMR, le modèle a parfois confondu certains objets avec la classe recherchée, notamment des piscines dont la couleur bleue est proche de celle du marquage PMR. D’autres erreurs de classification ont également été observées. Ces résultats peuvent s’expliquer par le manque de diversité du jeu d’entraînement et par le nombre limité d’exemples provenant de contextes urbains variés.

Ces observations montrent que l’amélioration des performances passe avant tout par l’enrichissement du jeu de données d’apprentissage. L’intégration d’exemples plus diversifiés, couvrant différents types d’environnements, de marquages et de conditions d’acquisition, permettrait de renforcer la capacité de généralisation du modèle.

Enfin, des tests complémentaires pourraient être menés sur d’autres types de mobilier urbain ou d’aménagements liés à l’accessibilité afin d’évaluer plus largement le potentiel de l’intelligence artificielle comme outil d’assistance au contrôle qualité et à la mise à jour des bases de données géographiques.

### 3.3 Contrôles internes des attributs et de la topologie ; QAccess comme outil de comparaison

**Contrôle des valeurs et de la topologie** Au-delà de la conformité au modèle et de la complétude (partie 3.4), les contrôles internes vérifient la validité et la plausibilité des attributs. Les valeurs des fichiers CSV étant stockées sous forme de texte, les mesures sont testées quant à leur conversion numérique et à leur domaine de validité. Le schéma synthétise les principales anomalies et les résultats de la dernière exécution.

Le standard CNIG décrit chaque tronçon par ses deux nœuds et sa longueur, sans tracé ; deux contrôles topologiques propres à ce format sont donc ajoutés. Aucun nœud n'est à moins de 10 cm d'un autre, mais 2 tronçons ont une longueur déclarée inférieure à la distance à vol d'oiseau entre leurs nœuds, et 3 une extrémité à plus de 1 m de leur nœud : tous rejoignent deux nœuds déplacés après la livraison. Les longueurs nulles de trois tronçons livrés ont été remplacées par la distance entre leurs nœuds, sans que cette correction soit tracée.

La livraison étant conservée intacte, sa comparaison avec la base de travail distingue les défauts du prestataire de ceux de la base. Rejoué le 30/10/2026 (exécution n° 9), le contrôle porte sur 118 contrôles : 85 sont conformes, 13 d'information, 4 sans objet et 16 non conformes, dont 10 critiques. Un seul écart relève du prestataire : 20 entrées sans largeur de passage. Les autres portent sur la base de travail, l'offre de transport, les travaux et la table des photos, et se corrigent sans nouvelle livraison. La livraison est donc acceptée à titre provisoire, avec réserves. **Perspective : comparaison avec QAccess** Développé en SQL pour cette étude, le dispositif pourrait être comparé à QAccess, projet open source de Someware et du Cerema dédié à la collecte et au contrôle des données d’accessibilité sous QGIS/QField. Non testé dans cette étude, il permettrait de confronter les anomalies détectées et de repérer d’éventuelles divergences d’interprétation du standard, notamment pour les codes conventionnels. Utilisé dès la collecte, un outil de saisie contraint par le standard pourrait prévenir certains défauts en amont.

### 3.4 Validation du socle de données avant analyse : conformité au MCD, complétude, validité topologique et géométrique

[![Figure](images/edc_a3_fig04.png)](images/edc_a3_fig04.png)

Figure 3.4: Chaîne de validation du socle de données

Le catalogue compte au total 118 contrôles : 55 critiques, 50 majeurs et 13 mineurs ou d'information. En savoir sur le tableau ci-dessous et les détails dans [le tableau de bord contrôle qualité](https://djimoyelmardo.github.io/dashbord_qualite_edc_acces/tableau_bord_qualite_supabase.html)

| Domaine | Données contrôlées | Exemples de contrôles | Contrôles | dont critiques |
|---|---|---|---|---|
| Accessibilité (GEO) | Nœuds, tronçons et objets descriptifs de la base ; comparaison | Tronçon vers un nœud inexistant, valeurs, objet descriptif manquant, , pente comparée au MNT | 63 | 30 |
| Modèle (MOD) | Structure de la base face à la livraison | Attribut utile aux analyses absent du modèle, table livrée non intégrée | 2 | 0 |
| Offre de transport (TRP) | Arrêts et courses retenus pour l'étude ; flux GTFS importé | Course sans ligne ou sans horaire, accessibilité hors domaine, arrêt accessible devenu inaccessible | 25 | 14 |
| Travaux (TRV) | Chantiers et tronçons impactés | Chantier sans maître d'ouvrage connu, date invalide, chantier sans tronçon impacté | 14 | 7 |
| Population (DEN) | Carreaux INSEE de 200 m | Carreau sans identifiant, carreau recouvrant la commune non retenu | 6 | 3 |
| Sources externes (REF) | Open data de la Ville, IGN, INSEE, BAN, GTFS, NeTEx | Source sans licence vérifiée, géométrie invalide, place PMR de la Ville absente du relevé | 5 | 0 |
| Contrôles de terrain (QLT) | Table des photos de contrôle | Photo sans date ou sans objet, colonne de format inadapté | 3 | 1 |
| Total |  |  | 118 | 55 |

Tableau 3.4: Synthèse résultats contrôle qualité

## 4. Analyses et cartographie thématiques

### 4.1. Méthode commune: construction du graphe, utilisation de pgRouting et définition du coût d’accessibilité

L’objectif de cette étape est de transformer les données de cheminement stockées dans PostgreSQL/PostGIS en un graphe exploitable par l’extension pgRouting. Ce graphe constitue le socle des analyses d’accessibilité prévues dans la suite de l’étude. Il doit notamment permettre :

- le calcul d’itinéraires ;
- le calcul de distances sur le réseau ;
- la vérification de la continuité du réseau ;
- l’identification des portions du réseau atteignables ;
- la préparation des analyses d’accessibilité à 15 minutes et par quartier. La méthode repose sur les relations déjà présentes dans les données sources : la table des tronçons contient à la fois les identifiants métier des nœuds de départ et d’arrivée (champs from et to) et leurs identifiants numériques (noeud_depart_id et noeud_arrivee_id). Elle porte aussi la pente et le dévers de chaque tronçon. Il n’est donc pas nécessaire de reconstruire ces relations par proximité spatiale, ni de calculer la pente et le dévers à partir du MNT.

Dans un premier temps, le coût du graphe est la longueur des tronçons, exprimée en mètres. Cette première version permet de tester la continuité du réseau et le fonctionnement de pgRouting. La partie 4.2 en dérive un graphe dédié au fauteuil roulant électrique : le coût devient un temps de parcours en secondes, calculé à partir de la vitesse que permettent la pente, le dévers, la largeur utile, le revêtement, les obstacles et les tronçons de type escalier en sont exclus.

**Organisation des données utilisées:** Les objets mobilisés sont enregistrés dans le schéma geo_standards :

- geo_standards.noeud_cheminement : table source contenant les nœuds, leurs coordonnées et leurs attributs ;
- geo_standards.troncon_cheminement : table contenant les tronçons, leurs relations avec les nœuds, leur longueur, leur pente et leur dévers ;
- geo_standards.v_troncon_pgrouting : vue technique dédiée aux calculs avec pgRouting. Les couches complémentaires utilisées par l’analyse en fauteuil roulant électrique (circulation, rampes, quais, obstacles, arrêts de bus à quai, MNT) sont décrites en 4.2.2.

**Structure de la table des tronçons:** La table geo_standards.troncon_cheminement contient les tronçons du réseau piéton. Chaque enregistrement représente une arête du graphe. Les principaux champs sont :

| Champ | Description |
|---|---|
| id | Identifiant numérique de l’enregistrement, utilisé comme identifiant d’arête |
| troncon_id_netex | Identifiant métier du tronçon |
| typetronco | Type du tronçon |
| statutvoi | Statut de la voie |
| distance | Longueur déclarée du tronçon, en mètres (stockée en texte) |
| from, to | Identifiants métier des nœuds de départ et d’arrivée (texte) |
| noeud_depart_id, noeud_arrivee_id | Identifiants numériques des nœuds de départ et d’arrivée |
| pente | Pente du tronçon, en pourcentage (entier) |
| devers | Dévers du tronçon, en pourcentage (entier) |
| geom | Géométrie linéaire du tronçon |

Tableau 4.1: Principaux champs de la table `geo_standards.troncon_cheminement`

La table comporte aussi des champs de service (fid, idtroncon, comm, noeud_depart_type, noeud_arrivee_type). Le champ typetronco distingue plusieurs catégories de cheminement, par exemple les trottoirs, chemins piétons, traversées piétonnes, rampes, escaliers ou quais. Les tronçons de type escalier restent dans le graphe de base, mais sont exclus du calcul pour le fauteuil roulant électrique (partie 4.2).

from et to étant des mots réservés en SQL, ils doivent être écrits entre guillemets doubles dans les requêtes ("from", "to").

**Préparation géométrique des nœuds:** La table geo_standards.noeud_cheminement contient les points de connexion du réseau. Les principaux champs utilisés sont :

| Champ | Description |
|---|---|
| id | Identifiant numérique du nœud |
| id_netex | Identifiant métier du nœud |
| typnoeud | Type du nœud |
| geom | Géométrie ponctuelle du nœud |

Tableau 4.1-1: Principaux champs de la table `geo_standards.noeud_cheminement`

**Relation entre from, to, source et target:** Les champs from et to contiennent les identifiants métier des nœuds. La table des tronçons porte déjà les identifiants numériques correspondants, qui deviennent les colonnes source et target de pgRouting :

| Champ du tronçon | Nœud rattaché (via id_netex) | Identifiant numérique | Colonne pgRouting |
|---|---|---|---|
| from | Nœud de départ | noeud_depart_id | source |
| to | Nœud d’arrivée | noeud_arrivee_id | target |

Tableau 4.1-2: Correspondance entre les champs des tronçons et les colonnes `source` et `target` de pgRouting

Les valeurs de `source` et `target` ne sont donc pas obtenues par proximité : elles proviennent des relations attributaires entre les tronçons et les nœuds. La requête suivante vérifie que les identifiants numériques sont cohérents avec `from` et `to`. Le résultat attendu est zéro ligne ([sql](https://github.com/abdou123-guene/abdou123-guene.github.io/tree/main/docs/edc2/5.1.4%20Relation%20entre%20from%2C%20to%2C%20source%20et%20target.sql)).

**Contrôles de la vue pgRouting:**

**Tous les tronçons sont-ils intégrés ?**

La comparaison suivante permet de vérifier si tous les tronçons ont été intégrés à la vue. Une différence indique que certains tronçons ont été exclus en raison d’un identifiant, d’un nœud, d’une longueur vide, nulle ou négative, ou d’une géométrie manquante ([sql](https://github.com/abdou123-guene/abdou123-guene.github.io/tree/main/docs/edc2/Tous%20les%20tron%C3%A7ons%20sont-ils%20int%C3%A9gr%C3%A9s%20%3F.sql)) .

**Les champs obligatoires sont-ils renseignés** ([sql](https://github.com/abdou123-guene/abdou123-guene.github.io/tree/main/docs/edc2/Les%20champs%20obligatoires%20sont-ils%20renseign%C3%A9s%20%3F.sql)) ?

**Les arêtes sont-elles uniques (**[sql](https://github.com/abdou123-guene/abdou123-guene.github.io/tree/main/docs/edc2/Les%20ar%C3%AAtes%20sont-elles%20uniques%20%3F.sql)) ?

**Prise en compte du sens du réseau:** Dans cette première modélisation, le réseau est considéré comme bidirectionnel :

`directed := false`

Les champs `from` et `to` définissent l’orientation de référence du tronçon, mais ne prouvent pas l’existence d’un sens unique de déplacement. Si des contraintes différentes selon le sens sont identifiées ultérieurement, le modèle pourra intégrer :

- `cost` pour le parcours de `source` vers `target` ;
- `reverse_cost` pour le parcours de `target` vers `source`. Pour l’analyse en fauteuil roulant électrique (partie 4.2), le réseau reste parcourable dans les deux sens : `cost` et `reverse_cost` sont renseignés avec la même valeur, puisque la même vitesse est appliquée à l’aller et au retour.

**Test du graphe avec Dijkstra:** Une fois la vue créée et contrôlée, un premier itinéraire est calculé entre deux nœuds. Les valeurs 100 et 281 sont utilisées comme exemples et doivent correspondre à des nœuds réellement présents dans le graphe. Le résultat contient les nœuds traversés, les arêtes empruntées, le coût de chaque étape et le coût cumulé ([sql](https://github.com/abdou123-guene/abdou123-guene.github.io/tree/main/docs/edc2/5.1.10%20Test%20du%20graphe%20avec%20Dijkstra.sql)) .

[![Figure](images/edc_a3_fig05.png)](images/edc_a3_fig05.png)

Figure 4.1 : Résultat de la requête Dijkstra (exemple)

Un résultat vide peut signifier que les deux nœuds appartiennent à deux composantes déconnectées (voir partie 4.2)

Les deux graphes sont construits à partir de la même table de tronçons : ils partagent donc les mêmes tronçons, les mêmes nœuds et les mêmes identifiants.

### 4.2 Analyse de l'accessibilité piétonne à 5, 10 et 15 minutes

#### 4.2.1. Objectif et méthodologie générale

Dans le cadre du projet, le cahier des charges prévoit la réalisation de cartographies et d'indicateurs thématiques, notamment sur l'enclavement piéton à 15 minutes pour une personne en fauteuil roulant électrique.

Cependant, le cahier des charges ne précisait pas les points de départ de déplacement à utiliser pour cette analyse. Afin de définir un scénario de déplacement pertinent, le responsable du service Système d’Information Géographique - Valorisation des Données de la Ville d’Anglet a été consulté. Il a identifié les déplacements depuis les accès prioritaires aux arrêts de bus vers les équipements publics parmi les besoins importants à étudier pour les personnes à mobilité réduite.

Sur cette base, les accès prioritaires aux arrêts de bus ont été retenus comme points de départ de l’analyse. Celle-ci vise à déterminer les cheminements atteignables en fauteuil roulant électrique en 5, 10 et 15 minutes, afin d’identifier les secteurs les mieux desservis et ceux présentant des difficultés d’accessibilité.

L’analyse d’accessibilité est réalisée uniquement sur le réseau de cheminements PMR conforme au modèle CNIG. Le réseau OpenStreetMap (OSM) est utilisé en complément comme couche cartographique pour examiner les interruptions apparentes et les continuités potentielles du réseau PMR.

Les traitements ont été réalisés avec PostgreSQL/PostGIS et pgRouting, en tenant compte des caractéristiques des tronçons, des contraintes d'accessibilité et des temps de parcours.

[![Figure](images/edc_a3_fig06.png)](images/edc_a3_fig06.png)

Figure 4.2.1: Méthodologie de l’analyse d’accessibilité piétonne PMR

#### 4.2.2. Analyse principale - Réseau de cheminements PMR (CNIG)

##### 4.2.2.1. Préparation et enrichissement du réseau

Cette analyse repose sur le réseau PMR stocké dans la vue pgrouting `geo_standards.v_troncon_pgrouting`, composée de 1184 tronçons. Chaque tronçon possède un identifiant, une géométrie, une longueur, le coût de déplacement dans le sens source→target, coût de déplacement dans le sens target→source,  un nœud de départ et un nœud d'arrivée.

Le réseau a été enrichi avec les informations issues des tables du géostandard CNIG : circulation, traversée, rampe, quai et obstacle. Au total, 892 obstacles ont été rattachés aux tronçons. Les données utilisées concernent notamment les largeurs utiles, les ressauts, les obstacles et l'état du revêtement.

Lorsqu'un tronçon comporte plusieurs obstacles, leurs informations sont regroupées afin de conserver une seule ligne par tronçon dans le réseau. La largeur utile minimale est retenue pour évaluer la contrainte la plus importante, tandis que les types et le nombre d'obstacles sont conservés.

Scripts SQL :  [jointure des critères d'accessibilité](https://github.com/chafiiabdi/analyse_iso15min_FRPMR/blob/main/Jointure_criteres_base.SQL).

##### 4.2.2.2. Classification des tronçons et règles de calcul

L'analyse repose sur plusieurs critères d'accessibilité : la pente, le dévers, la largeur utile, les obstacles, les ressauts et l'état du revêtement. Ces informations permettent de classer les tronçons selon leur conformité et de déterminer leur vitesse de parcours.

Trois classes ont été retenues :

**Tableau - Classification des tronçons et règles de simulation**

| Classe | Signification | Exemples de règles |
|---|---|---|
| Conforme | Toutes les valeurs sont dans les normes | Largeur suffisante, pente et dévers dans les limites retenues, absence de non-conformité identifiée. |
| Non conforme | Passage possible mais difficile, hors des normes | Pente de plus de 5 % hors des tolérances ; dévers de plus de 2 % ; passage de moins de 0,80 m, largeur de moins de 1,20 m ; ressaut de plus de 2 cm |
| Inconnu | Les Informations disponibles ne permettent pas de déterminer la conformité, sans qu'une non-conformité soit identifiée | Pente ou largeur non renseignée, caractéristiques incomplètes du tronçon. 8888. |

Tableau 4.2.2.2 - Classification des tronçons et règles de simulation

Les motifs de non-conformité et les informations manquantes sont conservés dans les attributs de chaque tronçon pour expliquer les résultats.

**Choix des vitesses de déplacement**

Selon le Cerema, une personne en fauteuil roulant circulant sur un trottoir doit respecter l’allure du pas, soit une vitesse maximale de 6 km/h, conformément aux règles de circulation prévues par l’article R.412-34 du Code de la route. C’est pourquoi une vitesse de référence de 6 km/h a été retenue pour simuler les déplacements en fauteuil roulant électrique sur les cheminements piétons. Cette vitesse est réduite à 3 km/h lorsque les caractéristiques du cheminement présentent des difficultés de déplacement.

Les autres tronçons non conformes peuvent être conservés dans le modèle à vitesse réduite, mais leur présence dans un résultat ne prouve pas leur franchissabilité réelle, notamment lorsque les contraintes sont importantes.

##### 4.2.2.3. Calcul des cheminements atteignables

Les accès prioritaires proviennent de la table `transport.acces_arret_bus_prio`. Chaque accès est raccordé au réseau PMR à partir de son quai associé.

Le temps de parcours d'un tronçon est calculé selon la formule : T= (L \* 3,6) / V

Avec :

●(T) : temps de parcours en secondes ;

●(L) : longueur du tronçon en mètres ; ●(V) : vitesse retenue en km/h. ●3,6 : coefficient de conversion permettant d'obtenir un temps en secondes à partir d'une longueur en mètres et d'une vitesse exprimée en km/h. Le temps calculé constitue le coût de déplacement de chaque tronçon, utilisé par pgRouting pour déterminer les portions de réseau atteignables en **300, 600 et 900 secondes**. Les calculs prennent également en compte les tronçons partiellement atteints lorsque le temps disponible se termine au milieu d'un cheminement.

Les résultats sont stockés dans les vues matérialisées `iso15min.mv_simulation_pmr_reseau` et `iso15min.mv_simulation_pmr_portions`, puis exploités dans `iso15min.v_simulation_pmr_isochrones`.

Les résultats permettent de visualiser les cheminements atteignables depuis chaque accès prioritaire, tout en distinguant les tronçons conformes, non conformes et inconnus ainsi que les motifs associés.

Script SQL : [Calcul des portions atteignables](https://github.com/chafiiabdi/analyse_iso15min_FRPMR/blob/main/tron%C3%A7ons_atteignables_300_600_900.sql).

##### 4.2.2.4. Résultats de l’analyse du réseau PMR

Les indicateurs présentés ci-dessous ont été calculés à partir des résultats de l’analyse précédente. Les longueurs des portions atteignables ont été calculées sans double comptage, lorsqu’un tronçon est atteint depuis plusieurs accès prioritaires, la partie commune n’est comptée qu’une seule fois pour chaque durée étudiée.

###### 4.2.2.4.1. Longueur totale du réseau et longueurs atteignables

Le graphe PMR contient 1 184 tronçons et représente une longueur géométrique totale de 18,26 km. Sur les 70 accès prioritaires, 66 disposent d’un raccordement calculable. Les résultats montrent la part de ce réseau atteignable depuis au moins l’un de ces accès.

| Durée | Longueur atteignable | Part du réseau PMR |
|---|---|---|
| 5 minutes (300 s) | 15,44 km | 84,55 % |
| 10 minutes (600 s) | 17,77 km | 97,30 % |
| 15 minutes (900 s) | 18,10 km | 99,11 % |

Tableau 4.2.2.4.1:  Longueur du réseau PMR atteignable sans double comptage, pour l’ensemble des accès calculables.

Après 15 minutes, 99,11 % du réseau étudié apparaît atteignable depuis au moins un accès prioritaire. Ce résultat mesure la couverture cumulée du graphe et non l’accessibilité effective des cheminements. Il ne signifie pas qu’un seul accès permet de parcourir 99,11 % du réseau.

###### 4.2.2.4.2. Répartition des cheminements selon leur conformité

Sur l’ensemble de 18,26 km du réseau, 4,33 km de tronçons sont classés conformes (23,69 %), 12,43 km non conformes (68,09 %) et 1,50 km inconnus (8,22 %). Conformément à la règle de calcul retenue; les escaliers restent exclus des calculs de parcours.

[![Figure](images/edc_a3_fig07.png)](images/edc_a3_fig07.png)

Figure 4.2.2.4.2 : Répartition des longueurs de tronçons par classe de conformité (pourcentages de longueur, sans double comptage).

La part des cheminements conformes reste proche de 24 % quelle que soit la durée étudiée, alors que près de 68 % des longueurs atteignables sont classées non conformes. L’augmentation des distances atteignables ne traduit donc pas nécessairement une amélioration de la conformité des cheminements.

#### 4.2.3. Limites de l’analyse et qualité des données

##### 4.2.3.1. Influence de la connexité du réseau PMR

Le réseau PMR comporte 15 composantes connexes, c’est-à-dire 15 groupes de tronçons reliés entre eux, mais séparés des autres groupes. Le plus grand groupe rassemble 434 nœuds sur les 1 146 nœuds du graphe.

Cette organisation montre qu’un déplacement peut être limité par des interruptions du réseau représenté, même lorsqu’un cheminement existe peut-être sur le terrain. Une faible longueur atteignable depuis un accès peut donc provenir d’un manque de connexion dans les données et ne constitue pas à elle seule une preuve d’inaccessibilité réelle.

##### 4.2.3.2. Données à vérifier et hypothèses du modèle

Plusieurs limites doivent être prises en compte dans l’interprétation des résultats. Tout d’abord, quatre accès prioritaires ne disposent pas d’un quai associé, ce qui empêche leur raccordement au réseau dans la simulation actuelle.

Par ailleurs, 148 tronçons présentent une largeur effective égale à zéro, pour une longueur totale d’environ 4,53 km. Il est nécessaire de vérifier si cette valeur correspond à une largeur réellement mesurée ou à une donnée manquante ou mal interprétée. Cette vérification est importante pour garantir la fiabilité des résultats concernant la non-conformité des tronçons.

Enfin, les vitesses de 6 et 3 km/h constituent des hypothèses de simulation. Les tronçons non conformes pris en compte dans les calculs ne sont pas nécessairement franchissables en situation réelle. Les effets temporaires des travaux ne sont pas intégrés à cette analyse.

#### 4.2.4. Valorisation cartographique et diffusion des résultats

Afin de faciliter la consultation des résultats, une carte interactive a été développée avec OpenLayers et publiée sur GitHub Pages. Elle permet de sélectionner un accès prioritaire et de consulter les cheminements atteignables sur le réseau PMR en 5, 10 et 15 minutes, avec leur classe de conformité et les motifs associés.

Une couche de cheminements issue d’OpenStreetMap (OSM) est également affichée dans le WebSIG, uniquement comme support cartographique complémentaire. Elle permet d’examiner les interruptions apparentes et les continuités potentielles du réseau PMR, afin de repérer les secteurs qui pourraient nécessiter des vérifications ou des relevés supplémentaires. La présence d’un cheminement dans OSM ne prouve toutefois ni sa connexion effective au réseau PMR ni son accessibilité en fauteuil roulant électrique.

Le WebSIG permet aussi l’export de cartes mises en page aux formats PNG et PDF, comprenant notamment un titre, une orientation, une échelle graphique, une légende et les sources. Les accès prioritaires sont symbolisés par un pictogramme de bus.

Carte interactive : [https://chafiiabdi.github.io/cartes_danalyse/simulation/](https://chafiiabdi.github.io/cartes_danalyse/simulation/)

Trois cartes statiques ont également été réalisées pour présenter les résultats de l’analyse. La première montre les cheminements atteignables en 5, 10 et 15 minutes depuis un accès prioritaire sélectionné sur le réseau PMR. La deuxième présente les tronçons classés comme conformes, non conformes ou inconnus selon les critères d’accessibilité retenus. La troisième illustre les cheminements théoriquement atteignables en 5, 10 et 15 minutes sur le réseau OpenStreetMap (OSM). Cette dernière est utilisée comme complément cartographique pour examiner les continuités potentielles du réseau PMR, sans garantir l’accessibilité réelle des cheminements représentés. Ces trois cartes permettent de présenter les résultats de manière synthétique dans le rapport.

[![Figure](images/edc_a3_fig08.png)](images/edc_a3_fig08.png)

Figure 4.2.4 : Cheminements atteignables en 5, 10 et 15 minutes depuis un accès prioritaire et classification des tronçons selon leur conformité sur le réseau PMR (CNIG).

[![Figure](images/edc_a3_fig09.png)](images/edc_a3_fig09.png)

Figure 4.2.4.1 : Cheminements théoriquement atteignables en 5, 10 et 15 minutes sur le réseau OpenStreetMap (OSM).

À terme, les résultats pourront être croisés avec les carreaux de population et la localisation des équipements publics afin de mieux identifier les secteurs à examiner ou à aménager en priorité.

### 4.3 Analyse de l'accessibilité par quartier

#### 4.3.1. Objectifs

Les analyses précédentes ont permis de construire un réseau de cheminements et un modèle de déplacement adapté aux personnes en fauteuil roulant électrique. Toutefois, les relevés de terrain ne couvrent qu’une partie de la voirie et ne suffisent pas, à eux seuls, à comparer l’accessibilité de l’ensemble des quartiers.

Cette partie prolonge l’analyse à l’échelle des huit îlots de conseil de quartier d’Anglet (A à H), en complétant les cheminements relevés par les données de voirie disponibles. Elle vise à comparer les conditions de déplacement, à identifier les secteurs les moins bien desservis et à localiser les zones dans lesquelles les améliorations pourraient bénéficier au plus grand nombre d’habitants.

#### 4.3.2. Méthodologie

L'analyse s'appuie sur le réseau de cheminements CNIG, prolongé par les voies de la BD TOPO afin de couvrir l'ensemble du territoire communal. Sur ces voies complémentaires, la pente est estimée à partir du MNT. En revanche, les caractéristiques non renseignées, notamment la largeur, le dévers et les obstacles, restent inconnues et ne permettent pas de conclure à leur conformité.

Les tronçons relevés sont classés en quatre catégories : conformes, non conformes, inconnus et bloquants. Cette dernière catégorie regroupe les contraintes jugées infranchissables dans le modèle, notamment les escaliers, les pentes supérieures à 12 %, les ressauts de plus de 4 cm et les passages de moins de 0,80 m.

Nous avons choisi de calculer les déplacements depuis les 12 590 adresses de la Base Adresse Nationale vers deux ensembles de destinations : les arrêts de transport déclarés accessibles et les 70 accès prioritaires. Les calculs utilisent pgRouting, avec une vitesse moyenne de 4 km/h et maximale de 6 km/h, intégrant les ralentissements liés au déplacement. Chaque adresse est raccordée au tronçon praticable le plus proche dans une limite de 50 m.

Trois hypothèses encadrent les résultats : une hypothèse prudente où seuls les tronçons conformes et inconnus sont parcourus, à une vitesse modérée de 4 km/h. L’autre de référence où tous les tronçons sont parcourus à 4 km/h, sauf ceux classés bloquants. Et l'hypothèse ”tout franchissable” dans laquelle seuls les escaliers sont exclus et la vitesse maximale de 6 km/h, puis réduite à 3 km/h sur les tronçons présentant des difficultés. Ces hypothèses, appliquées aux deux ensembles d'arrêts, permettent de mesurer la sensibilité des résultats aux contraintes de franchissement.

L'indicateur principal est la proportion d'adresses situées à 15 minutes ou moins d'une destination. Il est complété par les données démographiques de l'INSEE : carroyage de 200 m pour analyser la densité et données IRIS du recensement 2023 pour étudier la répartition par âge. Les bâtiments communaux sont également raccordés au réseau pour évaluer leur accessibilité depuis les arrêts.

[![Figure](images/edc_a3_fig10.png)](images/edc_a3_fig10.png)

Figure 4.3.2 : Schéma méthodologique et hypothèses de calcul

#### 4.3.3. Résultats : des conditions d’accessibilité contrastées selon les quartiers

##### 4.3.3.1 Une qualité des cheminements inégale

La comparaison entre les quartiers fait apparaître des différences importantes. Les îlots A et C présentent les proportions les plus élevées de cheminements conformes, avec environ 37 %. À l’inverse, les îlots F et B affichent des niveaux nettement plus faibles, respectivement de 8 % et 10 %. L’îlot B se distingue également par une proportion importante de tronçons comportant des tronçons bloquants (21 %). L’îlot E présente lui aussi une situation défavorable sur ce critère, avec 17 %. Enfin, les îlots G et H sont particulièrement concernés par les contraintes de pente, avec près de 20 % de leur réseau présentant une pente supérieure ou égale à 5 %.

Ces résultats montrent que les difficultés ne sont pas réparties uniformément sur le territoire. Elles relèvent à la fois de la qualité des aménagements et des contraintes topographiques propres à certains quartiers.

##### 4.3.3.2. Un accès aux arrêts de bus déclarés accessibles globalement satisfaisant

Dans le scénario de référence, 91,2 % des adresses situées dans le périmètre étudié se trouvent à moins de 15 minutes d’un arrêt de bus déclaré accessible. Cette proportion atteint 80,6 % pour un temps inférieur ou égal à 10 minutes et 42,6 % pour un temps inférieur ou égal à 5 minutes. À l’échelle de la commune, l’estimation indique que 92,2 % de la population se situe à moins de 15 minutes d’un arrêt déclaré accessible. Environ 3 380 habitants, dont 980 personnes âgées de 65 ans ou plus, se trouveraient au-delà de ce seuil.

Ces résultats traduisent une desserte théorique relativement importante, mais ne garantissent pas que les itinéraires soient entièrement praticables. La présence de tronçons non conformes ou d’obstacles peut en effet limiter les possibilités de déplacement.

##### 4.3.3.3. Une desserte plus limitée vers les points d’accès prioritaires

L’analyse a également été réalisée à partir des 70 points d’accès prioritaires identifiés sur le territoire. Ces lieux permettent d’évaluer l’accès à des destinations importantes au-delà des seuls arrêts de transport en commun. Les résultats montrent une couverture plus faible que celle observée pour les arrêts déclarés accessibles : 66 % des adresses étudiées se situent à moins de 15 minutes d’un point d’accès prioritaire.

Les écarts entre quartiers sont particulièrement marqués. Les îlots H et A présentent les niveaux de desserte les plus faibles, avec respectivement 36 % et 46 % des adresses accessibles en moins de 15 minutes. Les îlots C et G affichent également des niveaux inférieurs à ceux observés pour les arrêts déclarés accessibles. Cette différence souligne que la proximité d’un arrêt accessible ne garantit pas nécessairement un accès satisfaisant aux autres destinations du quotidien. Elle montre l’intérêt de prendre en compte plusieurs types de lieux pour évaluer l’accessibilité réelle des quartiers.

[![Figure](images/edc_a3_fig11.png)](images/edc_a3_fig11.png)

Figure 4.3.3.3: Croisement densité et desserte des carreaux à 15min

##### 4.3.3.4. Des secteurs de forte densité de population insuffisamment desservis

Le croisement des temps d’accès avec la densité de population permet de repérer les secteurs dans lesquels les difficultés de déplacement concernent potentiellement un nombre important d’habitants. L’analyse identifie 39 cellules présentant une densité de population élevée et une desserte insuffisante. Elles regroupent environ 5 819 habitants, soit près de 14 % de la population communale. Ces secteurs sont principalement localisés à l’ouest de l’îlot C, ainsi que dans plusieurs poches des îlots G et H et au nord de l’îlot E.

Cette approche permet de dépasser la seule lecture des distances et des temps de déplacement : elle met en évidence les secteurs où les difficultés d’accessibilité peuvent avoir les conséquences les plus importantes en raison du nombre d’habitants concernés.

##### 4.3.3.5. Un accès aux bâtiments municipaux encore contraint

L’analyse de l’accès aux bâtiments municipaux complète les résultats précédents. Parmi les 178 bâtiments recensés, 163 sont situés à moins de 15 minutes d’un arrêt de bus déclaré accessible, contre 136 à moins de 15 minutes d’un point d’accès prioritaire. Cependant, la proximité géographique ne garantit pas un itinéraire entièrement praticable. Parmi les 64 points d’accès prioritaires à moins de 200 m d’un bâtiment municipal, seuls 8 sont reliés par un cheminement entièrement conforme aux critères retenus.

Ces résultats montrent que l’accessibilité d’un équipement doit être évaluée à partir de l’ensemble de l’itinéraire et non uniquement à partir de sa proximité avec un arrêt ou un autre point de destination.

#### 4.3.4. Limites et perspectives

Cette analyse présente plusieurs limites. En dehors des zones ayant fait l’objet de relevés de terrain, certaines caractéristiques des cheminements, comme la largeur des trottoirs, les ressauts ou les obstacles, ne sont pas connues avec précision. Les résultats obtenus à partir du réseau complété doivent donc être interprétés comme une estimation des possibilités de déplacement. Par ailleurs, la population desservie est estimée à partir des adresses et des données de population, et non à partir de la localisation précise des personnes à mobilité réduite. De même, les arrêts sont considérés comme accessibles sur la base des informations disponibles, sans que leur accessibilité ait nécessairement été vérifiée sur le terrain. Les résultats invitent donc à poursuivre les relevés dans les secteurs identifiés comme prioritaires, notamment dans les îlots où les obstacles ou les contraintes de pente limitent la continuité des itinéraires. Ils devront également être rapprochés de l’analyse de l’accessibilité des arrêts de bus et des équipements publics.

#### 4.3.5. Synthèse comparative des huit îlots de quartier

La comparaison des huit îlots met en évidence plusieurs profils territoriaux.

- Les îlots A et C présentent une proportion relativement importante de cheminements conformes, mais leur desserte par les points d’accès prioritaires reste perfectible.
- Les îlots B et E sont notamment concernés par la présence d’obstacles bloquants et de passages étroits, qui peuvent interrompre la continuité des déplacements.
- L’îlot F présente une faible proportion de cheminements conformes, malgré une desserte théorique relativement favorable par les arrêts déclarés accessibles.
- Les îlots G et H sont davantage concernés par les contraintes topographiques, qui constituent un facteur important de limitation des déplacements. L’îlot H présente également une faible desserte par les points d’accès prioritaires. Ces profils montrent que les enjeux d’accessibilité diffèrent selon les quartiers. Certains secteurs sont principalement pénalisés par la qualité des aménagements, tandis que d’autres sont davantage concernés par la pente, la répartition des destinations ou la continuité du réseau. La carte de synthèse permet de croiser ces différents facteurs afin de localiser les secteurs les plus contraints et de faire ressortir les zones dans lesquelles des interventions pourraient être prioritaires.

[![Figure](images/edc_a3_fig13.png)](images/edc_a3_fig13.png)

### 4.4 Cartographies et indicateurs complémentaires

#### 4.4.1 Carte des arrêts prioritaires identifiés

##### 4.4.1.1 Création d’une boite à outil via script python sur QGIS

[![Figure](images/edc_a3_fig12.png)](images/edc_a3_fig12.png)

Script python en annexe 11 Visuellement dans QGIS :

[![Figure](images/edc_a3_fig14.png)](images/edc_a3_fig14.png)

Figure : 4.4.1.1. Outils visuel du script python dans QGIS

- donnée transport : [https://transport.data.gouv.fr/datasets/offre-transport-du-reseau-txik-txak](https://transport.data.gouv.fr/datasets/offre-transport-du-reseau-txik-txak)
- donnée lom : [https://anglet-opendatapaysbasque.opendatasoft.com/pages/opendata/?flg=fr-fr](https://anglet-opendatapaysbasque.opendatasoft.com/pages/opendata/?flg=fr-fr)

Nous avons créé un outil permettant de **prioriser les arrêts4 de transport en commun en fonction de leurs enjeux de demande et d’accessibilité**, dans le cadre d’une démarche liée à la mise en accessibilité du réseau.

L’outil analyse chaque arrêt individuellement à partir d’un **rayon de 200 mètres**. Il prend en compte la population située autour de l’arrêt, le nombre de lignes de transport qui le desservent, ainsi que différents éléments du réseau de cheminement piéton : **tronçons, nœuds, obstacles et distance entre l’arrêt et le cheminement accessible le plus proche**.

Une attention particulière est également portée à l’**accessibilité des arrêts pour les personnes à mobilité réduite (PMR)**. Pour cela, deux couches distinctes sont utilisées : une couche correspondant aux arrêts de transport en commun et une couche recensant les **arrêts accessibles aux PMR**. Une correspondance spatiale est recherchée entre ces deux couches afin d’identifier les arrêts pour lesquels un

4 **L.1112-1 :  Accessibilité :** [Légifrance](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000047293269?utm_source=chatgpt.com) **D.1112-9 :  Arrêts prioritaires:** [Légifrance](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000029712712?utm_source=chatgpt.com) [https://www.cerema.fr/fr/actualites/donnees-accessibilite-voirie-transports-decryptage-derniers](https://www.cerema.fr/fr/actualites/donnees-accessibilite-voirie-transports-decryptage-derniers) arrêt PMR est présent à proximité. Cette information permet de calculer un **déficit d’accessibilité PMR**, intégré au score d’accessibilité.

Pour chaque arrêt, deux scores principaux sont calculés. Le premier correspond au **score de demande**. Il repose principalement sur la population présente dans le rayon de 200 mètres, qui représente **70 % du score de demande**, et sur le nombre de lignes de transport desservant l’arrêt, qui représente **30 %**.

Le second correspond au **score d’accessibilité**. Il prend en compte plusieurs dimensions : la distance entre l’arrêt et le réseau de cheminement, la présence d’obstacles, le déficit en tronçons, le déficit en nœuds ainsi que le **déficit d’accessibilité PMR**. Dans le modèle actuel, ces critères sont pondérés afin de donner davantage d’importance à la distance et à l’accessibilité PMR, tout en conservant les autres caractéristiques du cheminement.

La distance entre l’arrêt et le réseau de cheminement est notamment analysée selon plusieurs seuils : **5 m, 10 m, 20 m, 30 m et 50 m**. Plus l’arrêt est éloigné du cheminement identifié, plus son déficit d’accessibilité est important. De la même manière, un arrêt ne disposant pas d’une correspondance avec un arrêt PMR est considéré comme présentant un **déficit d’accessibilité PMR** plus important.

Le score final ne repose pas sur une simple moyenne des deux dimensions. Il est calculé à partir de la **moyenne géométrique du score de demande et du score d’accessibilité**. Cette méthode permet de prendre en compte simultanément les deux dimensions : un arrêt doit présenter à la fois un enjeu de demande et un enjeu d’accessibilité pour obtenir un score final élevé. À partir du score final, les arrêts sont ensuite classés selon quatre niveaux de priorité :

- Très haute priorité : score ≥ 75
- Haute priorité : score de 55 à 74
- Priorité moyenne : score de 35 à 54
- Faible priorité : score &lt; 35

L’outil permet ainsi de **produire une carte synthétique des arrêts selon leur niveau de priorité**. Cette représentation permet de mettre en évidence les secteurs où se concentrent les principaux enjeux en matière de demande, d’accessibilité du cheminement et d’accessibilité PMR, et constitue ainsi une **aide à l’identification et à la hiérarchisation des interventions à envisager**.

##### 4.4.1.2 Carte des arrêts prioritaires

[![Figure](images/edc_a3_fig15.png)](images/edc_a3_fig15.png)

Figure 4.4.1.2 : Analyse des arrets prioritaires du réseau de transports de l’Anglet

## 5. Études prospectives

Pour garantir la pérennité de la base de données d'accessibilité exigée par la LOM, la mise à jour manuelle des données reste très longue. Cette cinquième partie explore des solutions innovantes et opérationnelles à travers deux axes :

### 5.1.  Étude de faisabilité de l'IA : Détection automatique des passages piétons et du mobilier urbain

Nous évaluons la faisabilité d'utiliser l'intelligence artificielle pour détecter les évolutions de la voirie (passages piétons, mobilier urbain). Conformément à la norme **ISO 19157**, nous mesurons rigoureusement la confiance (précision) et la complétude (rappel) des outils, en comparant **l'imagerie aérienne** (PCRS / orthophotographie 5 cm, avec le modèle YOLOv8n) et **la vue immersive** (photos de rue Panoramax).

### 5.2. Aménagement

Les anomalies détectées servent de base à une approche algorithmique capable d'identifier automatiquement les zones prioritaires et de simuler des aménagements adaptés pour combler les ruptures de parcours des Personnes à Mobilité Réduite (PMR).

### 5.1.  Étude de faisabilité de l'IA : Détection automatique des passages piétons et du mobilier urbain

#### 5.1.1 Objectifs et cadre d'évaluation (Norme ISO 19157)

L'objectif de cette étude est d'évaluer dans quelle mesure l'intelligence artificielle peut assister la collectivité dans le **contrôle qualité des livrables prestataires** et l'**actualisation des données d'accessibilité**. Il ne s'agit pas de remplacer l'expertise humaine, mais de disposer d'un outil d'audit automatisé capable de repérer les omissions, les erreurs de géométrie et les évolutions de la voirie.

Conformément à la norme **ISO 19157** sur la qualité des données géographiques, les performances des modèles ne sont pas évaluées sur la base des documentations constructeurs, mais mesurées expérimentalement à partir de deux métriques fondamentales :

𝑇𝑃

- **Le degré de confiance (Précision) :** 𝑃= 𝑇𝑃+𝐹𝑃 Mesure la proportion de vrais objets parmi l'ensemble des détections réalisées par l'IA (évalue l'absence de fausses alarmes ou erreurs de commission). 𝑇𝑃
- **La complétude (Rappel) :** 𝑅= 𝑇𝑃+𝐹𝑁 Mesure la proportion d'objets réels du terrain effectivement identifiés par le modèle (évalue l'absence d'omissions).

#### 5.1.2. Détection du mobilier urbain et des obstacles

Les essais réalisés sur le mobilier urbain confirment les limites d'une observation exclusivement aérienne. Sur les orthophotographies, SAM 3 présente une bonne précision lorsqu'il reconnaît un banc, mais son rappel reste limité, autour de 28 %. La faible taille des objets et leur occultation par la végétation ou les bâtiments expliquent une partie de ces omissions.

Les photographies de rue Panoramax apportent une information complémentaire sur leur forme et leur position. Les essais réalisés avec SAM 3 atteignent une précision de 71 % et un rappel de 57 % pour les bancs, contre respectivement 73 % et 63 % pour les stationnements vélo.

Lorsque plusieurs photographies présentent le même objet, sa position peut être estimée par triangulation. Les objets localisés présentent un écart médian d'environ 2,2 m par rapport aux données ouvertes. Cette précision permet d'orienter une vérification à l'échelle de la rue ou du tronçon, mais reste insuffisante pour mesurer précisément la largeur disponible sur un trottoir.

L'étude a également porté sur les obstacles verticaux relevés dans la base d'accessibilité. Parmi les 236 obstacles examinés, SAM 3 a permis d'en trianguler 111, avec un écart médian de 2,1 m par rapport aux positions livrées.

L'analyse approfondie des erreurs révèle que les performances dépendent fortement des prises de vue et de la qualité des références. Parmi 41 fausses alertes, 34 correspondent à de véritables objets présents dans les images, mais non attendus dans les données utilisées pour l'évaluation. À l'inverse, certaines omissions résultent d'objets masqués, situés hors du champ photographique ou absents des images disponibles à la date considérée.

Cette analyse a surtout permis d'identifier 12 obstacles dont la présence ou la nature nécessite une vérification sur le terrain. Il s'agit d'un résultat directement exploitable pour orienter les contrôles de la collectivité.

La détection d'un objet ne permet toutefois pas, à elle seule, de déterminer s'il constitue un obstacle à la circulation. Cette appréciation nécessite de connaître son implantation par rapport au cheminement, la largeur utile restante et les caractéristiques de l'aménagement.

[![Figure](images/edc_a3_fig16.png)](images/edc_a3_fig16.png)

Figure 5.1-3 : Obstacles verticaux sur les photographies 360° Panoramax : objets non détectés

#### 5.1.3 Benchmark des approches testées : Cheminement méthodologique vers YOLOv8n

Afin d'identifier la méthode la plus adaptée aux contraintes opérationnelles de la collectivité, nous avons exploré et évalué différentes familles d'outils d'Intelligence Artificielle et de traitement d'image, allant du Machine Learning classique aux réseaux de neurones profonds.

| Famille représentative | Outils | Principe | Préparation requise | Licence | Statut dans l’étude |
|---|---|---|---|---|---|
| Traitement d'image classique | GDAL, NumPy, SciPy | Règle explicite tirée de la forme : suite périodique de bandes claires pour un passage piéton | Aucune donnée d'apprentissage | Libre (MIT, BSD) | Mesuré sur passages piétons connus |
| Machine Learning Classique | Random Forest | Algorithme d'arbres de décision prenant des caractéristiques numériques en entrée (couleurs, textures) | Extraction manuelle préalable de caractéristiques | Libre (Scikit-Learn / BSD) | Évalué et écarté (inadapté à la localisation d'objets) |
| Modèle de fondation (Segmentation) | SAM 3 (Meta) / QGIS GeoAI | Modèle pré-entraîné délimitant les objets selon une invite textuelle ("bollard", "bench") | Aucune (Carte GPU recommandée) | Extension : MIT / Poids : Licence Meta | Mesuré & utilisé pour générer le jeu d'apprentissage |
| Saisie assistée | Geo-SAM (extension QGIS) | L'opérateur clique sur l'objet, l'outil en trace automatiquement le contour | Aucune | MIT | Non retenu (dépend de la prospection visuelle humaine) |
| Segmentation supervisée | U-Net (ResNet-50) | Réseau entraîné à reconnaître pixel par pixel les contours des passages piétons | Exemples annotés + GPU + Entraînement | MIT (segmentation- models) | Évalué en alternative lourde |
| Détection supervisée (Retenu) | YOLOv8n (Ultralytics) | Réseau profond entraîné à encadrer directement les objets par Bounding Box | Images annotées + GPU + Entraînement | AGPL-3.0 (Open Source) | Solution finale retenue et déployée sur le PCRS |

Tableau 5.1.3 : Synthèse des familles d'outils évaluées

**Le détail de chaque analyse est en annexe 6**

**L'analyse comparative de ces approches met en évidence les raisons de notre choix :**

1.**Pourquoi écarter Random Forest ?** Bien que performant pour de la classification tabulaire, Random Forest exige d'extraire manuellement des caractéristiques (couleurs, textures) au préalable et est incapable de localiser précisément un objet sous forme de boîte englobante (bounding box) sans une étape tierce de segmentation complexe. Il est donc mal adapté à la détection d'objets multiples dans une image haute résolution. 2.**Élimination du traitement classique et de la saisie assistée :** Le traitement d'image classique est trop rigide face à l'usure du marquage au sol. La saisie assistée (Geo-SAM) nécessite une intervention humaine continue, ce qui ne permet pas d'automatiser l'inventaire. 3.**Complémentarité avec SAM 3 : SAM 3** fonctionne sans ré-entraînement mais génère trop de fausses alarmes (ombres, hachures) en balayage massif. Il a donc été utilisé en amont comme **outil d'assistance** pour pré-annoter les candidats et constituer rapidement notre jeu d'apprentissage. 4.**Pourquoi YOLOv8n s'impose face aux autres modèles ?** 4.1.**Par rapport au U-Net :** YOLOv8n prédit directement des boîtes englobantes géoréférençables (x,y,w,h) de manière beaucoup plus rapide et fluide. 4.2.**Conformité Open Source :** Distribué sous licence **AGPL-3.0**, YOLOv8n garantit la transparence du code, l'absence de coût de licence et la réutilisabilité intégrale de la chaîne par d'autres collectivités.

#### 5.1.4. Préparation de YOLOv8n

La performance d’un modèle de détection dépend en grande partie de la qualité et de la représentativité des données utilisées pour son apprentissage. Pour cette expérimentation, les images doivent permettre au modèle d’apprendre à reconnaître les objets recherchés dans différentes situations.

La préparation des données, l’entraînement du modèle et l’exploitation des détections ont été organisés autour d’une chaîne de traitement développée en Python, composée de trois scripts complémentaires. **(annexe 9)**

[![Figure](images/edc_a3_fig17.png)](images/edc_a3_fig17.png)

Figure 5.1.4-1: Architecture de yolo

**Le premier script prépare le jeu de données d’apprentissage.** Il utilise le PCRS et un Shapefile contenant les géométries des objets à détecter. Après avoir vérifié la cohérence de leurs systèmes de coordonnées, le PCRS est découpé en tuiles de **640 × 640 pixels**. Les objets présents dans chaque tuile sont ensuite identifiés à partir du Shapefile et convertis en boîtes englobantes. Les coordonnées de ces boîtes sont normalisées et enregistrées dans des fichiers d’annotations au format YOLO, associés aux images correspondantes.

**Le deuxième script assure l’entraînement du modèle YOLOv8n.** Le jeu de données préparé est utilisé pour apprendre au modèle à reconnaître les deux catégories définies dans le projet : les passages piétons et le mobilier urbain. Le modèle initial utilisé est `yolov8n.pt`. L’entraînement est réalisé sur **100 époques**, avec une taille d’image de **640 pixels** et un batch de **8 images**. Le fichier de configuration précise notamment les chemins des données d’entraînement et de validation ainsi que les noms des classes. À l’issue de cette étape, les poids du meilleur modèle enregistré sont récupérés dans le fichier `best.pt`.

**Le troisième script permet d’appliquer le modèle entraîné au PCRS.** L’image est parcourue par tuiles afin de détecter les objets recherchés. Pour chaque détection, le script récupère la classe, le score de confiance et les coordonnées de la boîte englobante. Le seuil de confiance est fixé à **0,40**. Les coordonnées des détections sont ensuite replacées dans le référentiel du PCRS, puis converties en coordonnées géographiques à partir des informations de géoréférencement du raster. Enfin, les résultats sont regroupés et exportés au format GeoPackage pour être visualisés et exploités dans un système d’information géographique.

Cette organisation permet de distinguer les étapes de préparation des données, d’apprentissage et de détection. Elle facilite également la compréhension et la reproduction de la chaîne de traitement.

La qualité des annotations reste essentielle : des boîtes englobantes imprécises ou des catégories mal définies peuvent nuire à l’apprentissage. De même, la cohérence entre le PCRS, les géométries de référence et les coordonnées utilisées lors de l’export doit être vérifiée pour garantir la bonne localisation des objets détectés.

Les paramètres d’entraînement et de détection sont conservés afin de documenter l’expérimentation et de faciliter sa reproduction.

[![Figure](images/edc_a3_fig18.png)](images/edc_a3_fig18.png)

Figure 5.1.4-2: Résultats de l’expérimentation YOLOv8n Les résultats de l’entraînement permettent d’apprécier la capacité du modèle à retrouver les objets annotés dans les données utilisées pour l’évaluation. Plusieurs indicateurs sont disponibles pour examiner ses performances.

- **Précision :** proportion des détections qui correspondent effectivement à un objet recherché.
- **Rappel :** proportion des objets de référence retrouvés par le modèle.
- **mAP@50 :** moyenne de la précision moyenne calculée avec un seuil d’intersection sur union (IoU) de 0,50.
- **mAP@50-95 :** moyenne des précisions moyennes calculées sur plusieurs seuils d’IoU, de 0,50 à 0,95. Cet indicateur est plus exigeant sur la qualité de la localisation.

D’après les résultats enregistrés à la dernière époque de l’expérimentation, les valeurs obtenues sont les suivantes :

| Indicateur | Précision | Rappel | mAP@50 | mAP@50-95 |
|---|---|---|---|---|
| Résultat | 1,00 | 0,918 | 0,95 | 0,855 |

Tableau 5.1.5 : Synthèse des résultats de détection

Ces valeurs indiquent de bons résultats sur les données d’évaluation utilisées pendant l’entraînement. La précision de 1,00 signifie que, pour l’évaluation correspondante, les détections produites étaient correctes selon les critères appliqués. Le rappel d’environ 0,918 indique qu’une partie des objets de référence n’a pas été détectée. Les valeurs de mAP témoignent également d’une bonne capacité de détection et de localisation sur ces données.

[![Figure](images/edc_a3_fig19.png)](images/edc_a3_fig19.png)

Figure 5.1.4-3 : Exemple de détection **Ces résultats ne doivent cependant pas être interprétés comme une garantie de performance sur l’ensemble du territoire.** Les indicateurs issus de l’entraînement et de la validation ne remplacent pas une évaluation indépendante sur des images qui n’ont pas servi à entraîner ou à sélectionner le modèle. Une vérification sur un jeu de test distinct est nécessaire pour estimer plus solidement la capacité de généralisation.

Il est également important d’examiner les erreurs visuellement : objets manqués, détections incorrectes, marquages usés, ombres, occultations et situations présentant des caractéristiques différentes de celles des données d’apprentissage.

#### 5.1.5. Exploitation des détections dans un système d’information géographique

L’objectif opérationnel ne se limite pas à détecter les objets dans les images. Les résultats doivent pouvoir être utilisés dans un système d’information géographique afin de faciliter le contrôle qualité et la mise à jour des données d’accessibilité.

YOLOv8n fournit les positions des objets détectés dans le repère de l’image, sous la forme de boîtes englobantes. Pour convertir ces positions en coordonnées géographiques, il faut disposer des informations de géoréférencement des images et appliquer la transformation appropriée.

Lorsque les images sont correctement géoréférencées et que les transformations ont été vérifiées, les détections peuvent être exportées dans un format géographique, par exemple un GeoPackage, pour être examinées dans un logiciel SIG.

Cette étape permet notamment de :

- localiser les objets détectés ;
- comparer les détections aux objets déjà présents dans les bases de données ;
- repérer des objets potentiellement manquants ou des divergences de localisation ;
- faciliter la vérification des résultats par les agents ;
- préparer, après contrôle, une éventuelle mise à jour des données d’accessibilité.

Les détections automatiques doivent toutefois être considérées comme des propositions à vérifier. Une différence entre une détection et une base existante peut correspondre à une omission, mais aussi à une erreur du modèle, à une différence de date entre les sources ou à un changement réel de la voirie.

#### 5.1.6. Limites et perspectives

L’expérimentation montre l’intérêt potentiel de l’intelligence artificielle pour assister la collectivité dans le contrôle de ses données géographiques. Les différentes approches étudiées présentent toutefois des avantages et des limites qui dépendent du type d’objet recherché, de la qualité des images et du niveau d’automatisation souhaité.

YOLOv8n constitue une solution adaptée à l’expérimentation de la détection d’objets, mais ses résultats restent dépendants de la qualité des annotations et de la diversité des données d’apprentissage. Les objets partiellement masqués, les marquages dégradés, les ombres et les différences d’apparence entre les secteurs peuvent limiter ses performances.

Plusieurs pistes d’amélioration peuvent être envisagées :

- enrichir le jeu d’apprentissage avec des exemples représentatifs de différentes conditions de terrain ;
- réaliser une évaluation indépendante sur des images non utilisées pendant l’entraînement ;
- analyser séparément les erreurs pour chaque catégorie d’objet ;
- ajuster les paramètres de détection en fonction des besoins opérationnels ;
- vérifier les détections sur le terrain ou à l’aide de sources de référence ;
- améliorer la chaîne de géoréférencement et l’intégration des résultats dans le SIG ;
- mettre en place un processus de validation humaine avant toute modification des bases de données officielles.

En conclusion, l’intelligence artificielle peut constituer un **outil d’aide au contrôle qualité et à l’actualisation des données d’accessibilité**. Dans cette étude, YOLOv8n a été retenue pour expérimenter la détection automatique des objets recherchés et faciliter leur exploitation géographique. Son utilisation doit s’inscrire dans une démarche de contrôle associant évaluation quantitative, vérification visuelle et validation humaine.

### 5.2 Aménagements

Cette partie présente la démarche mise en place pour identifier les zones susceptibles de nécessiter des aménagements en faveur des personnes à mobilité réduite (PMR), proposer des solutions adaptées et simuler leur intégration au réseau existant. L’objectif est d’automatiser une partie de l’analyse géographique afin de faciliter la détection des discontinuités du réseau piéton accessible et d’évaluer différents scénarios d’aménagement sur le territoire d’Anglet (notre territoire test).

La méthode repose sur l’utilisation de données géographiques stockées dans une base de données PostGIS, d’un script Python et d’une automatisation par le Planificateur de tâches de Windows. Le traitement permet de préparer les résultats cartographiques, notamment des cartes statiques et une carte interactive au format HTML, afin de faciliter la visualisation et l’analyse des aménagements envisagés.

#### 5.2.1 Algorithme pour identifier les zones à aménager et proposer les équipements

d’accès

L’algorithme a pour objectif de repérer les tronçons de voirie qui pourraient être aménagés afin d’améliorer la continuité du réseau accessible aux PMR. Il s’appuie sur la comparaison entre le réseau de référence existant et les tronçons correspondant aux projets d’aménagement.

Deux tables principales sont utilisées :

- `geo_standards.v_troncon_pgrouting` : elle représente le réseau existant servant de référence pour analyser la continuité et les possibilités de raccordement.
- `amenagement_test_mm.osm_troncon_anglet_2154` : elle contient les tronçons candidats correspondant aux secteurs ou aux projets d’aménagement étudiés.

L’algorithme exploite les informations géométriques de ces deux sources pour identifier les tronçons candidats proches du réseau existant, les éventuelles ruptures de continuité et les possibilités de raccordement. Des fonctions spatiales de PostGIS, telles que `ST_Distance`, `ST_DWithin` et `ST_ClosestPoint`, peuvent être utilisées pour mesurer les distances, rechercher les éléments proches et déterminer les points de raccordement potentiels.

À partir de ces analyses, des propositions d’aménagement peuvent être formulées selon les caractéristiques des zones détectées. Par exemple, lorsqu’un tronçon est proche du réseau existant sans y être raccordé, un raccordement accessible peut être envisagé. En présence d’un passage piéton ou d’un franchissement à améliorer, des solutions telles que l’abaissement des bordures ou l’adaptation du cheminement peuvent être étudiées. Les obstacles éventuels sur les cheminements et les accès aux arrêts de transport en commun peuvent également être pris en compte, à condition que les données disponibles permettent de les identifier.

Ces propositions constituent des pistes d’intervention à étudier. La proximité géographique entre deux tronçons ne garantit pas, à elle seule, qu’un raccordement soit réellement praticable pour une personne à mobilité réduite. Une vérification complémentaire sur le terrain reste donc nécessaire, notamment concernant les pentes, les largeurs, les revêtements, les bordures et les obstacles.

Pour faciliter l’exécution régulière du traitement, celui-ci est organisé autour de trois éléments : un script Python, un fichier batch (`.bat`) et le Planificateur de tâches de Windows. Le script Python, nommé `script_amenagement_auto.py (en annexe 9)`, contient la logique de traitement spatial et de génération des résultats. Le fichier batch sert de lanceur : il se place dans le répertoire du projet et exécute le script avec l’interpréteur Python approprié. Enfin, le Planificateur de tâches permet de programmer le lancement du fichier batch à une date, une heure ou une fréquence déterminée.

Le fonctionnement général est présenté dans le schéma ci-dessous :

[![Figure](images/edc_a3_fig20.png)](images/edc_a3_fig20.png)

Ce fonctionnement permet de limiter les manipulations manuelles et de rendre le traitement reproductible. Les chemins vers le projet et l’interpréteur Python doivent être adaptés à l’environnement réel. La programmation automatique ne garantit pas, à elle seule, la validité des résultats : il est nécessaire de vérifier les connexions à la base de données, les droits d’accès et la bonne exécution du script.

#### 5.2.2 Simulations d’aménagements

Une fois les zones candidates identifiées, l’étape suivante consiste à simuler différents scénarios afin de comparer leurs effets potentiels sur la continuité du réseau accessible. L’objectif est de visualiser les améliorations possibles et d’aider à prioriser les interventions.

Les simulations peuvent s’appuyer sur plusieurs configurations :

- **Scénario 0** : Réseau existant : sert de référence pour représenter la situation initiale et repérer les éventuelles discontinuités.
- **Scénario 1** : Raccordements ponctuels : étudie l’ajout de connexions entre les tronçons candidats et le réseau existant lorsque la proximité géographique le permet.
- **Scénario 2** : Extension du réseau : examine l’intégration de nouveaux tronçons afin d’améliorer la continuité des cheminements.
- **Scénario 3** : Aménagements ciblés : permet de sélectionner certaines zones prioritaires et de visualiser les interventions envisagées sur ces secteurs.

Ces scénarios constituent une base de comparaison. Leur mise en œuvre effective dépend des traitements réellement intégrés dans le script et de la disponibilité des données nécessaires.

La comparaison des scénarios peut porter sur plusieurs indicateurs : le nombre de tronçons candidats retenus, la longueur totale des aménagements envisagés, le nombre de raccordements potentiels et le nombre de discontinuités détectées avant et après simulation. Si le réseau est correctement structuré en graphe et que les coûts de déplacement adaptés aux PMR sont renseignés, des analyses complémentaires peuvent aussi être réalisées avec pgRouting pour étudier la connectivité et les itinéraires possibles.

Le script `script_amenagement_auto.py` a également pour objectif de générer automatiquement les supports cartographiques permettant d’examiner les résultats. Les cartes statiques offrent une vue synthétique des secteurs étudiés et des aménagements envisagés. La carte interactive au format HTML permet, selon les fonctionnalités implémentées, de naviguer sur le territoire, de zoomer sur les zones concernées, d’afficher ou de masquer des couches et de consulter les informations associées aux éléments cartographiques.

Ces supports facilitent la comparaison entre le réseau de référence et les propositions d’aménagement. Ils peuvent être utilisés pour repérer les secteurs à approfondir, présenter les résultats et préparer une priorisation des interventions. Ils ne remplacent toutefois ni une validation technique ni une vérification sur le terrain : un raccordement représenté sur une carte peut rester impraticable en raison d’une pente trop importante, d’un trottoir insuffisamment large, d’un revêtement inadapté ou d’un obstacle non renseigné dans les données.

En conclusion, l’association de PostGIS, de Python, d’un fichier batch et du Planificateur de tâches de Windows permet de mettre en place une démarche reproductible d’analyse et de simulation des aménagements en faveur de l’accessibilité PMR à Anglet, mais également transposable à d’autres villes comme celle de Losse-en-Gelaisse. La détection des zones candidates, la comparaison de différents scénarios et la production de cartes statiques et interactives constituent des outils d’aide à la décision pour repérer les améliorations potentielles du réseau. Toutefois, les résultats obtenus restent des propositions d’aménagement qui nécessitent une analyse complémentaire et une validation sur le terrain.

**Le schéma ci-dessous synthétise cette démarche**, en présentant les différentes étapes du traitement des données, depuis les sources géographiques stockées dans PostGIS jusqu’à la production des résultats cartographiques et des supports d’aide à la décision.

[![Figure](images/edc_a3_fig21.png)](images/edc_a3_fig21.png)

Figure 5.2.2 : Schéma synthétique des étapes pour automatiser les aménagements

## 6. Diffusion et solution web cartographique

La diffusion prolonge le travail d'intégration, de contrôle et d'analyse des données d'accessibilité. Dans sa seconde étape, le cahier des charges demande de proposer un portail open data conforme aux pratiques standards, avec une diffusion au format NeTEx accessibilité, et un SIG web en mode extranet doté d'un calcul d'itinéraires. Pour chacune de ces deux solutions, il attend une comparaison des options possibles, une préconisation argumentée et la démonstration du respect de la réglementation et de la qualité des données diffusées. Pour vérifier la faisabilité de nos propositions, nous les avons installées sur une infrastructure de démonstration reproductible, avec les logiciels du portail geOrchestra de la direction SIG.

### 6.1 Portail open data, catalogue et NeTEx accessibilité

Le cadre réglementaire fixe une partie des choix. Le gestionnaire de voirie collecte les données d'accessibilité au standard CNIG (code de la voirie routière, article L. 141-13). L'arrêté du 28 mai 2024 impose de les échanger au profil NeTEx accessibilité France et de les ouvrir sur le Point d'accès national (transport.data.gouv.fr), institué par le règlement délégué (UE) 2017/1926. Le code des relations entre le public et l'administration impose l'ouverture des données d'intérêt public sous une licence fixée par décret, et la directive INSPIRE des métadonnées et des services de recherche, de visualisation et de téléchargement.

Le dépôt NeTEx étant imposé, le choix porte sur l'ouverture des autres jeux. Nous avons comparé trois familles de catalogues : GeoNetwork, libre, qui gère nativement les fiches ISO 19139, le profil INSPIRE et le service de recherche CSW moissonné par data.gouv.fr et la Géoplateforme ; CKAN ou uData, libres mais centrés sur DCAT, le CSW n'étant disponible que par extension ; Opendatasoft, portail actuel de la Ville, propriétaire et dépourvu de ces deux fonctions. Nous préconisons de faire de geOrchestra la source de la diffusion : GeoServer publie les services, GeoNetwork les fiches, data.gouv.fr et la Géoplateforme moissonnent le catalogue, et Opendatasoft reste la vitrine grand public des fichiers (figure 6.1-1). Cette architecture nous paraît la plus adaptée au contexte de la collectivité : elle réutilise des composants déjà en place, met la diffusion à jour sans manipulation de fichiers et sert l'open data comme l'extranet sur la même infrastructure, sans logiciel supplémentaire à maintenir.

[![Figure](images/edc_a3_fig22.png)](images/edc_a3_fig22.png)

Figure 6.1-1 : Architecture de diffusion préconisée : une base, trois canaux (catalogue, services, Point d'accès national) et deux publics (open data, extranet).

Pour garantir la traçabilité des données publiées, la base n'est jamais exposée directement. Tout ce qui en sort passe par une vue d'un schéma de diffusion, décrite par une ligne d'une table de catalogue : titre, public, licence, généalogie, services et réserves. Ces vues appliquent quatre règles : aucune photographie du relevé, aucune anomalie de contrôle, une valeur non relevée publiée comme inconnue et jamais comme conforme, une licence qui suit celle des sources. Le catalogue comprend douze jeux, dont neuf destinés à l'open data et trois réservés à l'extranet à la demande de la Ville (tableau 6.1-1). Parmi les jeux ouverts envisagés, deux sont aujourd'hui publiables ; les autres attendent la levée des réserves issues du contrôle qualité de la partie 3. Leur présence dans le catalogue ne vaut donc pas autorisation de diffusion : la décision revient à la Ville.

| Jeu | Objets | Public | Licence | Statut |
|---|---|---|---|---|
| Cheminements piétons classés pour le fauteuil roulant (relevé, liaison BD TOPO, connecteurs) | 7 073 (1 184 + 5 464 + 425) | open data | Licence Ouverte 2.0 | à valider |
| Nœuds des cheminements | 1 147 | open data | Licence Ouverte 2.0 | à valider |
| Obstacles relevés | 892 | open data | Licence Ouverte 2.0 | publiable |
| Places de stationnement réservées | 102 | open data | Licence Ouverte 2.0 | publiable |
| Arrêts : accessibilité et offre du jour type | 278 | open data | ODbL 1.0 | à valider |
| Indicateurs par îlot de quartier, par IRIS et par carreau de 200 m (trois jeux) | 9 (8 îlots et la zone hors îlots), 15 et 519 | open data | Licence Ouverte 2.0 | à valider |
| Cheminements au format NeTEx accessibilité | 1 184 | open data | Licence Ouverte 2.0 | à valider |
| Carreaux prioritaires, accès aux arrêts prioritaires, chantiers (trois jeux) | 39, 70 et 15 | extranet | usage interne | restreint |

Tableau 6.1-1:  Jeux du catalogue de diffusion et effectifs dans pmr_base

Les fiches de métadonnées ne sont pas saisies à la main : un outil produit une fiche ISO 19139 par jeu depuis la base, avec l'emprise et les effectifs calculés sur la vue, la généalogie des sources et le rapport qualité ISO 19157 de la dernière exécution des contrôles. Les métadonnées ne peuvent ainsi pas diverger des jeux réellement diffusés. Les fiches sont valides contre le schéma XSD ISO 19139 ; leur conformité INSPIRE est déclarée « non évaluée », les données suivant le standard CNIG et le profil NeTEx plutôt que le schéma INSPIRE « Réseaux de transport ». Sur la démonstration, quatre conteneurs Docker (PostgreSQL 18 avec PostGIS et pgRouting, GeoServer 2.28, Elasticsearch, GeoNetwork 4.4.12) et des scripts rejouables publient couches, styles et fiches. Interrogés sans authentification, le catalogue et GeoServer ne montrent que les jeux ouverts, et les services livrent les mêmes effectifs que les fiches.

| Canal | Public | Protocole et format | Outil |
|---|---|---|---|
| Catalogue | tous | CSW 2.0.2 ; fiches ISO 19139 | GeoNetwork, moissonné par data.gouv.fr et la Géoplateforme |
| Visualisation | tous ; agents (extranet) | WMS 1.3.0 ; styles SLD | GeoServer |
| Téléchargement | réutilisateurs, applications | WFS 2.0 (GML, GeoJSON) ; OGC API Features | GeoServer |
| Fichiers | réutilisateurs | GeoPackage, GeoJSON, CSV au modèle CNIG | portail de la Ville, data.gouv.fr |
| Point d'accès | calculateurs | NeTEx accessibilité France v2.4 | transport.data.gouv.fr |

national d'itinéraires

Tableau 6.1-2 : Canaux, protocoles et formats de la diffusion

La conversion en NeTEx est écrite dans deux vues SQL, l'outil d'export ne faisant que les sérialiser. Chaque tronçon relevé devient un SitePathLink avec sa géométrie, sa largeur, sa pente et son dévers, et son évaluation d'accessibilité reprend la classe de la partie 4. Le choix décisif est celui de la valeur « inconnu » : un tronçon dont une mesure manque est déclaré unknown, jamais accessible, pour qu'aucun calculateur d'itinéraires n'envoie une personne en fauteuil sur un tronçon que personne n'a mesuré. Appliquée aux 1 184 tronçons relevés de la base de données, la conversion donne 277 tronçons accessibles (true), 658 accessibles avec difficulté (partial), 140 inaccessibles (false) et 109 inconnus (unknown). Ils sont reliés par 1 143 nœuds : l'export ne retient que les extrémités des tronçons relevés, ce qui écarte quatre des 1 147 nœuds du catalogue (un nœud vide, un nœud sans géométrie, relevés en partie 3, et deux entrées reliées à aucun tronçon relevé). 1 013 tronçons portent une largeur minimale et les 16 escaliers leur nombre de marches. Sur la démonstration, le fichier est valide contre les schémas XSD NeTEx 1.3.2 et toutes ses références entre objets sont résolues ; cette vérification ne remplace ni le validateur du Point d'accès national ni le dépôt, qui reviennent à la collectivité.

À chaque nouvelle livraison corrigée, la chaîne rejoue les contrôles et les analyses, puis régénère les fiches et le fichier NeTEx avec leur validation. Les responsables de l'application et de la donnée valident ensuite les jeux avant publication, comme l'a indiqué la Ville. GeoServer lisant directement les vues, il n'y a rien à republier.

### 6.2 SIG web extranet et calcul d'itinéraires accessibles

Le SIG web doit servir les agents et les élus pour l'analyse, et les associations pour des présentations, tout en réservant à un usage interne les secteurs prioritaires et les travaux, comme le souhaite la Ville. Il doit être entièrement libre, gérer des comptes et des rôles, calculer des itinéraires, montrer les travaux sur une période, être responsive et viser une note RGAA supérieure à 85 %. Le commanditaire demande de s'appuyer sur le portail geOrchestra existant, dans un budget de 60 k€ avec deux ans de maintenance. Un SIG web associe un serveur cartographique et un client ; nous avons comparé quatre combinaisons (tableau 6.2-1).

| Critère | A. geOrchestra seul (MapStore) | B. Lizmap (QGIS Server) | C. geOrchestra et application PMR dédiée | D. Service hébergé propriétaire |
|---|---|---|---|---|
| Logiciel libre | oui | oui | oui | non (exclu) |
| Réutilise l'existant | oui | non | oui | non |
| Itinéraire selon le profil | extension à développer | module peu paramétrable | oui | selon l'éditeur |
| Interface pour les associations | limitée | limitée | conçue pour | selon l'éditeur |
| Maîtrise de la conformité RGAA | faible | faible | forte | contractuelle |
| Maintenance | faible | moyenne (deuxième plateforme) | moyenne | abonnement |

Tableau 6.2-1 : Solutions de SIG web comparées

Pour éprouver cette solution, nous avons réalisé un prototype : une page HTML et JavaScript produite depuis la base, qui présente le réseau classé, l'itinéraire selon sept profils, les travaux sur une période choisie, dix cartes thématiques et deux modes de consultation (agents, présentation aux associations). Son panneau décrit chaque trajet en chiffres et en texte, y compris la part qui n'a pas été mesurée (figure 6.2-1). Une version publique, sans secteurs prioritaires ni travaux et sans appel à un service tiers, est consultable en ligne : [djimoyelmardo.github.io/dashbord_qualite_edc_acces/prototype](http://djimoyelmardo.github.io/dashbord_qualite_edc_acces/prototype) .

[![Figure](images/edc_a3_fig23.png)](images/edc_a3_fig23.png)

Figure 6.2-1:  Prototype de l'application PMR sur la démonstration : itinéraire en fauteuil roulant électrique entre deux arrêts.

Un itinéraire accessible n'est pas le plus court chemin, mais le moins pénible pour une personne donnée. Le calcul utilise le graphe du réseau classé et un profil de déplacement qui fixe, pour chaque tronçon et chaque sens, s'il est praticable et avec quel facteur de pénibilité : le fauteuil électrique évite les tronçons bloquants, le fauteuil manuel aussi les montées hors tolérance, la personne malvoyante les traversées sans bande d'éveil. Ces facteurs, rangés dans une table, sont à calibrer avec les associations. Le calcul est une fonction de la base appuyée sur l'algorithme de Dijkstra de pgRouting, que GeoServer publie en vue SQL paramétrée interrogée en WFS ; les paramètres sont filtrés par des expressions régulières. L'itinéraire tenant compte des travaux est réservé à l'extranet. Les essais ont interrogé le service publié comme le ferait l'application (tableau 6.2-2).

| Essai | Résultat |
|---|---|
| Les Vagues → Chambre d'Amour, fauteuil électrique | 11 tronçons, 295 m, 4,4 min ; identique au prototype |
| Même trajet, profil « prudent » | aucun itinéraire : le service le signale au lieu d'en inventer un |
| Trajet retour, fauteuil manuel | 6,0 km et 121 min : les montées hors tolérance sont évitées |
| Paramètre de profil malveillant (injection SQL simulée) | rejeté par le filtre du paramètre |
| Itinéraire avec travaux, sans authentification | refusé ; calculé pour un agent |

Temps de réponse 0,03 à 0,11 s

Tableau 6.2-2: Essais du service d'itinéraires sur la démonstration

Ces essais démontrent le fonctionnement du calcul d'itinéraires et des temps de réponse compatibles avec un usage interactif. Le filtrage des paramètres et le contrôle des accès ont été vérifiés sur les scénarios testés ; une validation de sécurité plus complète (requêtes paramétrées de bout en bout, droits minimaux en base, tests d'intrusion) restera nécessaire avant la mise en production. La principale limite tient aux données : hors de la zone de collecte de 200 m autour des arrêts prioritaires, l'itinéraire emprunte le réseau de liaison, dont seule la pente est connue. L'application doit l'annoncer et ne jamais présenter un tel parcours comme garanti accessible.

### 6.3 Accessibilité numérique, conformité et qualité des données diffusées

L'application relève de l'article 47 de la loi du 11 février 2005 et du RGAA 4.1.2. Son taux de conformité ne peut être établi que par un audit, prévu au chiffrage ; le prototype a été conçu en vue de cet audit (alternative textuelle à la carte, formulaires étiquetés, lien d'évitement, focus visible, mise en page adaptée au téléphone). Ce qui se mesure sans audit l'a été : contrastes au seuil dans les deux thèmes, aucune violation relevée par le contrôle automatique axe-core sur ordinateur et sur téléphone, navigation au clavier dans l'ordre de lecture. Restent un gris « inconnu » plus contrasté que son 3,0:1 actuel, une taille de texte qui suive le réglage du navigateur et des essais avec les associations.

Sur le plan réglementaire, la diffusion remplit les obligations INSPIRE de métadonnées et de services en réseau, sans revendiquer une conformité de schéma non vérifiée. Les jeux issus du relevé, de l'IGN, de l'INSEE et de la Base adresse nationale sont publiés sous Licence Ouverte 2.0 ; le jeu des arrêts, dérivé des données du réseau de transport, sous ODbL. OpenStreetMap n'a servi qu'au contrôle : construit sur la BD TOPO, le réseau de liaison reste publiable sous Licence Ouverte.

La protection des données personnelles appelle une vigilance particulière. Les photographies du relevé et les contacts des chantiers ne sont jamais publiés, et les comptes de l'extranet sont à inscrire au registre des traitements de la collectivité. Surtout, les recherches d'itinéraires selon un profil de mobilité peuvent révéler ou permettre d'inférer des informations sensibles sur les besoins de déplacement et, selon le contexte, sur la santé des personnes. Or le journal d'accès du serveur conserve par défaut l'adresse IP du visiteur avec le départ, l'arrivée et le profil demandés. Selon le principe de minimisation, ce journal devra être réglé sur l'infrastructure de la Ville pour ne plus conserver ces paramètres, et le réglage vérifié à la recette.

La qualité des données diffusées est vérifiée à chaque publication par la même chaîne : les 118 contrôles ISO 19157 de la partie 3, des vues sans photographie ni anomalie, la validation XSD des fiches et du fichier NeTEx, la relecture humaine des réserves et la mise à jour du rapport qualité de chaque fiche.

La gouvernance répartit les rôles : la Ville, propriétaire des données, décide des publications et dépose le NeTEx ; la direction SIG administre geOrchestra et rejoue la chaîne ; le Syndicat des mobilités gère les données de transport ; les associations calibrent les profils et signalent les changements. Le futur marché devra prévoir la cession des droits, le dépôt du code source et les modalités de maintenance.

En définitive, le catalogue, les services cartographiques, l'export NeTEx et le service d'itinéraires sont réalisés et vérifiés sur une démonstration reproductible, et l'application dédiée existe à l'état de prototype. La solution préconisée repose sur des logiciels libres déjà en place et sur des standards ouverts, ce qui limite le coût et la dépendance à un éditeur. Sa mise en production suppose quatre étapes : lever les réserves du contrôle qualité avant d'ouvrir les jeux, installer la chaîne sur l'infrastructure de la Ville, faire valider les exports par les outils nationaux, puis conduire l'audit RGAA et le réglage des journaux avec les associations et le délégué à la protection des données.

## 7. Conclusion et recommandations

Conduite dans le cadre d'une mission de prestation pour la collectivité de Losse-en-Gelaisse, cette étude poursuivait deux objectifs : analyser les conditions d'accessibilité en fauteuil roulant électrique et proposer une méthode fiable pour contrôler, exploiter et diffuser les données géographiques. À partir des données CNIG d'Anglet, territoire d'expérimentation, nous avons développé une démarche associant contrôle qualité, analyses spatiales et outils reproductibles d'aide à la décision.

La fiabilité des données a constitué un préalable essentiel. Les 118 contrôles conçus selon la norme ISO 19157, complétés par des vérifications à partir du MNT et des orthophotographies, révèlent une livraison encore partielle. Le relevé compte 18,26 km de cheminements et se limite aux 200 m qui entourent les 70 accès prioritaires, soit 13 % de la commune ; même dans cette zone, il ne couvre que 15,8 km des 57,8 km de voirie.

Les analyses mettent en évidence un constat majeur : l'accessibilité dépend moins des seuls arrêts de transport que de la continuité des cheminements permettant de les rejoindre. Un cinquième seulement du linéaire relevé est conforme, le dévers constituant la principale difficulté. Si 92,2 % des habitants rejoignent un arrêt déclaré accessible en 15 minutes, cette proportion descend à 70,1 % pour les accès prioritaires, laissant 12 947 habitants au-delà de ce seuil. Les résultats restent sensibles aux hypothèses de franchissement, mais les inégalités territoriales persistent. Les îlots H, A, C et G figurent parmi les moins bien desservis, tandis que 39 carreaux prioritaires regroupent 5 819 habitants. Par ailleurs, seuls huit des 64 accès prioritaires proches d'un bâtiment communal disposent d'une liaison entièrement conforme.

Les expérimentations en intelligence artificielle montrent un potentiel pour détecter les passages piétons et certains obstacles, mais une fiabilité encore insuffisante pour automatiser les mises à jour sans validation humaine. En parallèle, nous avons préfiguré la diffusion à travers geOrchestra, un catalogue de métadonnées, un export NeTEx et un prototype WebSIG proposant des itinéraires adaptés aux profils de mobilité. La mise en production et les validations complémentaires relèveront de l'activité A4.

Trois priorités se dégagent : étendre les relevés dans les quartiers les moins bien desservis, cibler les aménagements sur les obstacles et les liaisons vers les équipements publics, et associer les personnes à mobilité réduite à la validation des solutions proposées.

Au-delà du diagnostic, nous proposons à la collectivité une chaîne de traitement reproductible, fondée sur des standards ouverts et transposable à d'autres territoires. Cette étude montre ainsi que la pertinence d'une analyse géomatique repose autant sur la qualité des données et la transparence des hypothèses que sur sa capacité à éclairer les décisions d'aménagement.

## Annexe technique : Sources, structure et traitements des données

### A.1.  Intégration et harmonisation des données d'accessibilité

L'intégration des données d'accessibilité PMR et des travaux constitue une étape importante dans la construction de la base PostgreSQL/PostGIS. Ces deux jeux de données permettent de représenter les cheminements piétons et d'identifier les éventuelles restrictions liées aux chantiers.

Les données provenant de sources différentes, plusieurs traitements ont été nécessaires pour harmoniser leur structure, leurs attributs et leurs systèmes de coordonnées, tout en respectant les relations définies dans le modèle conceptuel de données (MCD).

**Intégration et harmonisation des données d'accessibilité CNIG**

Les données d'accessibilité de la ville d'Anglet ont été intégrées dans le schéma `geo_standards` de PostgreSQL/PostGIS. Elles sont organisées selon le standard CNIG d'accessibilité, qui définit les principaux objets et leurs caractéristiques.

Les données concernent notamment les tronçons et les nœuds de cheminement, les quais, les obstacles, les informations de circulation, les traversées et les rampes.

Un travail d'harmonisation a été réalisé afin d'adapter les données importées à la structure du modèle CNIG et de faciliter leur exploitation. Il a notamment consisté à examiner les noms et les types des attributs, à conserver les identifiants nécessaires aux relations entre les objets et à vérifier la cohérence des géométries.

Une attention particulière a été portée à la couche des obstacles. Dans les données ouvertes initialement récupérées, tous les obstacles étaient représentés par des géométries linéaires, y compris pour des éléments de moins de 3 m de longueur. Afin de disposer d'une représentation adaptée aux besoins du projet, une couche complémentaire d'obstacles, transmise directement par la Ville d'Anglet, a été utilisée.

Les relations entre les objets du réseau PMR ont également été prises en compte. Les tronçons sont reliés aux nœuds de départ et d'arrivée, tandis que les quais sont associés aux tronçons correspondants à partir de l'identifiant `troncon_id_netex`.

Cette organisation permet de disposer d'un réseau de cheminements structuré, destiné notamment aux analyses d'accessibilité et aux calculs d'itinéraires et d'isochrones.

**Intégration et harmonisation des données de travaux**

Les données des chantiers ont été intégrées dans le schéma travaux de PostgreSQL/PostGIS. Conformément au MCD, elles sont organisées en quatre tables : `chantier, statut, type_tx` et `moa`, afin de faciliter leur gestion et leur mise à jour.

L'harmonisation a principalement concerné les systèmes de coordonnées et les formats des dates. Les emprises des chantiers, enregistrées en EPSG:2154, disposent d'une colonne geom_3943, calculée automatiquement avec `ST_Transform()`, permettant leur croisement avec le réseau PMR en EPSG:3943.

**Intégration des données de transport au format GTFS**

Les données de transport collectif ont été intégrées afin de relier les arrêts du réseau de bus aux données d’accessibilité PMR et de permettre, par la suite, des analyses autour des points d’arrêt.

L’intégration repose sur le format GTFS (General Transit Feed Specification), qui regroupe dans plusieurs fichiers texte les principales informations du réseau de transport, notamment les arrêts, les lignes, les courses et les horaires. Dans le cadre de ce projet, l’outil GTFS Go a été utilisé pour importer une partie des données GTFS, en particulier les données géographiques. En complément, QGIS a également été mobilisé pour importer les fichiers au format .txt, puis les charger dans PostgreSQL/PostGIS.

Une fois importées, ces données ont été organisées dans le schéma dédié au transport. Les relations internes au format GTFS ont été conservées à partir des identifiants standards du modèle, notamment `route_id,` `trip_id et stop_id`. Cette structuration permet de relier les lignes aux courses, les courses aux horaires, puis les horaires aux arrêts.

L’intégration des données GTFS ne se limite pas au simple chargement des fichiers. Un travail de préparation a également été nécessaire pour permettre leur exploitation dans la base d’accessibilité. Les arrêts de transport ont d’abord été identifiés dans la table `stops`, puis mis en relation avec la couche des accès prioritaires (transmise directement par la Ville d’Anglet) et les quais du réseau piéton accessible. Cette étape constitue le point de départ du lien entre les données de transport et les données d’accessibilité PMR.

[![Figure](images/edc_a3_fig24.png)](images/edc_a3_fig24.png)

Lorsque les identifiants des arrêts restent stables, les correspondances déjà validées avec les quais et les accès prioritaires peuvent être conservées. En revanche, lorsque certains identifiants changent ou disparaissent, une vérification complémentaire est nécessaire afin de maintenir la cohérence entre les données de transport et les données d’accessibilité.

Par ailleurs, une logique de mise à jour plus dynamique a été envisagée pour rapprocher la base d’un fonctionnement en temps réel. Le principe général repose sur la récupération périodique des données de transport publiées par le producteur, leur intégration automatique dans la base, puis l’actualisation des tables ou vues utilisées pour l’exploitation. Ainsi, même si la base principale repose sur des données GTFS de type statique, son actualisation régulière permet de mieux suivre les évolutions du réseau de transport.

Cette intégration constitue une étape essentielle du projet, car elle permet de connecter les arrêts de transport collectif au réseau piéton accessible et prépare les traitements ultérieurs de mise en relation entre arrêts, quais et cheminements PMR.

[![Figure](images/edc_a3_fig25.png)](images/edc_a3_fig25.png)

### A.2.  Actualisation des données

L'actualisation des données constitue une étape importante pour maintenir la base PostgreSQL/PostGIS cohérente avec les évolutions du territoire et du réseau de transport. Les procédures de mise à jour varient selon les jeux de données et leur fréquence d'évolution.

**Actualisation du réseau d'accessibilité PMR**

Les données du schéma `geo_standard` sont mises à jour lorsqu'une modification physique du réseau est constatée ou lorsque de nouvelles données viennent compléter les cheminements existants. Ces modifications peuvent concerner les tronçons, les nœuds, les obstacles, les équipements ou leurs caractéristiques d'accessibilité.

Les nouvelles informations sont intégrées en conservant autant que possible les identifiants existants et les relations du modèle CNIG. Toute modification pouvant influencer les déplacements nécessite également une actualisation du réseau utilisé pour les calculs d'itinéraires et d'isochrones.

**Actualisation des données de travaux**

Les données relatives aux travaux sont actualisées lorsqu'un nouveau chantier est créé, lorsqu'un chantier existant évolue ou lorsqu'il se termine. Une [requête spatiale](https://github.com/chafiiabdi/analyse_iso15min_FRPMR/blob/main/impact_chantier.sql) PostGIS permet d'identifier automatiquement les tronçons et les nœuds du réseau PMR situés dans l'emprise des chantiers, principalement à l'aide de la fonction `ST_Intersects().`

Les éléments identifiés sont ensuite associés aux chantiers dans la table `travaux.impact_chantier`. Cette association permet de renseigner manuellement les caractéristiques de l'impact, notamment l'état de circulation du tronçon ou du nœud (passage ouvert, passage rétréci, passage fermé ou inconnu) et la largeur utile restante lorsque celle-ci est nécessaire. Les croisements spatiaux constituent une présélection : les impacts effectifs doivent être confirmés avant leur prise en compte dans les analyses.

[![Figure](images/edc_a3_fig26.png)](images/edc_a3_fig26.png)

**Actualisation des données de transport GTFS**

Les données de transport font l'objet d'une procédure d'actualisation automatisée. Les nouveaux fichiers GTFS sont récupérés depuis leur source, comparés aux versions précédentes, puis préparés avant leur intégration dans les tables de production. Cette méthode permet de prendre en compte les modifications des arrêts, des lignes, des courses et des horaires théoriques.

Une attention particulière est portée aux identifiants stop_id afin de préserver les correspondances déjà validées entre les arrêts GTFS, les accès prioritaires et les quais PMR. Les correspondances devenues incertaines doivent être vérifiées manuellement avant leur modification.

En complément, le dispositif GTFS-RT permet de récupérer des informations plus récentes sur les passages et les éventuelles perturbations du réseau. Leur exploitation dépend de la disponibilité et de la fraîcheur des flux transmis par le producteur.

**Actualisation des données carroyées** Les données carroyées de population sont actualisées lorsqu'un nouveau millésime est publié par l'INSEE. Le nouveau jeu de données est intégré dans la base, puis comparé à la version précédente afin de prendre en compte les évolutions des indicateurs et, le cas échéant, de la structure des carreaux.

La conservation du millésime et des identifiants des carreaux permet de distinguer les différentes versions et de préserver la traçabilité des données utilisées dans les analyses.

Ainsi, les procédures d'actualisation combinent des traitements automatisés, des croisements spatiaux et des interventions manuelles. Cette organisation permet de maintenir les données exploitables tout en préservant les relations établies entre les différents schémas de la base.

### A.3.  Méthodologie détaillé de l’analyse par quartier

Cette annexe détaille la méthode résumée en 4.3.2 : le réseau parcouru, le classement des tronçons, les calculs, le rattachement des adresses et des équipements, puis les paramètres retenus.

#### A.3.1 Réseau parcouru

Le réseau joint trois ensembles. Les 1 184 tronçons du relevé (18,3 km) portent les mesures de la collecte. Les 5 464 tronçons de voirie de la BD TOPO (415,0 km) prolongent le relevé dans toute la commune ; seule leur pente y est connue, calculée sur le MNT LiDAR HD, ponts, tunnels et leurs abords exclus. 425 tronçons de raccordement (6,9 km) relient enfin les nœuds du relevé à la voirie la plus proche. Sans ce raccordement, le relevé forme des secteurs isolés : un fauteuil serait arrêté à la limite de la collecte, et le calcul décrirait l'étendue du relevé plutôt que l'accessibilité des quartiers.

#### A.3.2 Classement des tronçons

Chaque tronçon reçoit l'une de quatre classes, selon les seuils de l'arrêté du 15 janvier 2007 relatif à l'accessibilité de la voirie. Chaque règle porte un code, ce qui permet d'expliquer pourquoi un tronçon est classé comme il l'est. Un tronçon peut relever de plusieurs règles ; il prend la classe la plus sévère, dans l'ordre bloquant, non conforme, inconnu, conforme. Les règles « à vérifier » signalent un cas douteux sans changer la classe. Le tableau A.3-1 donne, pour chaque règle, le nombre de tronçons du relevé qu'elle concerne, le nombre de ceux qu'elle classe effectivement (les autres relèvent déjà d'une règle plus sévère) et le nombre de tronçons de liaison concernés.

Tableau A.3-1 – Règles de classement des tronçons

| Code | Classe | Critère | Relevé : concernés | Relevé : classés ainsi | Liaison : concernés |
|---|---|---|---|---|---|
| B-ES C | Bloquant | Escalier | 16 | 16 | 9 |
| B-PE N | Bloquant | Pente au-delà de la dernière tolérance (12 %), sur le tronçon ou ponctuelle | 16 | 16 | 333 |
| B-RE S | Bloquant | Ressaut de plus de 4 cm (obstacle, ou nœud : sur la traversée si le nœud en est une extrémité, sur tous ses tronçons sinon) | 50 | 50 | 0 |
| B-AB A | Bloquant | Abaissé de trottoir d'une traversée hors tolérance | 22 | 22 | 0 |
| B-LA R | Bloquant | Largeur de cheminement mesurée inférieure à 0,80 m (une largeur de 0 relève de N-LAR) | 12 | 12 | 0 |
| B-OB S | Bloquant | Passage de moins de 0,80 m laissé par un objet permanent posé au sol ou en saillie (poteau, arbre, mobilier), 0 compris | 33 | 33 | 0 |
| N-PE N | Non conforme | Pente hors tolérances | 204 | 162 | 1 335 |
| N-DE V | Non conforme | Dévers de plus de 2 %, sur le tronçon ou ponctuel | 520 | 444 | 0 |
| N-RE S | Non conforme | Ressaut à bord arrondi, rupture de niveau, bordure de nœud | 162 | 99 | 0 |
| N-AB A | Non conforme | Abaissé de trottoir trop pentu ou trop étroit | 86 | 52 | 0 |
| N-LA R | Non conforme | Largeur de cheminement insuffisante ; 0 : pas d'espace piéton dédié, cheminement sur la chaussée | 72 | 43 | 0 |
| N-OB S | Non conforme | Passage réduit par un objet posé au sol ou en saillie | 175 | 129 | 0 |
| N-RE V | Non conforme | Revêtement meuble, glissant, secouant, absent ou dégradé | 138 | 112 | 0 |
| N-OB C | Non conforme | Passage laissé par un obstacle conjoncturel (voiture, végétation), 0 compris | 13 | 10 | 0 |
| I-PE N | Inconnu | Pente non renseignée, non validée (8888) ou quai | 88 | 65 | 85 |
| I-DE V | Inconnu | Dévers non renseigné, non validé (8888) ou quai | 88 | 65 | 0 |
| I-LAR | Inconnu | Largeur non renseignée ou non validée (8888) | 153 | 18 | 0 |
| I-RE S | Inconnu | Hauteur de ressaut non renseignée ou non validée (8888) | 4 | 0 | 0 |
| I-PP O | Inconnu | Pente ou dévers ponctuel non mesuré ou non validé (8888) | 19 | 3 | 0 |
| I-RE V | Inconnu | État du revêtement non renseigné | 55 | 35 | 0 |
| I-TRA | Inconnu | Traversée : largeur d'îlot utilisée comme indicateur | 210 | 37 | 0 |
| I-PAL | Inconnu | Pente de plus de 4 % : paliers de repos non vérifiés | 217 | 5 | 0 |
| I-PCT | Inconnu | Pente courte dans la tolérance : conditions non vérifiées | 13 | 5 | 0 |
| I-LIA | Inconnu | Voie de liaison BD TOPO : seule la pente est connue | 0 | 0 | 5 889 |
| V-LA R | À vérifier | Largeur entre 1,20 et 1,40 m sans mur relevé | 13 | — | 0 |
| V-L0 | À vérifier | Largeur de 0 relevée sur le tronçon ou sur un objet posé au sol (passage fermé ?) | 35 | — | 0 |
| V-PM N | À vérifier | Liaison : pente du MNT non recalculée, conservée si elle ne dépasse pas 40 % | 0 | — | 99 |

Le nombre de tronçons de liaison concernés par I-LIA (5 889) inclut les tronçons de raccordement.

Deux règles demandent une lecture attentive. Une largeur de 0 n'a pas le même sens selon l'objet qui la porte : sur un objet posé au sol ou en saillie, elle signifie un passage fermé, donc bloquant ; sur une pente ponctuelle ou une entrée charretière, qui se franchissent en roulant, elle ne rétrécit pas le passage ; sur un tronçon, elle signifie qu'il n'existe pas d'espace piéton dédié, et le tronçon est non conforme. Le ressaut d'un nœud ne s'applique à une traversée que si le nœud est à son extrémité, là où se trouve la bordure du trottoir.

#### A.3.3 Calculs et points de départ

Cinq calculs combinent le réseau parcouru et le traitement des tronçons non conformes (tableau A.3-2).

Tableau A.3-2 – Calculs de l'analyse par quartier

| Calcul | Réseau | Tronçons parcourus | Vitesse | Rôle |
|---|---|---|---|---|
| Relevé seul | Relevé | Conformes, non conformes, inconnus | 4 km/h | Mesurer ce que permet le seul relevé |
| Référence | Relevé et liaison BD TOPO | Conformes, non conformes, inconnus | 4 km/h | Résultat principal |
| Prudente | Relevé et liaison BD TOPO | Conformes et inconnus (un tronçon non conforme arrête le fauteuil) | 4 km/h | Borne basse |
| Tout franchissabl e | Relevé et liaison BD TOPO | Tous, sauf les escaliers | 6 km/h ; 3 km/h sur les tronçons non conformes ou | Borne haute (modèle de la partie 4.2) |
|  |  |  | bloquants |  |
| Chantiers | Relevé et liaison BD TOPO, sans les tronçons occupés par un chantier officiel le 17/11/2026 | Comme la référence | 4 km/h | Effet des travaux le jour type de l'offre |

Chaque calcul est mené pour deux jeux de points de départ. Le premier réunit les 125 quais déclarés accessibles en fauteuil dans l'offre du jour type, le mardi 17 novembre 2026 : 123 sont desservis ce jour-là, deux sont fermés par des travaux et retirés du calcul « Chantiers ». 115 se trouvent à moins de 50 m du réseau et servent de départ. Le second jeu réunit les 70 accès prioritaires désignés par le Syndicat des mobilités, tous rattachés au réseau.

#### A.3.4 Temps de parcours

Plutôt que de lancer un calcul par arrêt, tous les arrêts d'un jeu sont reliés à une source fictive commune, par une liaison égale à leur distance d'accès au réseau, comme s'ils émettaient tous en même temps. Un seul calcul de plus court chemin (fonction pgr_drivingDistance de pgRouting) donne alors, pour chaque nœud, le temps qui le sépare de l'arrêt le plus proche. Le calcul est mené en temps, jusqu'à 45 minutes, trois fois la durée étudiée, pour que les sensibilités à la vitesse se lisent sur le même graphe. Un tronçon peut n'être atteint qu'en partie, depuis l'une ou l'autre de ses extrémités : la portion atteinte est conservée.

#### A.3.5 Adresses et habitants

Les points de départ des trajets sont les 12 590 adresses d'Anglet de la Base Adresse Nationale. Chacune est rattachée au tronçon praticable le plus proche, à moins de 50 m : en hypothèse de référence, 12 298 le sont, les autres sont « non reliées ». Le temps d'une adresse est celui de cet accès, parcouru en ligne droite, ajouté au temps du réseau jusqu'à l'arrêt le plus proche.

Les habitants sont portés par les adresses, de deux façons selon la question posée. Pour la densité, la population de chaque carreau INSEE de 200 m est répartie à parts égales entre les adresses du carreau : 12 315 adresses se trouvent dans un carreau habité. Pour l'âge, la population du recensement de 2023 de chaque IRIS, 43 271 habitants au total, est répartie de la même façon entre les adresses de l'IRIS.

Cet indicateur a été préféré à une autre méthode courante, qui compte la population dans une bande tracée autour des tronçons atteints. Avec cette méthode, la part des habitants à 15 minutes d'un arrêt accessible dépend surtout de la largeur choisie pour la bande : elle vaut 31,7 % pour une bande de 10 m de part et d'autre des tronçons, 44,8 % pour 15 m, 66,1 % pour 25 m et 90,8 % pour 50 m, et 98,6 % si l'on compte tous les habitants des carreaux touchés. Mesurer le temps depuis chaque adresse évite cette convention.

#### A.3.6 Densité et desserte des carreaux

Chaque carreau habité est classé selon sa densité, en trois classes de même effectif calculées sur les carreaux de la commune : faible jusqu'à 850 habitants par km², moyenne de 875 à 2 500, forte à partir de 2 525. Dix-sept fragments de carreaux presque inhabités (8 habitants en tout) ne sont pas classés. La desserte d'un carreau est la part de ses adresses à 15 minutes ou moins : faible en dessous d'un tiers, moyenne d'un à deux tiers, bonne au-delà ; pour un carreau sans adresse, elle est mesurée par la part de son réseau atteinte. Un carreau est prioritaire s'il est à la fois de densité forte et de desserte faible.

#### A.3.7 Équipements publics

Les 178 bâtiments communaux de la Ville sont regroupés en cinq catégories : culture et tourisme (63), sport (45), scolaire et jeunesse (38), administratif (26), social et cultuel (6). Chacun est rattaché au réseau comme une adresse, par son point le plus proche d'un tronçon praticable, à moins de 50 m. Pour chaque accès prioritaire, la distance jusqu'au bâtiment communal le plus proche est mesurée à vol d'oiseau, puis par le réseau sur quatre graphes de plus en plus exigeants : tout le réseau, sans tronçon bloquant, sans tronçon non conforme ni bloquant, tronçons conformes seuls.

#### A.3.8 Paramètres

Tableau A.3-3 – Paramètres de calcul

| Paramètre | Valeur | Source ou justification |
|---|---|---|
| Pente | 5 % ; tolérances de 8 % sur 2 m et de 12 % sur 0,50 m ; bloquant au-delà de 12 % | Arrêté du 15/01/2007, art. 1er, 1° |
| Dévers | 2 % | Arrêté du 15/01/2007, art. 1er, 2° |
| Largeur de cheminement | 1,40 m, réduite à 1,20 m en l'absence de mur ou d'obstacle | Arrêté du 15/01/2007, art. 1er, 2° |
| Passage minimal en fauteuil | 0,80 m | Gabarit du fauteuil roulant |
| Ressaut | 2 cm ; 4 cm si le bord est chanfreiné | Arrêté du 15/01/2007, art. 1er, 3° |
| Vitesse de référence | 4 km/h | Vitesse moyenne sur un trajet, traversées et attentes comprises |
| Vitesses de sensibilité | 3 km/h (fauteuil manuel) et 6 km/h (allure du pas) | Hypothèses d'étude ; article R412-34 du code de la route pour 6 km/h |
| Durée étudiée | 15 min ; calcul mené jusqu'à 45 min | Cahier des charges ; choix technique |
| Rattachement au réseau | 50 m (adresses, équipements, arrêts) ; 30 m pour le relevé seul | Distance d'accès raisonnable |
| Zone de collecte | 200 m autour des 70 accès prioritaires | Cahier des charges (périmètre du relevé) |
| Valeurs conventionnelles | 9999 : dimension supérieure à 1,80 m ; 8888 : non validé, traité comme absent | Standard CNIG Accessibilité ; réponse de la Ville d'Anglet |

#### A.3.9 Mise en œuvre

L'ensemble des étapes est enchaîné dans un script SQL exécuté sur la base de l'étude, en une seule transaction, pour être rejoué sans erreur de saisie à chaque mise à jour des données. Les résultats sont enregistrés dans le schéma analyses : classe et règles de chaque tronçon, temps de chaque adresse et de chaque équipement, indicateurs par îlot, par IRIS et par carreau. Les figures de la partie 4.3 sont produites directement à partir de ces tables.

### A.4 Carte Isochrones

[![Figure](images/edc_a3_fig27.png)](images/edc_a3_fig27.png)

### A.5 Carte de densité de population

[![Figure](images/edc_a3_fig28.png)](images/edc_a3_fig28.png)

### A.6 Détail des analyse sur l’IA

#### A.6.1  Détection des passages piétons et identification des changements

**Reconnaissance des passages piétons sur orthophotographie** Les premières expérimentations ont porté sur la détection de passages piétons connus, à partir de vignettes extraites de l'orthophotographie 2025 d'Anglet. Deux méthodes ont été évaluées : un détecteur classique exploitant la répétition des bandes blanches et le modèle de segmentation pré-entraîné SAM 3.

Sur un jeu de test de 235 vignettes, le détecteur classique atteint une précision de 93 % et un rappel de 95 %. SAM 3 obtient respectivement 95 % et 99 %, sans entraînement préalable sur les images locales. Ces performances montrent que les passages piétons constituent des objets favorables à la reconnaissance automatisée lorsqu'une zone de recherche est déjà identifiée.

L'analyse des erreurs nuance cependant ces résultats. Certains passages sont partiellement masqués par des véhicules ou la végétation, tandis que d'autres présentent des écarts entre leur position réelle et les géométries de référence. Plusieurs détections considérées initialement comme erronées correspondent ainsi à des passages existants, mais absents du relevé.

Cette observation souligne une limite méthodologique : la qualité d'un modèle ne peut être évaluée indépendamment de celle des données servant de référence.

**Détection des changements entre 2022 et 2025** Les méthodes ont ensuite été appliquées aux deux millésimes d'orthophotographies afin d'identifier les passages apparus ou disparus.

Le détecteur classique a produit 22 alertes, dont 14 changements confirmés après examen des images. SAM 3 a également signalé 22 alertes, dont 16 confirmées, soit une précision de 73 % pour cette seconde méthode. Au total, les deux traitements ont permis d'identifier 17 changements distincts.

Les alertes non confirmées résultent principalement de différences entre les conditions d'acquisition : présence de feuillage, ombres portées, véhicules ou marquages temporairement masqués. La comparaison temporelle peut donc signaler un changement apparent alors que l'aménagement n'a pas réellement évolué.

En l'absence d'un inventaire exhaustif des passages piétons de 2022, le rappel de cette détection temporelle ne peut pas être établi avec certitude. Les résultats démontrent néanmoins l'intérêt d'une méthode automatisée pour présélectionner les secteurs à examiner lors d'une campagne de mise à jour.

[![Figure](images/edc_a3_fig29.png)](images/edc_a3_fig29.png)

Figure 5.1-1 — Détection de changement des passages piétons sur les orthophotographies d'Anglet

**Passage à l'échelle communale avec U-Net** La reconnaissance d'objets dont la position est connue ne suffit pas à démontrer la capacité d'un modèle à constituer un inventaire territorial. Une expérimentation complémentaire a donc été menée sur l'ensemble de la voirie d'Anglet.

Une première recherche, réalisée avec SAM 3 sur une zone de 8,79 km² autour des routes, a produit 2 075 candidats en 2 h 07. Leur confrontation aux traversées du relevé terrain et d'OpenStreetMap a permis d'en accepter automatiquement 972 à titre provisoire. Un contrôle par échantillonnage a confirmé que 99 candidats sur 100 correspondaient à de véritables passages, même si neuf contours nécessitaient une correction de la forme.

Après vérification et préparation des données, un ensemble de 1 340 passages et 252 contre-exemples a été constitué pour entraîner un modèle de segmentation U-Net à encodeur ResNet-50. La séparation spatiale des échantillons a permis de limiter les risques de proximité entre les données d'apprentissage et de test.

L'entraînement a duré 3 h 11. Sur les données de test indépendantes, le modèle atteint une précision de 0,91 et un rappel de 0,89 à l'échelle des pixels, avec un indice d'intersection sur union (IoU) de 0,82. À l'échelle des objets, ces valeurs atteignent respectivement 0,98 et 0,94 selon le critère de reconnaissance retenu.

Le modèle a ensuite été appliqué à l'orthophotographie 2025 de l'ensemble de la commune. En 40 minutes, traitement et mise en forme compris, il a produit un inventaire de 1 534 passages potentiels, dont 321 absents des deux sources de référence utilisées. Sur les 235 lignes de test du premier essai, que le modèle n'a jamais vues, l'inventaire atteint une précision et un rappel de 0,96, au niveau des méthodes guidées : le passage à l'échelle communale ne dégrade pas la détection. Il retrouve également 90,8 % des 1 206 traversées marquées d'OpenStreetMap de la zone balayée.

Le contrôle de 200 détections tirées au hasard, examinées sans connaître le score du modèle ni la référence, permet d'estimer à 91 % la précision de l'inventaire pour les passages situés sur la voirie publique. Cette précision atteint 98 % pour les passages déjà présents dans les références, mais seulement 64 % pour les nouvelles détections. Parmi les 321 nouveautés, environ 205 seraient ainsi de véritables passages de la voirie, estimation qui reste à confirmer individuellement.

Les erreurs concernent notamment des marquages similaires situés dans des parkings, sur des espaces privés ou dans l'enceinte aéroportuaire. Elles montrent que la reconnaissance visuelle d'un passage n'établit pas nécessairement son appartenance au réseau de voirie publique.

L'expérimentation démontre néanmoins qu'un inventaire communal peut être produit à partir d'un modèle entraîné sur des données locales, à condition d'un post-traitement qui désigne les vérifications nécessaires avant son exploitation opérationnelle. Le score attribué par le modèle n'aide pas à ce tri : toutes les détections ont un score compris entre 0,87 et 0,99, erreurs comprises.

#### A.6.2 Expérimentation complémentaire avec YOLOv8n

Une seconde approche a été développée à partir de YOLOv8n, modèle d'apprentissage profond spécialisé dans la détection d'objets. Contrairement à U-Net, qui produit une segmentation des pixels, YOLOv8n localise les objets au moyen de boîtes englobantes associées à une catégorie et à un score de confiance.

L'expérimentation repose sur une chaîne Python organisée en trois opérations : préparation des images et des annotations, entraînement du modèle, puis détection et géoréférencement des résultats. Les images PCRS sont découpées en tuiles de 640 × 640 pixels, tandis que les géométries de référence servent à construire les annotations nécessaires à l'apprentissage. Le modèle entraîné est ensuite appliqué aux images et les détections sont exportées en GeoPackage pour être exploitées dans un SIG.

Les travaux portent principalement sur les passages piétons et des objets urbains associés à l'accessibilité, notamment les places de stationnement PMR.

Sur les données de validation utilisées pendant l'entraînement, YOLOv8n atteint une précision de 1,00, un rappel de 0,918, une mAP@50 de 0,95 et une mAP@50-95 de 0,855. Ces valeurs témoignent de bonnes capacités de reconnaissance et de localisation dans le cadre du protocole retenu.

Les résultats révèlent toutefois des difficultés différentes selon les objets. Les passages piétons, caractérisés par des motifs relativement réguliers, sont plus facilement détectés que les places PMR, dont l'apparence est plus variable. Certaines confusions ont notamment été observées avec des surfaces bleues, telles que des piscines. Le découpage des images en tuiles peut également fragmenter les objets situés à leurs limites.

Le modèle reste un prototype expérimental. Une évaluation indépendante sur de nouveaux secteurs et une analyse détaillée par catégorie restent nécessaires pour apprécier sa capacité de généralisation.

YOLOv8n et U-Net répondent ainsi à des besoins complémentaires : le premier facilite la détection et la localisation d'objets par boîtes englobantes, tandis que le second fournit une délimitation plus détaillée des passages piétons. Leurs performances ne peuvent être directement hiérarchisées sans protocole commun.

#### A.6.3 Synthèse des résultats, limites et perspectives opérationnelles

Les expérimentations montrent que les possibilités d'utilisation de l'intelligence artificielle varient fortement selon les objets et les sources disponibles.

| Objet ou application | Méthode | Résultat essentiel | Portée opérationnelle |
|---|---|---|---|
| Passages piétons connus | SAM 3 | Précision 95 %, rappel 99 % | Reconnaissance fiable sur secteurs ciblés |
| Changements 2022–2025 | SAM 3 et traitement classique | 17 changements distincts identifiés | Alertes à vérifier |
| Inventaire communal | U-Net | 1 534 détections ; précision estimée 91 % ; rappel 0,96 sur les lignes de test | Inventaire assisté, validation des nouveautés |
| Détection sur PCRS | YOLOv8n | Précision 1,00 ; rappel 0,918 ; mAP@50 0,95 | Prototype SIG, généralisation à évaluer |
| Mobilier urbain | SAM 3 et Panoramax | Rappel 57 à 63 % pour bancs et stationnements vélo | Inventaire partiel assisté |
| Obstacles verticaux | SAM 3 et triangulation | 12 signalements nécessitant un contrôle terrain | Vérification ciblée des relevés |

Les résultats correspondent à des protocoles et jeux de données distincts ; ils ne constituent pas un classement des modèles.

Ces observations conduisent à privilégier une intégration progressive de l'IA dans le processus de mise à jour des données d'accessibilité.

La chaîne proposée repose sur une succession d'opérations : préparation des images, détection automatisée, localisation des objets, comparaison aux données existantes, vérification humaine et intégration des modifications validées dans PostgreSQL/PostGIS. Chaque signalement devra conserver sa source, sa date, son statut de vérification et, lorsque cela est possible, les éléments justifiant la décision.

Cette organisation prolongerait la démarche de contrôle qualité décrite dans la partie 3. Elle permettrait de distinguer les erreurs de détection, les omissions du relevé, les changements effectivement intervenus et les situations nécessitant un complément terrain.

Plusieurs limites conditionnent néanmoins son déploiement. Les différences de dates et de conditions d'acquisition influencent la reconnaissance des objets ; les référentiels utilisés pour l'évaluation peuvent être incomplets ; et la qualité du géoréférencement ne garantit pas une localisation suffisante pour mesurer les contraintes fines de circulation. Les défauts du sol, les petits ressauts et certaines caractéristiques de pente ou de dévers demeurent notamment hors de portée des méthodes visuelles évaluées.

Les améliorations prioritaires concernent la consolidation des jeux d'apprentissage, l'évaluation indépendante des modèles sur de nouveaux secteurs, la prise en compte de plusieurs photographies par objet et l'exclusion des espaces non pertinents lors de la recherche des passages piétons. Une attention particulière devra également être portée à la charge humaine de validation, qui constitue une composante essentielle du dispositif.

En définitive, les expérimentations démontrent l'intérêt de l'IA pour accélérer la recherche d'objets et orienter les opérations de contrôle, sans établir la faisabilité d'une mise à jour entièrement automatisée. Son apport le plus pertinent réside dans sa capacité à produire des alertes localisées et documentées, que les agents peuvent vérifier avant toute modification des données officielles. Cette complémentarité entre automatisation et expertise métier constitue la condition principale d'une utilisation fiable et reproductible à l'échelle de la collectivité.

### A.7 MCD

[![Figure](images/edc_a3_fig30.png)](images/edc_a3_fig30.png)

### A.8 Automatisation qualité pente et dévers :

**Quelques sorties intéressantes :**

**Points avec dévers MNT**

La couche produite contient **3 777 points** de calcul du dévers. Pour chaque point, les altitudes MNT de gauche et de droite sont rapprochées ; la valeur de dévers brute est l’écart d’altitude, en mètres, entre les deux points latéraux, distants de 1 m. Multipliée par 100, elle donne un dévers approximatif en pourcentage.

[![Figure](images/edc_a3_fig31.png)](images/edc_a3_fig31.png)

Figure: Sortie : points avec dévers MNT

**Tronçons avec dénivelés MNT**

La couche produite contient **1 184 tronçons**, avec l’altitude MNT du nœud de départ (`depart_mnt_1`), celle du nœud d’arrivée (`arrivee_mnt_1`) et le dénivelé calculé (`denivele_mnt`).

[![Figure](images/edc_a3_fig32.png)](images/edc_a3_fig32.png)

Figure: Sortie : tronçons avec dénivelés MNT

### A.9 Inventaire des scripts

Les traitements sont entièrement scriptés. Les scripts sont livrés dans le dossier  joint au rapport [`ACMM_EDC_A3_scripts`](https://drive.google.com/drive/folders/1cIVObOFkiSZvxINnxru69x1jUAl5VYSe?usp=drive_link), classés comme dans les tableaux A.13-1 à A.13-X. Chaque script porte un en-tête qui décrit son rôle, son mode d'exécution et l'historique de ses versions.

Tableau A.13-1 – Contrôle qualité et analyse par quartier (base de l'étude)

| Dossier de l'archive | Script | Rôle | Partie |
|---|---|---|---|
| 1_controle_qualite | qualite_iso19157_installation.sql | Installe le contrôle ISO 19157 dans le schéma qualite : catalogue des contrôles (une ligne par contrôle, avec ses requêtes), fonction qualite.executer_controles( ), tables d'exécution et de résultats, vues de synthèse et d'anomalies pour QGIS | 3.1 |
| 1_controle_qualite | qualite_iso19157_alignement_pmr_base.sql + aligner_controles_pmr_base.py | Aligne le catalogue sur la méthode de l'étude : réparation des contrôles touchés par l'évolution de la base, lecture des codes 9999 et 8888, contrôles ajoutés ; le lanceur copie la limite communale de référence puis exécute | 3.1, 3.3 |
| 1_controle_qualite | qualite_iso19157_rejeu_pmr_base_2026-10-2 8.sql | Met le catalogue à jour après le renommage de la table des tronçons, puis rejoue l'ensemble des contrôles | 3.3 |
| 1_controle_qualite | qualite_controles_bd_edc_pmr_base.sql + .py | Copie la livraison CNIG du 17/10/2025 dans le schéma livraison, en lecture seule, ajoute les 25 contrôles qui complètent le | 3.3, 3.4, A.12 |
|  |  | catalogue (118 contrôles) et lance l'exécution ; étape essai (tout simuler puis tout annuler) avant l'étape ecrire |  |
| 1_controle_qualite | tableau_bord_qualite_supabase.py + tableau_bord_qualite_supabase_modele.html | Produit, en lecture seule, le tableau de bord du contrôle qualité : page web autonome, lisible hors ligne, à partir de la dernière exécution | 3.4 |
| 2_analyse_quartiers_4_3 | 07_analyse_quartiers_pmr_base.py + .sql | Analyse par quartier : classement des tronçons selon l'arrêté du 15/01/2007, calculs pgRouting depuis les 12 590 adresses vers les arrêts accessibles et les accès prioritaires, trois hypothèses, indicateurs par îlot, IRIS et carreau, équipements communaux ; étapes entrees, essai, calcul, controle | 4.3, A.3 |
| 2_analyse_quartiers_4_3 | 07a_travaux_officiels_pmr_base.py | Complète le schéma travaux : chantiers officiels (piste cyclable du boulevard du BAB, alertes du réseau de bus), origine de chaque chantier (officiel ou simulé), tronçons impactés et quais fermés, pour le calcul avec chantiers ; étapes essai et ecrire | 4.3 |
| 2_analyse_quartiers_4_3 | fig_quartiers_pmr_base.py | Exporte les indicateurs de la 4.3 (adresses, carreaux, îlots, IRIS, équipements, en CSV) et les figures détaillées | 4.3 |
| 2_analyse_quartiers_4_3 | mises_en_page_4_3_qgis.py | Crée dans QGIS les mises en page « Adresses à plus de 15 min d'un accès prioritaire, par îlot » et « Densité et desserte des carreaux de 200 m » | 4.3 |
| 2_analyse_quartiers_4_3 | mise_en_page_4_3_synthese_qgis.py | Crée dans QGIS la carte de synthèse par îlot (profil dominant, desserte des accès prioritaires, carreaux prioritaires) et l'exporte à 300 dpi | 4.3.5 |
| resultats | tableau_bord_qualite_supabase.html | Tableau de bord de l'exécution n° 9 du 30/10/2026 : 118 contrôles, statut, anomalies par contrôle et par objet | 3.4 |

Tableau A.13-2 – Intelligence artificielle (orthophotographies et photos de rue de la Ville)

| Dossier de l'archive | Scripts | Rôle | Partie |
|---|---|---|---|
| 3_intelligence_artificielle | ia_01_echantillon.sql à ia_03_sam3.py | Passages piétons connus sur les orthophotographies 2022 et 2025 à 5 cm : échantillon de vérité terrain, vignettes, détection par un détecteur classique et par SAM 3, changements entre les deux millésimes | A.6.1 |
| 3_intelligence_artificielle | ia_04_mobilier_vignettes.py, ia_05_sam3_mobilier.py | Bancs publics de l'open data de la Ville sur l'orthophotographie 2025, détectés par SAM 3 | 5.1.2 |
| 3_intelligence_artificielle | ia_06 à ia_09 | Obstacles sur les photos de rue à 360° de la Ville (Panoramax) : couverture des tronçons relevés, vignettes, détection par SAM 3, test à l'aveugle d'un modèle multimodal | 5.1.2 |
| 3_intelligence_artificielle | ia_10 à ia_13 | Mobilier urbain sur les photos de rue : vignettes autour du mobilier de l'open data, détection par SAM 3 et triangulation, invites alternatives | 5.1.2 |
| 3_intelligence_artificielle | ia_14 à ia_17 | Obstacles verticaux positionnés par la Ville : vignettes, détection par SAM 3, planches d'erreurs classées par cause | 5.1.2 |
| 3_intelligence_artificielle | ia_18_ortho_voirie.py, ia_18b_ortho_commune.py, ia_19_unet_passages.py, regularisation_passages.py | Balayage de la voirie de toute la commune par un modèle U-Net de passages piétons, à partir de l'orthophotographie 2025 publiée par la Ville | A.6.1 |
| 3_intelligence_artificielle | ia_20_sam3_places_pmr.py | Places de stationnement réservées (pictogramme au sol) détectées par SAM 3 | 5.1.2 |
| 3_intelligence_artificielle | ia_21_planches_precision.py, ia_21b_bilan_precision.py | Échantillon de contrôle des détections, examiné à l'aveugle, et estimation de la précision | A.6.1 |
| 3_intelligence_artificielle | ia_22_sam3_candidats_anglet.py, ia_22b_projet_validation.py, ia_22c_bilan_validation.py | Candidats d'apprentissage propres à Anglet pré-détectés par SAM 3, projet QGIS de validation et bilan | A.6.1 |
| 3_intelligence_artificielle | ia_23_tuiles_anglet.py, ia_24_entrainer_anglet.py | Tuiles image et masque, puis entraînement du modèle U-Net d'Anglet (anglet_v1) | A.6.1 |

5.1, 3_intelligence_artificielle `fig_ia_*.py` Figures de la partie 5 et de l'annexe A.6 A.6

Tableau A.13-3 – Diffusion (infrastructure de démonstration)

| Dossier de l'archive | Script | Rôle | Partie |
|---|---|---|---|
| 4_diffusion | 11_diffusion.sql | Schéma diffusion : catalogue des jeux publiés, vues de publication, vues de conversion du standard CNIG vers NeTEx (profil accessibilité France) | 6.1 |
| 4_diffusion | export_netex_accessibilite.py | Sérialise les vues NeTEx en un fichier XML (nœuds en PathJunction, tronçons en SitePathLink) | 6.1 |
| 4_diffusion | metadonnees_iso19139.py | Produit une fiche de métadonnées ISO 19139 par jeu publié (emprise, nombre d'objets et généalogie calculés, jamais saisis) | 6.1 |
| 4_diffusion | prototype_web.py + prototype_web_modele.html + leaflet-1.9.4.css | Prototype de l'application web : réseau classé, itinéraires par profil, travaux | 6.2 |
| 4_diffusion | fig_architecture_diffusion.py | Figure de l'architecture de diffusion | 6 |
| 4_diffusion/d ocker | docker-compose.yml, .env.exemple, recharger_base.sh | Pile de démonstration : base PostgreSQL / PostGIS / pgRouting, GeoServer, GeoNetwork ; mots de passe à renseigner dans un fichier .env local, jamais livré | 6.1, 6.2 |
| 4_diffusion/d ocker | publier_geoserver.py, importer_geonetwork.py, filtre_publication.py, tester_itineraire.py | Publication des jeux dans GeoServer (WMS, WFS, itinéraires en vues paramétrées) et des fiches dans GeoNetwork, par leurs API ; filtre de ce qui n'est pas publié ; essais du service d'itinéraire | 6.1, 6.2 |

Ordre d'exécution. Contrôle qualité : installation, alignement, rejeu, puis qualite_controles_bd_edc_pmr_base.py (essai, puis écriture) et le tableau de bord. Analyse par quartier : 07a_travaux_officiels_pmr_base.py, puis 07_analyse_quartiers_pmr_base.py (entrées, essai, calcul, contrôle), puis les figures et les mises en page. Intelligence artificielle : dans l'ordre des numéros. Diffusion : démarrage de la pile Docker, 11_diffusion.sql, export NeTEx et fiches, publication dans GeoServer et GeoNetwork, prototype. Entrées. L'analyse par quartier lit dans la base de l'étude le réseau complet déjà construit (tables analyses.arete_bdtopo et analyses.sommet_bdtopo : relevé CNIG, voirie de liaison de la BD TOPO avec ses pentes LiDAR HD, connecteurs), les tables du standard CNIG, les accès prioritaires, les îlots, le carroyage INSEE et les travaux. Son étape entrees y copie les données que la base ne contenait pas : adresses de la Base Adresse Nationale, pentes corrigées du réseau de liaison, offre de bus du jour type et contours des IRIS. Les scripts d'intelligence artificielle lisent les orthophotographies et les photos de rue publiées par la Ville ; les modèles entraînés, les images et les vignettes ne sont pas livrés, en raison de leur volume. Les scripts de diffusion s'exécutent sur l'infrastructure de démonstration, qui reçoit une copie de la base.

Environnement. QGIS 3.44, PostgreSQL avec PostGIS et pgRouting ; Python avec PyTorch pour l'entraînement du modèle U-Net ; Docker pour la pile de diffusion. Les scripts lancés dans QGIS utilisent la connexion enregistrée sous le nom pmr_base ; ceux lancés hors de QGIS lisent les paramètres de connexion dans les variables d'environnement PostgreSQL. Toute écriture en base se fait en une seule transaction ; les étapes essai exécutent l'ensemble puis l'annulent, pour vérifier un traitement sans rien modifier.

#### A.9.1 Script YOLO :

| N° | Dossier | Nom fichier script | Partie rapport |
|---|---|---|---|
| 1 | 3_intelligence_artificielle/ YOLO | Script1.py | 5 |
| 2 | 3_intelligence_artificielle/ YOLO | Script2.py | 5 |
| 3 | 3_intelligence_artificielle/ YOLO | Script3.py | 5 |

Liens du tableau : <https://drive.google.com/file/d/18HRgMuoXjZ3Nm-vrneRSmNH-hmX6yAiS/view?usp=drive_link> · <https://drive.google.com/file/d/1giCmbXG2H7td8QKjVfRr8X-vKOyP6OmJ/view?usp=drive_link> · <https://drive.google.com/file/d/1-Uq6W75FuCT2Qh7JIH7pG0QNfeYFNsB0/view?usp=drive_link>

#### A.9.2 Script analyse des arrêts prioritaires  :

| N° | Dossier | Nom fichier script | Partie rapport |
|---|---|---|---|
| 1 | 2_analyse | prio_arret.py | 4 |

Liens du tableau : <https://drive.google.com/file/d/1mdO0UwpLRy1rAoVAEqFp1E0lE9HVgeKb/view?usp=drive_link>

#### A.9.3 Script aménagement  :

| N° | Dossier | Nom fichier script | Partie rapport |
|---|---|---|---|
| 1 | 3_amenagement | script_amenagemen t_auto.py | 5 |

Liens du tableau : <https://drive.google.com/file/d/15Z1uBk4puA9gxsuzxHbgIYS5o_zIHmZ4/view?usp=drive_link>

### A.10 Script python pour prioriser les arrêts

```python
from qgis.PyQt.QtCore import QVariant
from qgis.core import (
    QgsProcessing,
    QgsProcessingAlgorithm,
    QgsProcessingParameterFeatureSource,
    QgsProcessingParameterField,
    QgsProcessingParameterNumber,
    QgsProcessingParameterFeatureSink,
    QgsFeature,
    QgsFeatureSink,
    QgsField,
    QgsSpatialIndex,
    QgsCoordinateReferenceSystem,
    QgsCoordinateTransform,
    QgsGeometry,
    QgsWkbTypes
)
import math

class PriorisationArretsLOM(QgsProcessingAlgorithm):

    ARRETS = "ARRETS"
    CARROYAGE = "CARROYAGE"
    POP_FIELD = "POP_FIELD"
    ROUTES = "ROUTES"
    TRONCONS = "TRONCONS"
    NOEUDS = "NOEUDS"
    OBSTACLES = "OBSTACLES"

    RAYON_LOM = "RAYON_LOM"
    DIST_ROUTE = "DIST_ROUTE"

    SEUIL_TRES_HAUTE = "SEUIL_TRES_HAUTE"
    SEUIL_HAUTE = "SEUIL_HAUTE"
    SEUIL_MOYENNE = "SEUIL_MOYENNE"

    OUTPUT = "OUTPUT"

    def name(self):
        # nom interne utilisé par qgis
        return "priorisation_arrets_lom"

    def displayName(self):
        # nom affiché dans la boîte à outils
        return "Priorisation des arrêts : accessibilité LOM"

    def group(self):
        # groupe dans lequel l'outil apparaît
        return "Transport"

    def groupId(self):
        # identifiant du groupe
        return "transport"

    def createInstance(self):
        # crée une nouvelle instance de l'algorithme
        return PriorisationArretsLOM()

    def initAlgorithm(self, config=None):

        # couche contenant les arrêts
        self.addParameter(
            QgsProcessingParameterFeatureSource(
                self.ARRETS,
                "Arrêts de transport",
                [QgsProcessing.TypeVectorPoint]
            )
        )

        # carroyage contenant les données de population
        self.addParameter(
            QgsProcessingParameterFeatureSource(
                self.CARROYAGE,
                "Carroyage population",
                [QgsProcessing.TypeVectorPolygon]
            )
        )

        # champ du carroyage contenant la population
        self.addParameter(
            QgsProcessingParameterField(
                self.POP_FIELD,
                "Champ population",
                parentLayerParameterName=self.CARROYAGE,
                type=QgsProcessingParameterField.Numeric
            )
        )

        # couche des lignes de transport
        self.addParameter(
            QgsProcessingParameterFeatureSource(
                self.ROUTES,
                "Lignes de transport",
                [QgsProcessing.TypeVector]
            )
        )
        # couche des tronçons de cheminement
        self.addParameter(
            QgsProcessingParameterFeatureSource(
                self.TRONCONS,
                "Tronçons de cheminement LOM",
                [QgsProcessing.TypeVectorLine]
            )
        )
```

`# couche des n`œ`uds du réseau de cheminement`

```python
        self.addParameter(
            QgsProcessingParameterFeatureSource(
                self.NOEUDS,
```

`"N`œ`uds de cheminement LOM",`

```python
                [QgsProcessing.TypeVectorPoint]
            )
        )

        # couche des obstacles
        self.addParameter(
            QgsProcessingParameterFeatureSource(
                self.OBSTACLES,
                "Obstacles",
                [QgsProcessing.TypeVectorPoint]
            )
        )

        # distance autour de l'arrêt utilisée pour les analyses
        self.addParameter(
            QgsProcessingParameterNumber(
                self.RAYON_LOM,
                "Rayon d'analyse autour de l'arrêt (m)",
                type=QgsProcessingParameterNumber.Double,
                defaultValue=200,
                minValue=1
            )
        )

        # distance maximale entre un arrêt et une ligne
        self.addParameter(
            QgsProcessingParameterNumber(
                self.DIST_ROUTE,
                "Distance maximale pour compter une ligne (m)",
                type=QgsProcessingParameterNumber.Double,
                defaultValue=30,
                minValue=1
            )
        )

        # seuil à partir duquel la priorité est très haute
        self.addParameter(
            QgsProcessingParameterNumber(
                self.SEUIL_TRES_HAUTE,
                "Seuil priorité très haute",
                type=QgsProcessingParameterNumber.Double,
                defaultValue=75
            )
        )

        # seuil à partir duquel la priorité est haute
        self.addParameter(
            QgsProcessingParameterNumber(
                self.SEUIL_HAUTE,
                "Seuil priorité haute",
                type=QgsProcessingParameterNumber.Double,
                defaultValue=55
            )
        )

        # seuil à partir duquel la priorité est moyenne
        self.addParameter(
            QgsProcessingParameterNumber(
                self.SEUIL_MOYENNE,
                "Seuil priorité moyenne",
                type=QgsProcessingParameterNumber.Double,
                defaultValue=35
            )
        )

        # couche qui contiendra les résultats
        self.addParameter(
            QgsProcessingParameterFeatureSink(
                self.OUTPUT,
                "Arrêts priorisés"
            )
        )

    def transformer_geom(self, geom, transform):

        # vérifie que la géométrie existe
        if geom is None or geom.isEmpty():
            return None
        # crée une copie de la géométrie
        geom = QgsGeometry(geom)

        try:
            # transforme la géométrie dans le nouveau scr
            geom.transform(transform)
            return geom

        except Exception:
            # retourne rien si la transformation échoue
            return None

    def charger_couche_transformee(
        self,
        source,
        crs_calcul,
        context,
        feedback
    ):

        # aucune couche à traiter
        if source is None:
            return None, {}

        # scr de la couche d'origine
        crs_source = source.sourceCrs()

        # prépare la transformation vers le scr de calcul
        transform = QgsCoordinateTransform(
            crs_source,
            crs_calcul,
            context.transformContext()
        )

        # index spatial pour trouver rapidement
        # les objets proches d'un arrêt
        index = QgsSpatialIndex()

        # dictionnaire contenant les entités transformées
        features = {}

        for feat in source.getFeatures():

            # récupère la géométrie
            geom = feat.geometry()
            # ignore les géométries vides
            if geom is None or geom.isEmpty():
                continue

            # transforme la géométrie
            geom_transformee = self.transformer_geom(
                geom,
                transform
            )

            # ignore l'entité si la transformation échoue
            if geom_transformee is None:
                continue

            # crée une copie de l'entité
            f = QgsFeature(feat)

            # remplace sa géométrie par la géométrie transformée
            f.setGeometry(geom_transformee)

            # stocke l'entité
            features[f.id()] = f

            # ajoute l'entité à l'index spatial
            index.addFeature(f)

        feedback.pushInfo(
            f"{len(features)} entités transformées "
            f"de {crs_source.authid()} vers {crs_calcul.authid()}"
        )

        return index, features

    def normaliser(self, valeur, minimum, maximum):

        # si toutes les valeurs sont identiques,
        # on donne un score moyen de 50
        if maximum == minimum:
            return 50.0

        # transforme la valeur sur une échelle de 0 à 100
        return (
            (valeur - minimum)
            / (maximum - minimum)
        ) * 100.0
    def processAlgorithm(self, parameters, context, feedback):

        # etape 1 : choix du scr utilisé pour les calculs
        crs_calcul = QgsCoordinateReferenceSystem("EPSG:2154")

        feedback.pushInfo(
            "crs commun de calcul : epsg:2154 (rgf93 / lambert-93)"
        )

        feedback.pushInfo(
            "toutes les géométries seront transformées "
            "dans ce scr avant les calculs."
        )

        # etape 2 : récupération des couches

        source_arrets = self.parameterAsSource(
            parameters,
            self.ARRETS,
            context
        )

        source_carroyage = self.parameterAsSource(
            parameters,
            self.CARROYAGE,
            context
        )

        source_routes = self.parameterAsSource(
            parameters,
            self.ROUTES,
            context
        )

        source_troncons = self.parameterAsSource(
            parameters,
            self.TRONCONS,
            context
        )

        source_noeuds = self.parameterAsSource(
            parameters,
            self.NOEUDS,
            context
        )
        source_obstacles = self.parameterAsSource(
            parameters,
            self.OBSTACLES,
            context
        )

        # récupération du champ de population
        pop_field = self.parameterAsString(
            parameters,
            self.POP_FIELD,
            context
        )

        # récupération des paramètres numériques
        rayon = self.parameterAsDouble(
            parameters,
            self.RAYON_LOM,
            context
        )

        dist_route = self.parameterAsDouble(
            parameters,
            self.DIST_ROUTE,
            context
        )

        seuil_tres_haute = self.parameterAsDouble(
            parameters,
            self.SEUIL_TRES_HAUTE,
            context
        )

        seuil_haute = self.parameterAsDouble(
            parameters,
            self.SEUIL_HAUTE,
            context
        )

        seuil_moyenne = self.parameterAsDouble(
            parameters,
            self.SEUIL_MOYENNE,
            context
        )

        # etape 3 : transformation des couches
        # toutes les couches utilisées pour les calculs
        # passent dans le même scr

        feedback.pushInfo(
            "transformation des couches..."
        )

        index_carroyage, carroyage = \
            self.charger_couche_transformee(
                source_carroyage,
                crs_calcul,
                context,
                feedback
            )

        index_routes, routes = \
            self.charger_couche_transformee(
                source_routes,
                crs_calcul,
                context,
                feedback
            )

        index_troncons, troncons = \
            self.charger_couche_transformee(
                source_troncons,
                crs_calcul,
                context,
                feedback
            )

        index_noeuds, noeuds = \
            self.charger_couche_transformee(
                source_noeuds,
                crs_calcul,
                context,
                feedback
            )

        index_obstacles, obstacles = \
            self.charger_couche_transformee(
                source_obstacles,
                crs_calcul,
                context,
                feedback
            )
        # etape 4 : préparation de la transformation des arrêts

        crs_arrets = source_arrets.sourceCrs()

        transform_arrets = QgsCoordinateTransform(
            crs_arrets,
            crs_calcul,
            context.transformContext()
        )

        feedback.pushInfo(
            f"arrêts : {crs_arrets.authid()} -> "
            f"{crs_calcul.authid()}"
        )

        # liste qui contiendra les résultats de chaque arrêt
        resultats = []

        feedback.pushInfo(
            "calcul des indicateurs arrêt par arrêt..."
        )

        # etape 5 : analyse de chaque arrêt

        for numero, arret in enumerate(
            source_arrets.getFeatures(),
            start=1
        ):

            # permet d'arrêter le traitement si l'utilisateur
            # clique sur annuler
            if feedback.isCanceled():
                break

            # récupère la géométrie de l'arrêt
            geom_arret = arret.geometry()

            # ignore les arrêts sans géométrie
            if geom_arret is None or geom_arret.isEmpty():
                continue

            # transforme l'arrêt dans le scr de calcul
            geom_arret = self.transformer_geom(
                geom_arret,
                transform_arrets
            )

            if geom_arret is None:
                continue

            # crée la zone d'analyse autour de l'arrêt
            buffer = geom_arret.buffer(
                rayon,
                20
            )

            # etape 6 : calcul de la population

            population = 0.0
            nb_carrea = 0

            # recherche les carreaux pouvant intersecter
            # la zone d'analyse
            candidats = index_carroyage.intersects(
                buffer.boundingBox()
            )

            for fid in candidats:

                cellule = carroyage[fid]
                geom_cellule = cellule.geometry()

                if geom_cellule is None:
                    continue

                # vérifie que le carreau touche le buffer
                if not geom_cellule.intersects(buffer):
                    continue

                # calcule la partie du carreau située
                # dans la zone d'analyse
                intersection = geom_cellule.intersection(
                    buffer
                )

                if intersection.isEmpty():
                    continue

                # surface totale du carreau
                aire_cellule = geom_cellule.area()
                if aire_cellule <= 0:
                    continue

                # proportion du carreau présente dans le buffer
                proportion = (
                    intersection.area()
                    / aire_cellule
                )

                # récupère la population du carreau
                pop_cellule = cellule[pop_field]

                if pop_cellule is None:
                    continue

                try:
                    pop_cellule = float(pop_cellule)
                except:
                    continue

                # ajoute seulement la part de population
                # correspondant à la surface intersectée
                population += (
                    pop_cellule * proportion
                )

                nb_carrea += 1

            # etape 7 : comptage des lignes de transport

            nb_lignes = 0

            # recherche les lignes proches de l'arrêt
            candidats = index_routes.intersects(
                geom_arret.buffer(
                    dist_route,
                    12
                ).boundingBox()
            )

            for fid in candidats:

                route = routes[fid]
                geom_route = route.geometry()

                if geom_route is None:
                    continue

                # calcule la distance entre l'arrêt
                # et la ligne
                distance = geom_arret.distance(
                    geom_route
                )

                # compte la ligne si elle est assez proche
                if distance <= dist_route:
                    nb_lignes += 1

            # etape 8 : analyse des tronçons lom

            nb_troncons = 0
            distance_troncon = None

            # recherche les tronçons autour de l'arrêt
            candidats = index_troncons.intersects(
                buffer.boundingBox()
            )

            for fid in candidats:

                troncon = troncons[fid]
                geom_troncon = troncon.geometry()

                if geom_troncon is None:
                    continue

                # compte les tronçons présents dans le buffer
                if geom_troncon.intersects(buffer):
                    nb_troncons += 1

                # calcule la distance jusqu'au tronçon
                distance = geom_arret.distance(
                    geom_troncon
                )

                # garde uniquement la distance la plus courte
                if (
                    distance_troncon is None
                    or distance < distance_troncon
                ):
                    distance_troncon = distance
```

`# etape 9 : comptage des n`œ`uds`

```python
            nb_noeuds = 0

            candidats = index_noeuds.intersects(
                buffer.boundingBox()
            )

            for fid in candidats:

                noeud = noeuds[fid]
                geom_noeud = noeud.geometry()

                if geom_noeud is None:
                    continue
```

`# compte les n`œ`uds présents dans la zone`

```python
                if geom_noeud.intersects(buffer):
                    nb_noeuds += 1

            # etape 10 : comptage des obstacles

            nb_obstacles = 0

            candidats = index_obstacles.intersects(
                buffer.boundingBox()
            )

            for fid in candidats:

                obstacle = obstacles[fid]
                geom_obstacle = obstacle.geometry()

                if geom_obstacle is None:
                    continue

                # compte les obstacles présents dans la zone
                if geom_obstacle.intersects(buffer):
                    nb_obstacles += 1

            # etape 11 : stockage des résultats de l'arrêt

            resultats.append({
                "feature": arret,
                "population": population,
                "nb_carrea": nb_carrea,
                "nb_lignes": nb_lignes,
                "nb_troncons": nb_troncons,
                "nb_noeuds": nb_noeuds,
                "nb_obstacles": nb_obstacles,
                "distance_troncon": distance_troncon
            })

            # affiche les résultats des 10 premiers arrêts
            # pour vérifier rapidement le fonctionnement
            if numero <= 10:

                feedback.pushInfo(
                    f"arrêt {numero} | "
                    f"pop={population:.2f} | "
                    f"carreaux={nb_carrea} | "
                    f"lignes={nb_lignes} | "
                    f"troncons={nb_troncons} | "
                    f"noeuds={nb_noeuds} | "
                    f"obstacles={nb_obstacles} | "
                    f"dist={distance_troncon}"
                )

        # etape 12 : préparation de la normalisation

        if not resultats:
            raise Exception(
                "Aucun arrêt n'a pu être traité."
            )

        populations = [
            r["population"]
            for r in resultats
        ]

        lignes = [
            r["nb_lignes"]
            for r in resultats
        ]

        obstacles_values = [
            r["nb_obstacles"]
            for r in resultats
        ]

        troncons_values = [
            r["nb_troncons"]
            for r in resultats
        ]

        noeuds_values = [
            r["nb_noeuds"]
            for r in resultats
        ]

        # cherche les valeurs minimum et maximum
        # pour chaque indicateur

        pop_min = min(populations)
        pop_max = max(populations)

        lignes_min = min(lignes)
        lignes_max = max(lignes)

        obstacles_min = min(obstacles_values)
        obstacles_max = max(obstacles_values)

        troncons_min = min(troncons_values)
        troncons_max = max(troncons_values)

        noeuds_min = min(noeuds_values)
        noeuds_max = max(noeuds_values)

        # etape 13 : création de la couche de sortie

        # reprend les champs existants de la couche des arrêts
        fields = source_arrets.fields()

        # ajoute les champs contenant les résultats

        fields.append(
            QgsField(
                "ARRET_ID",
                QVariant.String
            )
        )

        fields.append(
            QgsField(
                "POP_200M",
                QVariant.Double
            )
        )
        fields.append(
            QgsField(
                "NB_CARREA",
                QVariant.Int
            )
        )

        fields.append(
            QgsField(
                "NB_LIGNES",
                QVariant.Int
            )
        )

        fields.append(
            QgsField(
                "NB_TRONC",
                QVariant.Int
            )
        )

        fields.append(
            QgsField(
                "NB_NOEUDS",
                QVariant.Int
            )
        )

        fields.append(
            QgsField(
                "NB_OBST",
                QVariant.Int
            )
        )

        fields.append(
            QgsField(
                "DIST_TRON",
                QVariant.Double
            )
        )

        fields.append(
            QgsField(
                "SCORE_DEM",
                QVariant.Double
            )
        )

        fields.append(
            QgsField(
                "SCORE_ACC",
                QVariant.Double
            )
        )

        fields.append(
            QgsField(
                "SCORE_FIN",
                QVariant.Double
            )
        )

        fields.append(
            QgsField(
                "PRIORITE",
                QVariant.String
            )
        )

        # crée la couche de sortie
        sink, destination_id = self.parameterAsSink(
            parameters,
            self.OUTPUT,
            context,
            fields,
            source_arrets.wkbType(),
            source_arrets.sourceCrs()
        )

        # etape 14 : calcul final des scores

        for r in resultats:

            arret = r["feature"]

            population = r["population"]
            nb_lignes = r["nb_lignes"]
            nb_obstacles = r["nb_obstacles"]
            nb_troncons = r["nb_troncons"]
            nb_noeuds = r["nb_noeuds"]
            distance = r["distance_troncon"]

            # calcule le score lié à la population
            score_population = self.normaliser(
                population,
                pop_min,
                pop_max
            )

            # calcule le score lié au nombre de lignes
            score_lignes = self.normaliser(
                nb_lignes,
                lignes_min,
                lignes_max
            )

            # la demande est composée de :
            # 70 % pour la population
            # 30 % pour les lignes
            score_demande = (
                0.70 * score_population
                +
                0.30 * score_lignes
            )

            # etape 15 : calcul du score de distance

            # aucun tronçon trouvé
            if distance is None:

                score_distance = 100.0

            # tronçon à moins de 5 mètres
            elif distance <= 5:

                score_distance = 0.0

            # tronçon entre 5 et 10 mètres
            elif distance <= 10:

                score_distance = 20.0

            # tronçon entre 10 et 20 mètres
            elif distance <= 20:

                score_distance = 45.0
            # tronçon entre 20 et 30 mètres
            elif distance <= 30:

                score_distance = 65.0

            # tronçon entre 30 et 50 mètres
            elif distance <= 50:

                score_distance = 85.0

            # tronçon à plus de 50 mètres
            else:

                score_distance = 100.0

            # etape 16 : score lié aux obstacles

            score_obstacles = self.normaliser(
                nb_obstacles,
                obstacles_min,
                obstacles_max
            )

            # etape 17 : déficit en tronçons

            score_presence_troncons = self.normaliser(
                nb_troncons,
                troncons_min,
                troncons_max
            )

            # moins il y a de tronçons,
            # plus le déficit est important
            deficit_troncons = (
                100.0
                -
                score_presence_troncons
            )
```

`# etape 18 : déficit en n`œ`uds`

```
            score_presence_noeuds = self.normaliser(
                nb_noeuds,
                noeuds_min,
                noeuds_max
            )
```

`# moins il y a de n`œ`uds,`

```
            # plus le déficit est important
            deficit_noeuds = (
                100.0
                -
                score_presence_noeuds
            )

            # etape 19 : calcul du score d'accessibilité

            # le score prend en compte :
            # 50 % pour la distance
            # 35 % pour les obstacles
            # 10 % pour le déficit en tronçons
```

`# 5 % pour le déficit en n`œ`uds`

```python
            score_accessibilite = (
                0.50 * score_distance
                +
                0.35 * score_obstacles
                +
                0.10 * deficit_troncons
                +
                0.05 * deficit_noeuds
            )

            # etape 20 : calcul du score final

            # combine le score de demande
            # et le score d'accessibilité
            score_final = math.sqrt(
                score_demande
                *
                score_accessibilite
            )

            # etape 21 : définition de la priorité

            if score_final >= seuil_tres_haute:

                priorite = "TRES HAUTE"

            elif score_final >= seuil_haute:
                priorite = "HAUTE"

            elif score_final >= seuil_moyenne:

                priorite = "MOYENNE"

            else:

                priorite = "FAIBLE"

            # etape 22 : récupération de l'identifiant de l'arrêt

            try:
                arret_id = str(
                    arret["id"]
                )

            except:
                arret_id = str(
                    arret.id()
                )

            # etape 23 : création de l'entité de sortie

            output_feature = QgsFeature(fields)

            # conserve la géométrie de l'arrêt
            output_feature.setGeometry(
                arret.geometry()
            )

            # ajoute les valeurs calculées
            output_feature.setAttributes(
                arret.attributes()
                +
                [
                    arret_id,
                    round(population, 2),
                    nb_carrea,
                    nb_lignes,
                    nb_troncons,
                    nb_noeuds,
                    nb_obstacles,
                    round(distance, 2)
                    if distance is not None
                    else None,
                    round(score_demande, 2),
                    round(score_accessibilite, 2),
                    round(score_final, 2),
                    priorite
                ]
            )

            # ajoute l'entité à la couche de sortie
            sink.addFeature(
                output_feature,
                QgsFeatureSink.FastInsert
            )

        # affiche un résumé à la fin du traitement
        feedback.pushInfo(
            f"{len(resultats)} arrêts traités."
        )

        feedback.pushInfo(
            "calcul terminé dans epsg:2154."
        )

        # retourne la couche créée
        return {
            self.OUTPUT: destination_id
        }
```

### A.11 Yolo scripts

#### A.11.1 Script 1 :

```python
# -*- coding: utf-8 -*-
"""
Création d'un dataset YOLO à partir d'un GeoTIFF et d'un Shapefile
réalisée par MOSCA Manon
"""

import os
import cv2
import numpy as np
import geopandas as gpd
import rasterio
from rasterio.windows import Window
from shapely.geometry import box

# ============================================================
# PARAMETRES
# ============================================================

# GeoTIFF PCRS
RASTER = r"D:\IDGEO\Block_A3_Exploiter_des_donnees\EDC\PCRS_limoges\pcrs_lm.tif"

# Shapefile d'entraînement
SHP =
r"D:\IDGEO\Block_A3_Exploiter_des_donnees\EDC\PCRS_limoges\donne_entrainement\data_entraineme
nt.shp"

# Dossier de sortie
DOSSIER_DATASET = r"D:\IDGEO\Block_A3_Exploiter_des_donnees\EDC\PCRS_limoges\data_set"

# Taille des images YOLO
TAILLE_TUILE = 640

# Pas de chevauchement
CHEVAUCHEMENT = 0

# Nom du champ contenant la classe
CHAMP_CLASSE = "classe"

# ============================================================
# CREATION DES DOSSIERS
# ============================================================

images_dir = os.path.join(DOSSIER_DATASET, "images", "train")
labels_dir = os.path.join(DOSSIER_DATASET, "labels", "train")

os.makedirs(images_dir, exist_ok=True)
os.makedirs(labels_dir, exist_ok=True)

# ============================================================
# LECTURE DU SHAPEFILE
# ============================================================
gdf = gpd.read_file(SHP)

# ============================================================
# OUVERTURE DU GEOTIFF
# ============================================================

with rasterio.open(RASTER) as src:

    print("Raster chargé.")

    if gdf.crs != src.crs:
        print("Reprojection du shapefile...")
        gdf = gdf.to_crs(src.crs)

    largeur = src.width
    hauteur = src.height
    transform = src.transform

    compteur = 0

    # ========================================================
    # DECOUPAGE EN TUILES
    # ========================================================

    for y in range(0, hauteur, TAILLE_TUILE - CHEVAUCHEMENT):

        for x in range(0, largeur, TAILLE_TUILE - CHEVAUCHEMENT):

            if x + TAILLE_TUILE > largeur:
                continue

            if y + TAILLE_TUILE > hauteur:
                continue

            window = Window(x, y, TAILLE_TUILE, TAILLE_TUILE)

            image = src.read(window=window)

            image = np.moveaxis(image, 0, 2)

            # Garde uniquement RGB
            if image.shape[2] > 3:
                image = image[:, :, :3]

            image = cv2.cvtColor(image, cv2.COLOR_RGB2BGR)

            # Emprise géographique de la tuile
            bounds = rasterio.windows.bounds(window, transform)
            emprise = box(*bounds)

            objets = gdf[gdf.intersects(emprise)]

            if len(objets) == 0:
                continue

            nom_image = f"tile_{compteur:05d}.jpg"
            nom_label = f"tile_{compteur:05d}.txt"

            cv2.imwrite(
                os.path.join(images_dir, nom_image),
                image
            )

            with open(os.path.join(labels_dir, nom_label), "w") as fichier:

                for _, objet in objets.iterrows():

                    geom = objet.geometry.intersection(emprise)

                    if geom.is_empty:
                        continue

                    xmin, ymin, xmax, ymax = geom.bounds

                    col_min, row_max = ~transform * (xmin, ymin)
                    col_max, row_min = ~transform * (xmax, ymax)

                    x1 = col_min - x
                    x2 = col_max - x

                    y1 = row_min - y
                    y2 = row_max - y
                    largeur_box = x2 - x1
                    hauteur_box = y2 - y1

                    if largeur_box <= 0 or hauteur_box <= 0:
                        continue

                    xc = (x1 + largeur_box / 2) / TAILLE_TUILE
                    yc = (y1 + hauteur_box / 2) / TAILLE_TUILE

                    largeur_norm = largeur_box / TAILLE_TUILE
                    hauteur_norm = hauteur_box / TAILLE_TUILE

                    # Limitation entre 0 et 1
                    xc = min(max(xc, 0), 1)
                    yc = min(max(yc, 0), 1)
                    largeur_norm = min(max(largeur_norm, 0), 1)
                    hauteur_norm = min(max(hauteur_norm, 0), 1)

                    classe = int(objet[CHAMP_CLASSE])

                    fichier.write(
                        f"{classe} "
                        f"{xc:.6f} "
                        f"{yc:.6f} "
                        f"{largeur_norm:.6f} "
                        f"{hauteur_norm:.6f}\n"
                    )

            compteur += 1

print()
print("======================================")
print("Création du dataset terminée")
print("======================================")
print("Nombre d'images :", compteur)
print("Images :", images_dir)
print("Labels :", labels_dir)
```

#### A.11.2 Script 2 :

```python
# -*- coding: utf-8 -*-
"""
Entraînement d'un modèle YOLO à partir du dataset créé
par le script de préparation des données.
Réalisée par MOSCA Manon
"""

from ultralytics import YOLO
import os

# ============================================================
# PARAMETRES
# ============================================================

# Dossier contenant le dataset créé par le premier script
DOSSIER_DATASET = r"D:\IDGEO\Block_A3_Exploiter_des_donnees\EDC\PCRS_limoges\data_set"

# Fichier de configuration YOLO
FICHIER_YAML = os.path.join(
    DOSSIER_DATASET,
    "data.yaml"
)

# Modèle YOLO de départ
MODELE_DEPART = "yolov8n.pt"

# Nombre d'époques
EPOCHS = 100

# Taille des images
IMGSZ = 640

# Taille du batch
BATCH = 8

# ============================================================
# CREATION DU DATA.YAML
# ============================================================
with open(FICHIER_YAML, "w", encoding="utf-8") as fichier:

    fichier.write(
        f"path: {DOSSIER_DATASET.replace(chr(92), '/')}\n"
    )

    fichier.write(
        "train: images/train\n"
    )

    fichier.write(
        "val: images/train\n"
    )

    fichier.write("\n")

    fichier.write("names:\n")
    fichier.write("  0: passage_pieton\n")
    fichier.write("  1: mobilier_urbain\n")

print("======================================")
print("Fichier data.yaml créé")
print("======================================")
print(FICHIER_YAML)

# ============================================================
# CHARGEMENT DU MODELE YOLO
# ============================================================

print("\nChargement du modèle YOLO...")

model = YOLO(MODELE_DEPART)

# ============================================================
# ENTRAINEMENT
# ============================================================
print("\n======================================")
print("Début de l'entraînement")
print("======================================")

model.train(

    data=FICHIER_YAML,

    epochs=EPOCHS,

    imgsz=IMGSZ,

    batch=BATCH,

    project=os.path.join(
        DOSSIER_DATASET,
        "entrainement"
    ),

    name="modele_pcrs",

    exist_ok=True

)

# ============================================================
# CHEMIN DU MODELE
# ============================================================

MODELE_FINAL = os.path.join(
    DOSSIER_DATASET,
    "entrainement",
    "modele_pcrs",
    "weights",
    "best.pt"
)

print("\n======================================")
print("ENTRAINEMENT TERMINE")
print("======================================")

print("\nModèle entraîné :")
print(MODELE_FINAL)

if os.path.exists(MODELE_FINAL):

    print("\nLe fichier best.pt existe.")
    print("Tu peux maintenant l'utiliser pour la détection.")

else:

    print("\nATTENTION : best.pt n'a pas été trouvé.")
```

#### A.11.3. Script 3 :

```python
# -*- coding: utf-8 -*-
"""
Détection YOLO sur un PCRS et export des détections
dans un GeoPackage géoréférencé.

Réalisée par MOSCA Manon
"""

import os
import cv2
import numpy as np
import rasterio
import geopandas as gpd

from rasterio.windows import Window
from shapely.geometry import box
from ultralytics import YOLO

# 1. PARAMETRES

RASTER = r"D:\IDGEO\Block_A3_Exploiter_des_donnees\EDC\PCRS_limoges\pcrs_lm.tif"
MODELE =
r"D:\IDGEO\Block_A3_Exploiter_des_donnees\EDC\PCRS_limoges\data_set\entrainement\modele_pcrs\
weights\best.pt"
DOSSIER_RESULTATS = r"D:\IDGEO\Block_A3_Exploiter_des_donnees\EDC\PCRS_limoges\resultats"

os.makedirs(DOSSIER_RESULTATS, exist_ok=True)

FICHIER_GPKG = os.path.join(
    DOSSIER_RESULTATS,
    "detections.gpkg"
)

TAILLE_TUILE = 640
CONFIDENCE = 0.40
IOU = 0.50

# 2. CLASSES

classes = {
    0: "passage_pieton",
    1: "mobilier_urbain"
}

# 3. CHARGEMENT DU MODELE

print("Chargement du modèle YOLO...")
model = YOLO(MODELE)
print("Modèle chargé.")

# 4. LISTE DES DETECTIONS

detections = []

# 5. OUVERTURE DU PCRS

with rasterio.open(RASTER) as src:

    print("\n======================================")
    print("PCRS chargé")
    print("======================================")
    print("Largeur :", src.width)
    print("Hauteur :", src.height)
    print("CRS :", src.crs)

    largeur_raster = src.width
    hauteur_raster = src.height
    transform = src.transform

    compteur_tuiles = 0

    for y in range(
        0,
        hauteur_raster,
        TAILLE_TUILE
    ):

        for x in range(
            0,
            largeur_raster,
            TAILLE_TUILE
        ):

            if (
                x + TAILLE_TUILE > largeur_raster
```

`or`

```python
                y + TAILLE_TUILE > hauteur_raster
            ):
                continue

            window = Window(
                x,
                y,
                TAILLE_TUILE,
                TAILLE_TUILE
            )

            image = src.read(
                window=window
            )
            image = np.moveaxis(
                image,
                0,
                2
            )

            if image.shape[2] > 3:
                image = image[:, :, :3]

            image = cv2.cvtColor(
                image,
                cv2.COLOR_RGB2BGR
            )

            # 6. DETECTION YOLO

            resultats = model.predict(
                source=image,
                imgsz=TAILLE_TUILE,
                conf=CONFIDENCE,
                iou=IOU,
                verbose=False
            )

            resultat = resultats[0]

            if resultat.boxes is None:
                compteur_tuiles += 1
                continue

            # 7. ANALYSE DES DETECTIONS ET CONVERSION GEOGRAPHIQUE

            for detection in resultat.boxes:

                classe_id = int(
                    detection.cls[0]
                )

                confiance = float(
                    detection.conf[0]
                )
                x1, y1, x2, y2 = map(
                    float,
                    detection.xyxy[0]
                )

                x1_raster = x + x1
                y1_raster = y + y1

                x2_raster = x + x2
                y2_raster = y + y2

                xmin, ymax = rasterio.transform.xy(
                    transform,
                    y1_raster,
                    x1_raster,
                    offset="ul"
                )

                xmax, ymin = rasterio.transform.xy(
                    transform,
                    y2_raster,
                    x2_raster,
                    offset="lr"
                )

                geometrie = box(
                    xmin,
                    ymin,
                    xmax,
                    ymax
                )

                detections.append({
                    "classe": classe_id,
                    "nom_classe": classes.get(
                        classe_id,
                        "inconnu"
                    ),
                    "confiance": confiance,
                    "tuile_x": x,
                    "tuile_y": y,
                    "geometry": geometrie
                })

            compteur_tuiles += 1

            if compteur_tuiles % 10 == 0:
                print(
                    f"Tuiles analysées : "
                    f"{compteur_tuiles}"
                )

# 8. CREATION DU GEODATAFRAME ET EXPORT

print("\n======================================")
print("Création du GeoPackage")
print("======================================")

if len(detections) == 0:
    print(
        "Aucune détection trouvée."
    )
else:
    gdf = gpd.GeoDataFrame(
        detections,
        geometry="geometry",
        crs=src.crs
    )

    gdf.to_file(
        FICHIER_GPKG,
        layer="detections",
        driver="GPKG"
    )

    print(
        f"\nNombre de détections : "
        f"{len(gdf)}"
    )
    print(
        "\nGeoPackage créé :"
    )

    print(
        FICHIER_GPKG
    )

# 9. RESUME

print("\n======================================")
print("DETECTION TERMINEE")
print("======================================")

print(
    "Tuiles analysées :",
    compteur_tuiles
)

print(
    "Détections :",
    len(detections)
)
```

### A.12 Contrôles qualité non conformes

Cette annexe détaille le bilan résumé en 3.3. Rejoué le 30/10/2026 sur la base de l'étude (exécution n° 9), le contrôle porte sur les 118 contrôles du catalogue : 85 sont conformes, 13 d'information, 4 sans objet faute de données (aucun ascenseur ni passage sélectif livré, aucune photo de contrôle saisie) et 16 non conformes, dont 10 critiques. La règle de décision propose donc le refus de la livraison. Le tableau A.12-1 montre pourtant qu'un seul écart relève du prestataire ; les autres portent sur la base de travail, modifiée après réception, ou sur les données chargées ensuite (offre de transport, travaux, photos de contrôle). Tous se corrigent dans la base, sans nouvelle livraison : la décision retenue est l'acceptation avec réserves, à titre provisoire, dans l'attente de la largeur des 20 entrées.

Tableau A.12-1 – Contrôles non conformes (exécution n° 9 du 30/10/2026)

| Code | Contrôle | Gravité | Anomalies / objets contrôlés | Origine |
|---|---|---|---|---|
| CQ-GEO-MET-07 | Entrée sans largeur de passage | Majeure | 20 / 115 | Livraison |
| CQ-GEO-COMP-01 | Nœud sans géométrie | Critique | 2 / 1 147 | Base de travail |
| CQ-GEO-COMP-08 | Nœud absent de la livraison ou de la base | Critique | 1 / 1 147 | Base de travail |
| CQ-GEO-COMP-12 | Tronçon sans l'objet descriptif qu'exige son type | Critique | 1 / 1 184 | Base de travail |
| CQ-GEO-GEOM-10 | Nœud déplacé de plus de 1 cm depuis la livraison | Critique | 2 / 1 145 | Base de travail |
| CQ-GEO-LOG-16 | Valeur mesurée différente de la livraison | Critique | 3 / 5 101 | Base de travail |
| CQ-TRP-SEM-01 | Accessibilité d'une course hors domaine GTFS (0, 1, 2) | Critique | 686 / 16 091 | Offre de transport |
| CQ-TRP-COMP-07 | Fichier GTFS obligatoire absent | Majeure | 3 / 6 | Offre de transport |
| CQ-TRP-THE-01 | Arrêt accessible devenu non accessible dans le flux importé | Majeure | 158 / 158 | Offre de transport |
| CQ-TRV-COMP-01 | Chantier avec un champ essentiel manquant | Critique | 1 / 15 | Travaux |
| CQ-TRV-LOG-01 | Maître d'ouvrage inexistant | Critique | 1 / 15 | Travaux |
| CQ-TRV-COMP-03 | Chantier sans tronçon ni nœud impacté | Majeure | 9 / 15 | Travaux |
| CQ-TRV-TEMP-01 | Date de début au format invalide | Majeure | 1 / 15 | Travaux |
| CQ-TRV-TEMP-02 | Date de fin au format invalide | Majeure | 1 / 15 | Travaux |
| CQ-GEO-GEOM-08 | Colonne géométrique hors du système de coordonnées de travail (EPSG:3943) | Critique | 1 / 16 | Travaux |
| CQ-QLT-LOG-01 | Colonne d'un seul caractère (identifiants et adresses web tronqués) | Critique | 15 / 16 | Photos de contrôle |

Lecture des origines :

- **Livraison** : les 20 entrées sans largeur de passage sont le seul défaut imputable au prestataire ; c'est la réserve de l'acceptation.
- **Base de travail** : la comparaison avec la livraison, conservée intacte, montre que la base a été modifiée après réception. Deux nœuds ont été déplacés, de 15 et 45 m ; un nœud a perdu sa géométrie et une ligne vide, sans identifiant ni géométrie, a été ajoutée à la table des nœuds (nœud 1147) ; un tronçon livré comme trottoir a été retypé en traversée sans fiche de traversée ; les longueurs nulles de trois tronçons ont été remplacées par la distance entre leurs nœuds, sans que la correction soit tracée.
- **Offre de transport** : 686 courses ont une accessibilité hors du domaine GTFS et trois fichiers GTFS manquent aux données retenues pour l'étude ; les 158 arrêts d'Anglet déclarés accessibles dans la version de l'offre utilisée le sont tous comme non accessibles dans le flux du 11/09/2026, ce qui signale une erreur probable d'export du producteur plutôt qu'un changement des quais.
- **Travaux** : sur 15 chantiers, un a un champ essentiel manquant, un autre un maître d'ouvrage inexistant et des dates mal formées, et 9 n'ont aucun tronçon impacté (quatre alertes du réseau, qui ferment des quais et non des cheminements, et cinq chantiers simulés) ; la table des chantiers a de plus une colonne géométrique en EPSG:2154.
- **Photos de contrôle** : quinze colonnes d'un seul caractère, dans une table encore vide, tronqueraient identifiants et adresses web.

Le détail de chaque contrôle, conforme ou non, et la liste des objets en anomalie figurent dans le tableau de bord du contrôle qualité, joint au rapport (`tableau_bord_qualite_supabase.html`).
