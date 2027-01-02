# Rapport final

# Susceptibilité aux glissements de terrain en Gruyère et en Veveyse

## 1. Contexte et objectifs

Les glissements de terrain représentent un phénomène naturel susceptible d'entraîner des dommages importants aux infrastructures et aux activités humaines. Leur répartition dépend notamment des caractéristiques topographiques, géologiques et hydrologiques du terrain. Ce projet vise à étudier la susceptibilité aux glissements de terrain dans les districts de la Gruyère et de la Veveyse, dans le canton de Fribourg.

La question de recherche est la suivante : dans quelle mesure la pente, l'exposition, la lithologie et la distance aux cours d'eau permettent-elles de prédire la localisation des glissements de terrain et d'identifier les zones présentant la plus forte susceptibilité ?

Quatre hypothèses ont été formulées : la pente influence la probabilité de glissement (H1), les formations argileuses et marneuses présentent une susceptibilité plus importante (H2), l'effet de la pente varie selon la lithologie (H3) et l'exposition exerce une influence plus faible que les autres variables (H4).

## 2. Méthodologie

### 2.1 Données utilisées

L'analyse repose sur plusieurs jeux de données géographiques provenant principalement du canton de Fribourg et de swisstopo. L'inventaire cantonal des instabilités de terrain constitue la variable à expliquer. Les variables explicatives comprennent la pente et l'exposition, dérivées du modèle numérique de terrain swissALTIRegio, la lithologie issue de swissGEOCOVER ainsi que la distance aux cours d'eau calculée à partir de swissTLM3D.

| Donnée | Source | Utilisation |
|---|---|---|
| Inventaire des instabilités | Canton de Fribourg | Présence ou absence de glissement |
| swissALTIRegio | swisstopo | Pente et exposition |
| swissGEOCOVER | swisstopo | Lithologie |
| swissTLM3D | swisstopo | Distance aux cours d'eau |
| swissBOUNDARIES3D | swisstopo | Délimitation de la zone d'étude |

### 2.2 Prétraitement

Les données ont été préparées dans QGIS à l'aide du Modeleur graphique. Les opérations comprennent la délimitation de la zone d'étude, l'extraction des données pertinentes, la classification des unités lithologiques et le calcul de la distance aux cours d'eau. La pente et l'exposition ont été dérivées du modèle numérique de terrain.

Les différentes variables ont ensuite été assemblées dans une table d'analyse. Les observations présentant des valeurs manquantes ont été supprimées afin de garantir la cohérence des données utilisées pour la modélisation.

### 2.3 Modélisation

Deux méthodes de classification ont été comparées : la régression logistique et le Random Forest. La variable cible est binaire : 1 indique la présence d'un glissement et 0 son absence.

Les observations ont été séparées en ensembles d'entraînement et de test selon une approche spatiale, avec des blocs de 2 × 2 km. Cette méthode permet de limiter le risque de surestimer les performances du modèle lorsque des observations géographiquement proches se retrouvent dans les deux ensembles.

La régression logistique a ensuite été utilisée pour produire une carte continue de susceptibilité, représentant la probabilité estimée de présence d'un glissement pour chaque pixel valide.

## 3. Résultats et discussion

### 3.1 Analyse des données

L'échantillon initial comprenait 3 000 observations. Après suppression des observations présentant des valeurs manquantes, 2 643 points ont été conservés, dont 531 associés à des glissements et 2 112 sans glissement.

Cette suppression représente environ 12 % de l'échantillon initial. Elle peut néanmoins introduire un biais si les données manquantes ne sont pas réparties de manière aléatoire dans l'espace ou selon les types de terrain.

### 3.2 Comparaison des modèles

Les performances des deux modèles ont été évaluées à partir de plusieurs indicateurs :

| Indicateur | Régression logistique | Random Forest |
|---|---:|---:|
| Accuracy | 0,667 | 0,757 |
| Précision | 0,405 | 0,492 |
| Rappel | 0,845 | 0,649 |
| F1-score | 0,547 | 0,560 |
| ROC-AUC | 0,816 | 0,812 |

Le Random Forest obtient une meilleure accuracy et une meilleure précision. En revanche, la régression logistique présente un rappel nettement supérieur (0,845 contre 0,649). Elle identifie donc une proportion plus importante des glissements présents dans les données de test.

La régression logistique a été retenue pour la cartographie finale, car l'objectif principal est d'identifier les zones susceptibles de présenter des glissements, en limitant le nombre de phénomènes non détectés.

### 3.3 Cartographie de la susceptibilité

<image src="carte_susceptibilité.png">

La carte de susceptibilité permet de spatialiser les probabilités estimées par le modèle et de distinguer les secteurs présentant des niveaux de susceptibilité différents. Les résultats indiquent une relation entre les classes de susceptibilité et la présence de glissements dans l'inventaire : environ 64 % des observations de la classe de susceptibilité très élevée correspondent à des glissements, contre environ 7 % dans la classe faible.

Ces résultats suggèrent que les variables sélectionnées permettent de distinguer certaines caractéristiques des terrains favorables aux glissements. Toutefois, une susceptibilité élevée ne signifie pas qu'un glissement va nécessairement se produire.

### 3.4 Incertitudes et limites

Plusieurs sources d'incertitude doivent être prises en compte. Les données géologiques et topographiques présentent des limites liées à leur résolution spatiale, à leur échelle de représentation et à leur précision. La suppression des observations incomplètes peut également influencer la représentativité de l'échantillon.

La prédiction conforme permet d'intégrer une estimation de l'incertitude associée aux prédictions. La couverture observée sur les données de test atteint 85 %, alors que l'objectif initial était de 90 %. Par ailleurs, 40,9 % des pixels présentent une prédiction incertaine. Ces résultats soulignent que certaines zones ne peuvent pas être classées avec suffisamment de confiance.

Enfin, le modèle ne prend en compte qu'un nombre limité de facteurs. D'autres éléments, comme les précipitations, l'occupation du sol ou les interventions humaines, pourraient améliorer les prédictions.

## 4. Données et reproductibilité

L'ensemble des données et des résultats est organisé dans un GeoPackage, avec une séparation entre les couches sources (`source`), intermédiaires (`temp`), d'analyse (`input`) et finales (`results`). Les rasters sont enregistrés au format GeoTIFF.

Le projet comprend également le notebook Python maître, le modèle QGIS utilisé pour le prétraitement ainsi que les fichiers nécessaires à la reproduction de l'analyse.

**Lien vers le projet complet :** [lien vers le dossier .zip](https://unils-my.sharepoint.com/:u:/r/personal/sebastien_kessler_1_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fsebastien%5Fkessler%5F1%5Funil%5Fch%2FDocuments%2FDocuments%2Fkessler%5Fsebastien%5Fprojet%2Ezip&parent=%2Fpersonal%2Fsebastien%5Fkessler%5F1%5Funil%5Fch%2FDocuments%2FDocuments&share=cQqrnEpm37%2DoRpFgadby4IQWEgUDZhUWtAhXVRsn6oEtJ%2DvZUg)


---

## Conclusion

Ce projet a permis de modéliser et de cartographier la susceptibilité aux glissements de terrain en Gruyère et en Veveyse à partir de variables topographiques, géologiques et hydrologiques. La comparaison des modèles montre que la régression logistique offre un meilleur rappel, tandis que le Random Forest obtient une meilleure précision globale. La carte finale met en évidence des différences spatiales de susceptibilité et permet d'identifier les secteurs où les conditions sont les plus favorables aux glissements.

Malgré ces résultats, les incertitudes liées aux données sources, les observations manquantes et les limites des modèles doivent être prises en considération. L'intégration de variables supplémentaires et l'amélioration de la quantification des incertitudes permettraient d'affiner les prédictions et de renforcer la fiabilité de l'analyse.

## Usage de l'IA

Dans le cadre de ce rapport, j'ai eu recours à Claude et Chat GPT pour m'assister dans le développement et le débogage de code informatique, ainsi que pour la révision de la grammaire et de la syntaxe.
