# Création de relations

En lançant l’application, deux options peuvent être spécifiées : `--db-create` et `--db-populate`. Ces deux options peuvent être utilisées ensemble. La première supprime et recrée les relations. La second peuple les relations de données servant d’exemple.

Ces deux concepts sont gérés par l’application directement, mais dans un contexte séparé de la partie web. Ceci permet de créer les relations et peupler la base de données avec l’application, sans pour autant compromettre la sécurité en laissant des opérations dangereuses au même endroit que les requêtes utilisées par les utilisateurs.

En effet, le package instance gère entièrement la création et population des relations de la base de données. La structure de ce package est dite “domain-driven”, tout comme les packages app et tests. Ceci permet de garder le code uniforme et facile à maintenir.

# Requêtes et routines

La population des données d’exemple ne sont pas répertoriées dans les listes suivantes, puisqu'il s’agit de simple requêtes d’insertions effectuées les unes après les autres.

Voici les requêtes sur les pages de détails : 

<table>
<tr>
 <th scope="col">Relation</th>
 <th scope="col">Requêtes</th>
</tr>
<tr>
 <td>Sport</td>
 <td>
Obtention des détails
<ul>
<li>Sport : id, nom</li>
<li>(Fonction) : note moyenne du sport</li>
<li>Adapter : nom(du climat)</li>
<li>Climat : nom</li>
<li>TypeÉquipement : nom</li>
<li>RecommanderSport : id (de la recommendation)</li>
<li>Recommendation : nomUtilisateur, commentaire, note, date</li>
</ul>
Ajout d’une recommandation
<ul>
<li>Recommandation : Insertion</li>
<li>RecommanderSport : Insertion</li>
</ul>
 </td>
</tr>
<tr>
  <td>CentrePratique</td>
  <td>
Obtention des détails
<ul>
<li>CentrePratique : id, nom, email, siteWeb, noTelephone</li>
<li>(Fonction) : note moyenne du centre de pratique</li>
<li>Faire: nom(du climat)</li>
<li>Climat : nom</li>
<li>RecommanderCentrePratique : id (de la recommendation)</li>
<li>Recommendation : nomUtilisateur, commentaire, note, date</li>
</ul>
Ajout d’une recommandation
<ul>
<li>Recommandation : Insertion</li>
<li>RecommanderCentrePratique : Insertion</li>
</ul>
  </td>
</tr>
<tr>
  <td>Magasin</td>
  <td>
Obtention des détails
<ul>
<li>Magasin : id, nom, email, siteWeb, noTelephone</li>
<li>Équipement : id, nom</li>
<li>Annoncer: id, état, prix, date</li>
</ul>
  </td>
</tr>
<tr>
  <td>Équipement</td>
  <td>
Obtention des détails
<ul>
<li>Équipement : id, nom</li>
<li>FairePartie : id (du type d’équipement)</li>
<li>Demander: id (du sport)</li>
<li>Sport : id, nom</li>
<li>Magasin : id, nom</li>
<li>Annoncer: id, état, prix, date</li>
</ul>
  </td>
</tr>
<tr>
  <td>Utilisateur</td>
  <td>
Obtention des détails
<ul>
<li>Utilisateur : nomUtilisateur, email, prénom, nom, noTelephone, dateCréation, dateDernièreConnexion</li>
<li>Recommendation : nomUtilisateur, commentaire, note, date</li>
<li>RecommanderSport : id (du sport)</li>
<li>Sport : nom</li>
<li>Recommendation : nomUtilisateur, commentaire, note, date</li>
<li>RecommanderCentrePratique : id (du centre de pratique)</li>
<li>CentrePratique : nom</li>
</ul>
  </td>
</tr>
</table>

Voici les requêtes sur les pages de listes. **Les attributs en majuscules sont filtrables** et les requêtes sont paginés avec un `offset` et un `limit` : 

<table>
<tr>
 <th scope="col">Relation</th>
 <th scope="col">Requêtes</th>
</tr>
<tr>
 <td>Sport</td>
 <td>
Obtention d’une collection
<ul>
<li>Sport : id, NOM</li>
<li>(Fonction) : note moyenne du sport</li>
<li>Adapter : NOM (du climat)</li>
</ul>
 </td>
</tr>
<tr>
 <td>CentrePratique</td>
 <td>
Obtention d’une collection
<ul>
<li>CentrePratique : id, NOM, EMAIL, SITEWEB, NOTELEPHONE</li>
<li>(Fonction) : note moyenne du centre de pratique</li>
<li>Adapter : NOM (du climat)</li>
</ul>
 </td>
</tr>
<tr>
 <td>Magasin</td>
 <td>
Obtention d’une collection
<ul>
<li>Magasin : id, NOM, EMAIL, SITEWEB, NOTELEPHONE</li>
</ul>
 </td>
</tr>
<tr>
 <td>Équipement</td>
 <td>
Obtention d’une collection
<ul>
<li>Équipement : id, NOM, DESCRIPTION</li>
<li>FairePartie : id (du type d’équipement)</li>
<li>TypeÉquipement : NOM</li>
<li>Fabriquer : id (du fabricant)</li>
<li>Fabricant : NOM</li>
</ul>
 </td>
</tr>
<tr>
 <td>Utilisateur</td>
 <td>
Obtention d’une collection
<ul>
<li>Utilisateur : NOMUTILISATEUR, EMAIL, PRENOM, NOM, NOTELEPHONE</li>
</ul>
 </td>
</tr>
</table>

Voici les requêtes sur les pages d’authentification : 

<table>
<tr>
 <th scope="col">Relation</th>
 <th scope="col">Requêtes</th>
</tr>
<tr>
 <td>Utilisateur</td>
 <td>
Enregistrement d’un utilisateur
<ul>
<li>Utilisateur : Insertion</li>
</ul>
Connexion d’un utilisateur
<ul>
<li>MotDePasse : motDePasse</li>
<li>Utilisateur : nomUtilisateur, email, prénom, nom, noTelephone, dateCréation, dateDernièreConnexion</li>
<li>Utilisateur : Mise à jour (dateDernièreConnexion)</li>
</ul>
 </td>
</tr>
</table>

Voici les requêtes sur les pages de statistiques : 

<table>
<tr>
 <th scope="col">Relation</th>
 <th scope="col">Requêtes</th>
</tr>
<tr>
 <td>Événement</td>
 <td>
Obtention d’un collection
<ul>
<li>Événements : date</li>
<li>PossèderUn : nom (du type d’événement)</li>
</ul>
 </td>
</tr>
</table>

Voici les routines de la base de données : 

<table>
<tr>
 <th scope="col">Routine</th>
 <th scope="col">Requêtes</th>
</tr>
<tr>
 <td>Validation d’une note de recommandation</td>
 <td>
(Gâchette sur la relation des recommandations)
<ul>
<li>Validation que la nouvelle note est entre 0 et 5</li>
</ul>
 </td>
</tr>
<tr>
 <td>Rapport d’une connexion d’utilisateur</td>
 <td>
(lors de la connexion d’un utilisateur dans l’application)
<ul>
<li>Événement : Insertion</li>
</ul>
 </td>
</tr>
<tr>
 <td>Rapport d’un enregistrement d’utilisateur</td>
 <td>
(Gâchette sur la relation des utilisateurs)
<ul>
<li>Événement : Insertion</li>
</ul>
 </td>
</tr>
<tr>
 <td>Rapport d’un ajout de recommandation</td>
 <td>
(Gâchette sur la relation des recommandations)
<ul>
<li>Événement : Insertion</li>
</ul>
 </td>
</tr>
</table>

# Indexation et optimisation

Pour ce qui est de l’indexation des relations de la base de données, nous avons déterminé qu’il est avantageux d’optimiser les requêtes conditionnelles aux différents attributs name de nos relations. L’idée d’ajouter des indexs sur les attributs de nom des relations est tout à fait logique puisque nous estimons qu’un utilisateur moyen produira, la majorité du temps, des requêtes qui trieront les tuples d’une relation en fonction de leur nom. En suivant ce raisonnement, il est beaucoup plus probable qu’un utilisateur fasse la recherche d’un centre de pratique en se servant du nom de celui-ci, plutôt que de son numéro de téléphone ou son adresse courriel. Nous estimons ainsi que le nombre de requêtes conditionnelles au nom d’une entitée sera beaucoup plus grand que le nombre de requêtes faites sur chacun des autres attributs de cette entitée.

Nous avons choisi d’implémenter des index en arbre binaire sur les champs name concernés. Cela est logique, puisqu’un arbre binaire permettra une recherche rapide en ordonnant les chaînes de caractères.

Concernant l’obtention de la note moyenne d’un sport ou d’un centre de pratique, il s’agit en fait du résultat d’une fonction de la base de données.

Par rapport aux climats, la table a name comme clé primaire. Il est donc inutile d’y implémenter un index en arbre binaire.

Voici donc les index en arbre binaire implémentés dans la base de données : 

| Relation                          | Attribut indexé | Explication supplémentaire               |
| --------------------------------- | --------------- | ---------------------------------------- |
| Sports / sports                   | `name`          |                                          |
| CentrePratique / practice_centers | `name`          |                                          |
| Magasin / shops                   | `name`          |                                          |
| TypeÉquipement / equipment_types  | `name`          | Utilisé comme filtre sur les équipements |
| Fabricant / manufacturers         | `name`          | Utilisé comme filtre sur les équipements |
| Équipement / equipments           | `name`          | `description` est trop grand pour être utilisé comme index |

Pour les relations qui ne possèdent pas d’index, nous avons estimé que l’attribut à partir duquel les contraintes sont le plus souvent formulées est la clé primaire de la relation. Il n’est donc pas nécessaire d’y ajouter d’index.

# Normalisation des relations

Comme les relations ont été formulées de façon à inclure le moins de dépendances fonctionnelles possibles au sein de chacune d’entre elles, toutes nos relations répondent aux contraintes de la cinquième forme normale. Une analyse des dépendances fonctionnelles de chacune des relations peut être trouvée en [annexe](Annexe#normalisation-des-relations). Ce haut niveau de normalisation nous a permis de diminuer la redondance, ainsi que de réduire les anomalies de mise à jour, d’insertions et de suppressions.