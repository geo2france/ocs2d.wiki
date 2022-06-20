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

**Q.** Concernant les plans d’eau ouvert ou fermé, qui sont utilisés ou associés à des activités récréatives ou à des parcs / espaces verts, sont-ils à conserver en **US7.0.0 Usages indéterminés** ou peuvent ou doivent-ils associés à cette activité (ex : si un usage US3.2.1 Parcs et espaces verts paysagers est indiqué autour du plan d’eau, le plan d’eau doit-il être mis dans la même classe d’usage ?).

**R.** Si un plan d'eau est paysager (comme souvent dans les parcs, mais aussi les golfs par exemple), il reste en **US7.0.0 Usages indéterminés**. S'il y a un usage (pédalo, pêche, huttes, etc.), il bascule en **US3.2.5 Complexes culturels et zones de loisirs**.
Néanmoins, si c'est un grand lac et qu'il y a un petit local de kayak ou pédalo, il est un peu exagéré de le mettre en _US3.2.5 Complexes culturels et zones de loisirs_. On laisse alors l'appréciation au photo-interprète/contrôleur.

---

**Q.** Est-ce qu'une coopérative agricole composée de silos et de hangars est à classé en **US1.1.7 Infrastructures agricoles** ou **US2.1.1 Zones industrielles et activités économiques** ?

![cooperative_agricole](https://raw.githubusercontent.com/geo2france/ocs2d/main/documentation/img/infra_agricole_1.png)

**R** Il faut le code en **US1.1.7 Infrastructures agricoles**. La plupart des hangars qui se trouvent isolés dans l'agricole (cultures ou prairies) vont être classés en **US1.1.7 Infrastructures agricoles** parce qu'il est peu probable que ce soit autre chose.
 
En revanche, si rien n'est visible pour les hangars isoles en ville ou en périphérie de ville (silo, engins, ensilage, ballots, etc.), il faut être plus prudent et choisir **US2.1.1 Zones industrielles et activités économiques**. Les fermes urbaines sont de plus en plus rares et ne se trouvent plus que dans les villages (~ < 3000 hab).

---

**Q.** Comment classer efficacement des objets avec des alignements d'arbres et comment gérer les coulées vertes ?

![voie_alignement_arbre](https://raw.githubusercontent.com/geo2france/ocs2d/main/documentation/img/alignement_arbre_voirie_1.jpg)

**R** Les anciennes voies ferrées avec chemins et herbes sont codés **US4.5.0 Espaces associés aux réseaux de transport** (considérées comme voies douces). S'il n'y a pas de continuité et qu'il est possible de distinguer des aménagements (bancs, table de pique-nique), le code adapté serait de **US3.2.1 Parcs et espaces verts paysagers**.
 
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

