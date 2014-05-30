{excerpt}
Plugin Maven2 pour initialiser la base de données.{excerpt}

## Goals
<u>Liste des goals</u> :
* database:drop :supprime tous les objets de la Base de Données
* database:init : initialise la Base de Données de développement en exécutant les scripts SQL définis manuellement et les scripts générés par Datagen. 

{info: title=astuce}On peut forcer le goal database:init à réexécuter l'initialisation de la BDD en supprimant le fichier **DBInit.timestamp** situé dans le répertoire target du module sql de l'application.{info}

* [[database:compare-from-prod|maven-database-plugin - compare-from-prod]]
* database:checkout-from-prod
* [[database:assert-dataserver|maven-database-plugin - assert-dataserver]]
* [[database:init-from-prod|maven-database-plugin - init-from-prod]]


## Changelog

