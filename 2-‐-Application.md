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

À son lancement, l'application créer une table dans la base de données si celle-ci n'est pas créée. Ce fonctionnement est visible dans les workflows et dans le fichier `application.yml`. Si la table n'est pas créée, le fichier `ThemeParkRideGradleApplication.java` est alors chargé pour peupler la table avec trois items.

![image](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/b43cc6b6-acde-4707-9fb9-0d671139076c)

Les manèges `Rollercoaster`, `Log flume` et `TeaCups` sont donc créés et visibles lorsqu'on appelle la route `/ride` en `GET`.  

![image](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/fcae0f1f-4db7-413c-8151-fae04a2a6447)

# Tests intégrés  

L'application intègre quatre tests afin de vérifier le bon fonctionnement des différentes routes de l'API.