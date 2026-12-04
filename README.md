# WebGIS – Site de Kpomé-Dalavé (projet Green City)

Visualiseur cartographique pour la caractérisation du site de Kpomé-Dalavé (1 177 ha, préfecture du Zio, Togo). Il s'adresse aux architectes, aux urbanistes et aux décideurs.

**En ligne :** https://bravemaster3.github.io/kpome-dalave-webgis/

**Hors ligne :** télécharger le dépôt (bouton *Code › Download ZIP*), décompresser l'archive et ouvrir `index.html` dans un navigateur. Aucune installation n'est nécessaire. Seuls les fonds de carte demandent une connexion Internet.

## Contenu
- **Couches**, groupées par thème : site et bornes B1–B19 ; relief (ombrage, altitudes, pentes, courbes de niveau cotées) ; hydrologie (réseau d'écoulement dérivé du MNT avec ordre de Strahler, exutoires A, B, C et leurs bassins versants, dont un bassin d'ensemble qui couvre 100 % du site) ; sols et géologie ; agglomérations et limites (Tsévié, commune de Lomé, Grand Lomé) ; accès et réseaux. Une case par groupe allume ou éteint tout le groupe. Le bouton **⤢** zoome sur une couche ou un groupe, et le bouton **i** indique la source et la méthode utilisée.
- **Outils de carte** : choix du fond de carte (icône des couches, en haut à droite), mesure de distances et de surfaces, retour sur le site et **position GPS** sur téléphone (la localisation doit être activée et autorisée pour la page).
- **Téléphones et tablettes** : la carte occupe tout l'écran et le panneau s'ouvre avec le bouton « Couches ».
- **Fiche du site** : chiffres clés (relief, pentes, eau, sols, distances, précision des altitudes).
- **Esquisse** : dessin de zones d'aménagement, calcul des surfaces en hectares, export et import en GeoJSON.
- **Sources** : liste complète des données et des traitements.
- Un lien vers une vue précise s'obtient en copiant l'adresse : `#zoom/lat/lon` est ajouté automatiquement.

## Sources principales
Copernicus DEM GLO-30 (ESA) · GRASS GIS 8.5 / QGIS 3.34 · © contributeurs OpenStreetMap (ODbL) · SoilGrids 2.0 (ISRIC, CC BY 4.0) · BGS Africa Groundwater Atlas · CGMW-BRGM 2016 via Macrostrat (CC BY 4.0) · geoBoundaries (CC BY-SA). Fonds de carte : Esri, OpenTopoMap, Google, affichés en direct et non redistribués.

Bibliothèques : Leaflet 1.9.4 (BSD-2) et Leaflet.draw 1.0.4 (MIT).
