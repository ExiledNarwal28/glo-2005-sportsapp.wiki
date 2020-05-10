L’API n’utilise pas d’ORM tel que SQLAlchemy, puisque c’était spécifié dans les consignes du projet. Par contre, les requêtes envoyées à la base de données sont structurées dans un concept de repository, query et filter. En bref, les opérations à effectuer sur la base de données par l’API sont bien des requêtes SQL écrites directement dans le code (tel que demandé), mais sont tout de même encapsulées dans des fichiers/classes avec des responsabilités précises.

Voici, au sein de l’application, le fonctionnement pour différentes requêtes : 

* `GET /`
  * Simple page d’accueil, sans logique d’application considérable.
* `POST /`
  * Utilisation d’un formulaire envoyé depuis la page d’accueil pour rediriger vers une page de liste avec le même formulaire de recherche
* `GET /sports`
  * Obtention de tous les sports (repository → query)
  * Affichage des sports en ordre décroissant de note
* `POST /sports`
  * Utilisation d’un formulaire de recherche pour filtrer les sports
  * Obtention de tous les sports (repository → query → filter [form])
  * Affichage des sports en ordre décroissant de note
* `GET /sports/:sport_id`
  * Obtention des détails du sport (repository → query → filter [id])
  * Obtention des climats associés au sport (dans la même requête à la base de données)
  * Obtention des types d’équipements associés au sport (dans la même requête à la base de données)
  * Obtention des recommandations d’utilisateurs du sport (dans la même requête à la base de données)
* `POST /sports/:sport_id`
  * Validation du formulaire d’ajout de recommandation
  * Ajout, dans la base de données, de la recommandation au sport
* `GET /practice_centers`
  * Obtention de tous les centres de pratique (repository → query)
  * Affichage des centres de pratique en ordre décroissant de note
* `POST /practice_centers`
  * Utilisation d’un formulaire de recherche pour filtrer les centres de pratique
  * Obtention de tous les centres de pratique (repository → query → filter [form])
  * Affichage des centres de pratique en ordre décroissant de note
* `GET /practice_centers/:practice_center_id`
  * Obtention des détails du centre de pratique (repository → query → filter [id])
  * Obtention des climats associés au centre de pratique (dans la même requête à la base de données)
  * Obtention des recommandations d’utilisateurs du centre de pratique (dans la même requête à la base de données)
* `POST /practice_centers/:practice_center_id`
  * Validation du formulaire d’ajout de recommandation
  * Ajout, dans la base de données, de la recommandation au centre de pratique
* `GET /shops`
  * Obtention de tous les magasins (repository → query)
* `POST /shops`
  * Utilisation d’un formulaire de recherche pour filtrer les magasins
  * Obtention de tous les magasins (repository → query → filter [form])
* `GET /shops/:shop_id`
  * Obtention des détails du magasin (repository → query → filter [id])
  * Obtention des annonces d’équipements du magasin (dans la même requête à la base de données)
* `GET /equipments`
  * Obtention de tous les équipements (repository → query)
* `POST /equipments`
  * Utilisation d’un formulaire de recherche pour filtrer les équipements
  * Obtention de tous les équipements (repository → query → filter [form])
* `GET /equipments/:equipment_id`
  * Obtention des détails de l’équipement (repository → query → filter [id])
  * Obtention des sports associés à l’équipement (dans la même requête à la base de données)
  * Obtention des annonces de magasins pour l’équipement (dans la même requête à la base de données)
* `GET /users`
  * Obtention de tous les utilisateurs (repository → query)
* `POST /users`
  * Utilisation d’un formulaire de recherche pour filtrer les utilisateurs
  * Obtention de tous les utilisateurs (repository → query → filter [form])
* `GET /users/:username`
  * Obtention des détails de l’utilisateur (repository → query → filter [username])
  * Obtention des recommandations de sports de l’utilisateurs (dans la même requête à la base de données)
  * Obtention des recommandations de centres de pratique de l’utilisateurs (dans la même requête à la base de données)
* `POST /auth/register`
  * Valide le formulaire d’enregistrement
  * Ajoute l’utilisateur à la base de données
  * Connecte automatiquement le nouvel utilisateur
* `POST /auth/login`
  * Valide le formulaire de connexion
  * Connecte l’utilisateur
* `POST /auth/logout`
  * Déconnecte l’utilisateur
* `GET /admin/stats`
  * Obtention des événements enregistrés dans la base de données
  * Conversion des événements en sommes de types d’événements
  * Affichage des statistiques