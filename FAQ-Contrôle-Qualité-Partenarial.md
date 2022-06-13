## Questions fréquemment posées lors du Contrôle Qualité Partenarial

### Questions thématiques

**Q.**  Comment classer le couvert (CS) des bassins de récupération et d’infiltration des eaux pluviales ou des bassins de compensation de remontée de nappe phréatique ?

![bassin_retention](https://raw.githubusercontent.com/geo2france/ocs2d/main/documentation/img/bassin_retention_1.jpg)

**R.** 
- Soit c'est un bassin bétonné ou plastifié et dans ce cas il est imperméable, donc **CS1.1.2 Surfaces non bâties**.
- Soit c'est un bassin en herbe non imperméabilisé et dans ce cas il est en **CS6.6.0 Autres couverts à dominante herbacée**.
- Plus rarement, en **CS6.4.1 Formations herbacées humides continentales**, lorsqu’à l'évidence les bassins sont humides, avec des roseaux ou autres et plutôt en milieux naturels ou agricoles.
Pour rappel, l'usage (US) de ces objets est **US3.1.6 Autres emprises collectives**.

---

### Questions référentiels

**Q.** La photo aérienne de 1998 semble être décalée par rapport aux données ?

![ortho_1998_decal](https://raw.githubusercontent.com/geo2france/ocs2d/main/documentation/img/ortho_1998_1.png)

**R.** L'image 1998 sur le Nord-Pas-De-Calais présente un problème de projection, des investigations sont en cours. Cependant, il n'y a pas d'incidence pour le contrôle.

---

### Questions techniques

**Q.** Comment signaler une erreur manifeste ne faisant pas partie du tirage aléatoire du CQE ?

**R.** Créer une nouvelle couche de données à part (Point,EPSG:2154), ne pas ajouter d'objet directement dans les couches diffusées par le CQE.

**Procédure dans QGIS :**

**Menu _Couche_ **: _Créer une nouvelle couche_ > _Nouvelle couche GeoPackage_
- Sélectionner le GPKG existant d'une zone test dans laquelle vous voulez ajouter un signalement (hors tirage CQE)
- Sélectionner type de Point, EPSG:2154
- Ajouter les champs utiles (à minima champ commentaire)

![gpkg_1](https://raw.githubusercontent.com/geo2france/ocs2d/main/documentation/img/creation_couche_gpkg_1.png)

- Lors de l'affichage de cet avertissement, choisir d'_ajouter une nouvelle couche_

![gpkg_2](https://raw.githubusercontent.com/geo2france/ocs2d/main/documentation/img/creation_couche_gpkg_2.png)

La base GeoPackage contient maintenant une couche de signalement en plus du tirage CQE.

![gpkg_3](https://raw.githubusercontent.com/geo2france/ocs2d/main/documentation/img/creation_couche_gpkg_3.png)

