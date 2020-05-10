# Interface utilisateur (UI/FrontEnd)

L’interface utilisateur fournit un environnement simple et visuellement esthétique pour afficher et traiter les données. Un menu présente les pages listant les principales collections d’éléments (sports, centres de pratique, magasins, équipements, utilisateurs) ainsi qu’une zone pour l’authentification. Des pages détaillants précisément les éléments des pages de listes permettent de visualiser efficacement les informations venant de la base de données.

# Logique de l’application (API/BackEnd)

L’API ne servira que de pont entre l’interface et la base de données. Le peu de logique de domaine qu’il y a dans l’application vient de calculs et de regroupement de données en fonction des requêtes.

Une fonctionnalité implicite de l’API est de gérer la complexité des éléments à obtenir. Par exemple, lorsqu’on veut la liste de tous les sports, on a besoin que de l’information de base des sports (nom, id, …). Par contre, lorsqu’on liste les détails d’un sport, on veut aussi des liens vers d’autres pages (types d’équipements) et les recommandations des utilisateurs. L’API s’occupe donc d’aller chercher les bonnes informations sur un/des élément(s) lorsque demandé.

Aussi, l’API doit pouvoir paginer l’affichage des collections, soit faire le pont entre la limitation dans les requêtes vers la base de données et la pagination de l’interface utilisateur.

Plus d’information sur les fonctionnalités de l’API se trouve dans la section du rapport à cet effet.

# Gestion de données (BD)

Les tables de la base de données doivent suivrent le [schéma relationnel](Schéma-relationnel) parfaitement. La base de données s’assure que tous les champs sont valides à l’insertion.
La base de données doit pouvoir calculer la note moyenne d’un sport ou d’un centre de pratique.
Des événements sont enregistrés à des fins de statistiques. Le concept est basique, mais il peut évoluer pour comporter des rapports complexes. Voici les événements enregistrés : 
* Le nombre de nouveaux utilisateurs
* Le nombre de connexion d’utilisateurs
* Le nombre de nouvelles recommandations