# **GDAL en pratique sous Ubuntu/WSL**

[**VRT – GDAL Virtual Format — GDAL documentation**](https://gdal.org/en/stable/drivers/raster/vrt.html)

**NB : Beaucoup de logiciels métiers aujourd’hui utilisent GDAL, dont QGIS.**

## Installer GDAL dans Ubuntu / WSL

**Installation complète (avec outils et drivers) :**

```bash
sudo apt update
sudo apt install gdal-bin
```

**Pour Python (optionnel mais utile pour la géomatique) :**

```bash
sudo apt install python3-gdal
```

**Vérifier après installation :**

```bash
gdalinfo --version
```

## Test de commande

**Source :** [PSQL le client de PostgreSQL en mode CLI](https://supports.idgeo.fr/cpgeom/2025-2027/A2_gdal_cli/co/GDAL_psql.html)

### Exercice : le mode CLI

### Petites instructions et restitution avec une capture d'écran sur Digiforma

1. Ouvrir PowerShell
2. Utiliser la commande `pwd` pour vérifier que vous êtes dans le dossier utilisateur de votre machine
3. Créer un dossier « cli »
4. Se déplacer dans ce dossier
5. Créer un fichier texte `exercice_cli.txt` avec une phrase de votre choix (cf. exemple du support de cours)
6. Le renommer en `exercice_cli_initial.txt`
7. Le copier sous le nom `exercice_cli_copie.txt`

**Résolution :**

```console
idgeo@GS8:~$ pwd
/home/idgeo
idgeo@GS8:~$ mkdir clic
idgeo@GS8:~$ cd clic
idgeo@GS8:~/clic$ pwd
/home/idgeo/clic
idgeo@GS8:~/clic$ echo "Je fais des tests sur Ubuntu." > exercice_cli.txt
idgeo@GS8:~/clic$ mv exercice_cli.txt exercice_cli_initial.txt
idgeo@GS8:~/clic$ cp exercice_cli_initial.txt exercice_cli_copie.txt
idgeo@GS8:~/clic$ ls -1
exercice_cli_copie.txt
exercice_cli_initial.txt
```

**NB :** pour se placer dans un dossier Windows, utiliser `cd /mnt/` + le chemin du dossier. Le chemin dépend de l'endroit où l'on se trouve.

```console
idgeo@GS8:~/clic$ cd /mnt/c/Users/aguene/Downloads/OGR
idgeo@GS8:/mnt/c/Users/aguene/Downloads/OGR$
```

## Connexion à une base de données PostgreSQL

```bash
psql -h 192.168.10.1 -p 15432 -U editeur -d abdou_lahat
# saisir le mot de passe quand il est demandé
```

Une fois dans la base, on peut lancer des requêtes SQL comme sur PgAdmin ou DBeaver :

```sql
SELECT *
FROM address.adresses_2026
LIMIT 5;
```

**Important :** taper `\q` pour sortir de la base de données (Ctrl+Z suspend seulement `psql`).

**Attention :** toujours mettre le point-virgule (`;`) à la fin du code SQL.

## Télécharger un MNT dans un dossier déterminé

On se place d'abord dans le dossier, puis on lance `wget` + lien du raster :

```bash
cd /mnt/d/gdal_abdou/raster/mnt
wget https://data.geopf.fr/telechargement/download/BDALTI/BDALTIV2_2-0_25M_ASC_LAMB93-IGN69_D031_2021-05-12/BDALTIV2_2-0_25M_ASC_LAMB93-IGN69_D031_2021-05-12.7z
```

## On dézippe la BDALTI

```bash
7z x BDALTIV2_2-0_25M_ASC_LAMB93-IGN69_D031_2021-05-12.7z
```

## Créer un VRT à partir des images .asc

```bash
gdalbuildvrt -srcnodata 0 -a_srs EPSG:2154 mnt31.vrt BDALTIV2_2-0_25M_ASC_LAMB93-IGN69_D031_2021-05-12/BDALTIV2/1_DONNEES_LIVRAISON_2021-10-00008/BDALTIV2_MNT_25M_ASC_LAMB93_IGN69_D031/*.asc
```

Le chemin part de `BDALTIV2_2-0_25M_...` puisqu'on est déjà dans le dossier `mnt`.

![Assemblage de dalles en une mosaïque VRT](images/vrt.png)

## Créer un shapefile à partir d'un autre avec une condition SQL (where)

```bash
ogr2ogr -where "INSEE_DEP='31'" HG.shp DEPARTEMENT.shp
```

## Découper un MNT par un shapefile

**Exemple 1 :**

```bash
gdalwarp -overwrite -cutline vecteur/dept09.shp -cl dept09 -crop_to_cutline -of VRT raster/mnt/mnt09.vrt raster/mnt/mnt09_ariege.vrt
```

**Exemple 2 :**

```bash
gdalwarp -s_srs EPSG:2154 -t_srs EPSG:2154 -cutline vecteur/COMMUNE.shp -cl COMMUNE -cwhere "INSEE_COM='31555'" -crop_to_cutline -overwrite raster/ortho/T31TCJ_2154.vrt raster/ortho/T31TCJ_2154_TOULOUSE.vrt
```

![Découpage d'un MNT par une emprise](images/decoupage.png)

## Reprojeter une ortho dans un nouveau VRT avec gestion des nodata

```bash
gdalwarp -s_srs EPSG:3857 -t_srs EPSG:2154 -of VRT -r near -dstnodata 99999 ortho/T31TCJ.tif ortho/T31TCJ_2154.vrt
```

## Créer des courbes de niveau à partir d'un MNT

```bash
gdal_contour -a elev -i 5 raster/mnt/mnt_TOULOUSE.vrt vecteur/contour_mnt.shp
```

![Courbes de niveau](images/courbes.png)

## Créer un raster d'ombrage à partir d'un MNT

```bash
gdaldem hillshade raster/mnt/T31TCJ_2154_TOULOUSE.vrt raster/mnt/ombrage.tif
```

![Ombrage d'un MNT](images/ombrage.png)

## Colorer un MNT avec un fichier .txt (altitude et couleurs RGB)

```bash
touch script.sh
nano color.txt
```

![Exemple de fichier color.txt](images/color_txt.png)

La première valeur de chaque ligne est l'altitude, les trois suivantes sont les couleurs RGB. On utilise ensuite ce fichier (ici `color09.txt`), enregistré dans le dossier raster :

```bash
gdaldem color-relief mnt09_ariege.vrt color09.txt raster/mnt/color_mnt09.vrt
```

![MNT coloré](images/couleurs.png)

# DEUXIÈME JOUR

## Création du dossier et du fichier de script

```bash
touch script.sh
nano script.sh
```

![Exemple de script.sh dans nano](images/script_sh.png)

## Connexion à la base et chargement de la couche HG.shp

```bash
ogr2ogr -f "PostgreSQL" PG:"dbname=abdou_lahat user=editeur password=MOT_DE_PASSE host=192.168.10.1 port=15432" -nln hg -s_srs EPSG:2154 -t_srs EPSG:2154 vecteur/HG.shp
```

## Charger une couche depuis un flux WFS de la Géoplateforme

```bash
ogr2ogr -f "PostgreSQL" PG:"dbname=abdou_lahat user=editeur password=MOT_DE_PASSE host=192.168.10.1 port=15432" -nln public.dept_09 -s_srs EPSG:4326 -t_srs EPSG:2154 "WFS:https://data.geopf.fr/wfs/ows?VERSION=2.0.0" BDTOPO_V3:departement -where "code_insee='09'"
```

## Automatiser toutes ces tâches

On crée le dossier « ariege » avec ces contenus : [Pour automatiser les tâches - Google Drive](https://drive.google.com/drive/u/0/folders/1qwZU_qZD9Wuy6a0WfoxqNx0nXd9Jrw3H).

Ensuite, rendre le script exécutable et le lancer :

```bash
chmod +x mon_dossier/script.sh && ./mon_dossier/script.sh
```

**NB :** sur une autre machine, se placer dans `/mnt/d/ariege` (sous Ubuntu) et adapter les chemins dans `script.sh`.

**Important :** la solution d'Olivier ([olivier_ariege](https://drive.google.com/drive/u/0/folders/1qwZU_qZD9Wuy6a0WfoxqNx0nXd9Jrw3H)) est aussi très intéressante : elle demande le numéro de département puis le lien du MNT sur la Géoplateforme.

**Préalable :** placer le fichier d'Olivier dans « mon_dossier » et le renommer `script.sh`.

**Remarque :** pour que cela fonctionne avec tous les départements, remplacer « polygon » par « multipolygon » dans olivier_ariege.
