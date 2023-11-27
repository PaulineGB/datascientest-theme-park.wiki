Pour ce projet, on partira du micro service Theme Park Ride disponible sur ce [repo gitlab](https://gitlab.com/jhiberne/theme-park-ride-gradle).

Il s’agit d’un micro-service susceptible d’être intégré dans une application plus importante. Ce micro-service est écrit en java et propose une API REST sur HTTP. Le code de l’application ne sera pas modifié ou de façon minimale si nécessaire. Il s’agira donc d’appliquer la méthodologie DevOps à ce micro-service.

## Infrastructure

* Mise en place d’un repository git
* Conteneurisation de l’application
* Choix des composants d'infrastructure de votre application (Front, back, BDD..)
* Gestion du réseau et des ports de connexion
* Sécurisation avec des protocoles chiffrés
* Architecture sur plusieurs serveurs ou instances : haute disponibilité
* Gestion des sauvegardes, recovery disaster

## Gestion des données

* Choisir la solution technique de stockage de données selon l’application
* Créer la base de données si besoin pour stocker les données de l’application
* Programmer la sauvegarde des données de l’application
* Mettre en place les droits d’accès
* Ingestion des données dans l’application
* Consommation par les utilisateurs
* Gestion des logs

[➡️](https://emojiterra.com/fr/fleche-droite/) Base de données relationnelles

La base de données choisie est une base de données relationnelle mysql, elle comporte une table pour stocker les différents manèges et leurs caractéristiques. Dans un futur de l’application, nous pourrons imaginer une table supplémentaire pour gérer les crédentials des sessions users (fonctionnalité optionnelle non ajoutée au cahier des charges pour l’instant).

![Capture d'écran 2023-11-27 152738](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/2b456e51-cba7-4197-be13-03ba28d0b2b6)

## Pipeline CI/CD

* Effectuer des tests automatisés et des tests d'intégration pour s'assurer que le code fonctionne correctement
* Déployer le code sur un environnement de production ou de test en utilisant des outils automatisé
* Intégrer le code source dans un environnement de développement centralisé
* Limiter les interruptions de du déploiement/livraison continue (blue/green)
* Collecter les KPI afin de mesurer l'efficacité et le succès des pratiques DevOps. (Deployment Cycle Time, Deployment Frequency, Deployment Success Rate)

## Supervision

* Configurer des tableaux de bord de surveillance pour suivre des métriques clés et configurer des alertes pour notifier les problèmes potentiels
* Définir les valeurs seuils et créer des alarmes pertinentes selon les métriques mesurées
* Définir et créer des actions automatiques en réponse à ces alarmes
* Lorsque la console fait apparaître un défaut sur un indicateur, déterminer l’origine du problème
* Régulièrement, rapporter aux développeurs les statistiques de performance de leurs applications en production

## Automatisation

* Créer des templates déclaratifs (YAML) pour déployer l’infrastructure, les environnements et l’application
* Utiliser les variables d’environnement pour sécuriser les données sensibles et éviter la redondance de template.
* Ces templates seront réutilisable, répétables peut importe l’environnement déployé

![ci-cd](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/5116bb06-810b-48d3-928f-a1ecc71ef9c8)
