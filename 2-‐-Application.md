Ce projet est une API (Application Programming Interface) intégrant des tests, codée en Java sur le framwork SpringBoot.  
Il s'agit d'une application de type monolithe : les différents services sont implémentés dans un seul programme. Le code de l'API ne peut fonctionner indépendemment d'une base de données avec une table présentant un modèle précis d'organisation des données.

# Java et Spring Boot  

L'application est codée en Java, un langage informatique de haut niveau, orienté objet, maintenu par la société Oracle. Il s'agit d'un code compilé. Le moteur de production Gradle permet de builder l'application Java et est compatible avec SpringBoot.  

SpringBoot est un framework Java apportant un ensemble d'outils et de composants logiciels organisés en une architecture précise. L'application utilise donc une architecture MVC (Model, View, Controller) classique. Le Model `ThemeParkRide.java` donne les indications sur le format des données tandis que le Controller `ThemeParkRideController.java` indique les actions qui doivent être réalisées lorsque les différentes routes de l'API sont appelées.   

Pour tourner, l'application nécessite donc l'installation de Java, de SpringBoot ainsi que le build du fichier `theme-park-ride-gradle.jar` pour importer les dépendances. Une connexion à une base de données est également nécessaire.

# API et interactions avec la base de données
## a. API
L'application ThemeParkRide possède trois routes et un health check, comme l'indique le schéma suivant :  

![image](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/775c100d-be2a-4148-9f9c-0e35fd254ade)

Les interactions avec la base de données concernent donc majorairement des `GET` (l'application retourne une donnée ou un ensemble de données) et il y a également un `POST` pour enregistrer de nouveaux items en base.  

## b. Format des données et données de départ  

À son lancement, l'application créer une table dans la base de données si celle-ci n'est pas créée. Ce fonctionnement est visible dans les workflows et dans le fichier `application.yml`. À chaque démarrage de l'application, le fichier `ThemeParkRideGradleApplication.java` est chargé pour peupler la table avec trois items.

![image](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/2b4f7b73-47cc-4a4f-9a78-24d1c64a60ee)

Les manèges `Rollercoaster`, `Log flume` et `TeaCups` sont donc créés et visibles lorsqu'on appelle la route `/ride` en `GET`.  

![image](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/ec6aff02-d05f-47c0-b5b2-b23380887205)

# Tests intégrés  

L'application intègre quatre tests afin de vérifier le bon fonctionnement des différentes routes de l'API. Les tests sont lancés au build de l'application grâce à la commande `./gradlew test` et sont écrits dans le fichier `test/java/com/exemple/ThemeParkRideGradleApplicationTests.java`. Ils nécessitent que la base de données soit créée et que la table soit peuplée des données de départ fournies par le code de l'application.  

* Le test appelé par la fonction `getsAllRides()` effectue un `GET` sur la route `/ride` et attend un code de retour 200 (Ok) pour être réussi.  
* Le test appelé par la fonction `getsSingleRide()` effectue un `GET` sur la route `/ride/1` et attend un code de retour 200 indiquant qu'un manège avec l'id 1 est bien enregistré en base de données.  
* Le test appelé par la fonction `returnsNotFoundForInvalidSingleRide()` effectue un `GET` sur la route `/ride/4` et attend un code de retour 404 indiquant que la ressource n'est pas trouvée, ce qui signifie qu'aucun manège avec l'id 4 n'est entré en base.  
* Enfin, le test appelé par la fonction `addsNewRide()` effectue un `POST` sur la route `/ride` et attend un code de retour 200 indiquant que l'insertion en base d'un nouveau manège (avec les données fournies par le test) a bien été réalisée.  

Les tests doivent être lancés et doivent être réussi à chaque build de l'application. C'est-à-dire à chaque merge sur `dev` et sur `main`.