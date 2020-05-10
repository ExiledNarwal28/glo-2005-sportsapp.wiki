# Création de relations

En lançant l’application, deux options peuvent être spécifiées : `--db-create` et `--db-populate`. Ces deux options peuvent être utilisées ensemble. La première supprime et recrée les relations. La second peuple les relations de données servant d’exemple.

Ces deux concepts sont gérés par l’application directement, mais dans un contexte séparé de la partie web. Ceci permet de créer les relations et peupler la base de données avec l’application, sans pour autant compromettre la sécurité en laissant des opérations dangereuses au même endroit que les requêtes utilisées par les utilisateurs.

En effet, le package instance gère entièrement la création et population des relations de la base de données. La structure de ce package est dite “domain-driven”, tout comme les packages app et tests. Ceci permet de garder le code uniforme et facile à maintenir.

# Requêtes et routines

La population des données d’exemple ne sont pas répertoriées dans les listes suivantes, puisqu'il s’agit de simple requêtes d’insertions effectuées les unes après les autres.

Voici les requêtes sur les pages de détails : 

TODO