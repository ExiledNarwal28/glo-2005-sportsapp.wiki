# Visualisation de la base de données

![Modèle E-R (DBeaver)](https://i.imgur.com/AWpmfM8.png)
_Modèle E-R, généré à partir de la base de données connectée à [DBeaver](https://dbeaver.io)_

# Traduction des termes utilisés

Ceci ne liste que les noms des relations implémentées. Les attributs et autres termes anglicisé durant le développement ont été omis.

| Modèle E-R / Rapport | Schéma relationnel / BD |
| --------------- | --------------- |
| Utilisateur | users |
| MotDePasse | passwords |
| Sport | sports |
| CentrePratique | practice_centers |
| Recommendation | recommendations |
| RecommanderSport | sport_recommendations |
| RecommanderCentrePratique | practice_center_recommendations |
| Climate | climates |
| Adapter | sport_climates |
| Faire | practice_center_climates |
| Fabricant | manufacturers |
| TypeEquipement | equipment_types |
| Equipement | equipments |
| Demander | sport_equipment_types |
| Magasin | shops |
| Annoncer | announces |
| TypeÉvénement | stat_event_types |
| Événement | stat_events |

# Normalisation des relations

Les dépendances fonctionnelles ainsi que la forme normale de chacune de nos relations seront formulées ci-dessous.

**Utilisateur / users**

Cette relation possède les dépendances fonctionnelles suivantes:
```
{username} → {email, creation_date, last_login_date, first_name, last_name,  phone_number}
{email} → {username, creation_date, last_login_date, first_name, last_name,  phone_number}
```
Les attributs username et email sont respectivement la clé primaire et une clé candidate de la relation. Comme la relation répond aux contraintes de la troisième forme normale et que toutes ses clés candidates sont formées d’un seul attribut, cette relation est donc de cinquième forme normale.

**MotDePasse / passwords**

Cette relation possède la dépendance fonctionnelle suivante:
```
{username} → {password}
```
L’attribut username est la clé primaire de la relation. Cette relation répond donc aux contraintes de la cinquième forme normale.

**Sport / sports**

Cette relation possède la dépendance fonctionnelle suivante:
```
{id} → {name}
```
L’attribut id est la clé primaire de la relation. Cette relation répond donc aux contraintes de la cinquième forme normale.

**CentrePratique / practice_centers**

Cette relation possède les dépendances fonctionnelles suivantes:
```
{id} → {name, email, web_site, phone_number}
{name, web_site, phone_number} → {id, email}
{name, email, phone_number} → {id, website}
```
Après avoir étudié les différents profils de centre sportifs en ligne, nous avons remarqué la présence des dépendances fonctionnelles 2 et 3 mentionnées ci-haut. L’attribut id est la clé primaire de la relation, `{name, web_site, phone_number}` et `{name, email, phone_number}` sont des superclés de la relation. Comme la relation répond aux contraintes de la troisième forme normale et que toutes ses clés candidates sont formées d’un seul attribut, cette relation est donc de la cinquième forme normale.

**Recommendation / recommendations**

Cette relation possède les dépendances fonctionnelles suivantes:
```
{id} → {username, comment, note, date}
{username, date} → {id, comment, note}
```
L’attribut id est la clé primaire de la relation et `{username, date}` est une superclé de la relation. Comme la relation répond aux contraintes de la troisième forme normale et que toutes ses clés candidates sont formées d’un seul attribut, cette relation est donc de cinquième forme normale.

**RecommanderSport / sport_recommendations**

Cette relation possède l’unique dépendance fonctionnelle triviale suivante:
```
{sport_id, recommendation_id} → {sport_id, recommendation_id}
```
Elle est donc de la cinquième forme normale.

**RecommanderCentrePratique / practice_center_recommendations**

Cette relation possède l’unique dépendance fonctionnelle triviale suivante:
```
{practice_center_id, recommendation_id} → {practice_center_id, recommendation_id}
```
Elle est donc de la cinquième forme normale.

**Climate / climates**

Cette relation possède l’unique dépendance fonctionnelle triviale suivante:
```
{name} → {name}
```
Elle est donc de la cinquième forme normale.

**Adapter / sport_climates**

Cette relation possède l’unique dépendance fonctionnelle triviale suivante:
```
{sport_id, climate_name} → {sport_id, climate_name}
```
Elle est donc de la cinquième forme normale.

**Faire / practice_center_climates**

Cette relation possède l’unique dépendance fonctionnelle triviale suivante:
```
{practice_center_id, climate_name} → {practice_center_id, climate_name}
```
Elle est donc de la cinquième forme normale.

**Fabricant / manufacturers**

Cette relation possède la dépendance fonctionnelle suivante:
```
{id} → {name}
```
L’attribut id est la clé primaire de la relation. Cette relation répond donc aux contraintes de la cinquième forme normale.

**TypeÉquipement / equipment_types**

Cette relation possède la dépendance fonctionnelle suivante:
```
{id} → {name}
```
L’attribut id est la clé primaire de la relation. Cette relation répond donc aux contraintes de la cinquième forme normale.

**Équipement / equipments**

Cette relation possède les dépendances fonctionnelles suivantes:
```
{id} → {manufacturer, type_id, name, description}
{manufacturer, name} → {id, type_id, description}
```
L’attribut id est la clé primaire de la relation et `{manufacturer, name}` est une superclé de la relation. Comme la relation répond aux contraintes de la troisième forme normale et que toutes ses clés candidates sont formées d’un seul attribut, cette relation est donc de la cinquième forme normale.

# Interactions entre les couches

![Intéractions avec les couches](https://i.imgur.com/R888NJ9.png)

_Intéractions avec les couches, généré avec [diagram.net](https://app.diagrams.net/#G1j3y8OxdIsJTTywIGV-GZaDJglCTg21L9)_