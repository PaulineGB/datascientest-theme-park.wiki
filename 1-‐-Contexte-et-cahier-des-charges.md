# Contexte

Le contexte de ce projet est un projet d’étude dans le cadre de la formation Datascientest Bootcamp Devops. Dans le but de présenter ce projet pour la validation de la formation Datascientest et la validation de la certification RNCP “Administrateur Système DevOps” RNCP36061.

# Objectifs

L’objectif principal de ce projet est de faire la démonstration pratique de la plupart des éléments techniques appris durant le cursus DevOps.

En particulier :

    Automatiser le déploiement d'une infrastructure et d’une application avec une plateforme
    Gérer des containers et l’orchestration
    Exploiter une solution de supervision

Mais également de tout ou partie des compétences suivantes :

    Automatiser la création de serveurs à l’aide de scripts
    Sécuriser l’infrastructure
    Mettre l’infrastructure en production dans le cloud
    Préparer un environnement de test
    Préparer des tests unitaires avant mise en production
    Gérer les bases de données et le stockage des données
    Définir et mettre en place une solution de supervision (SRE)
    Gérer des environnements et outils multiples
    Définir et mettre en place des statistiques de services

# Périmètre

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

➡️ **Base de données relationnelle**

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

![Design sans titre(1)](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/b217d5d1-017c-48c7-9912-58143a01d023)

# Implémentation

L'implémentation est susceptible d’évoluer suite aux analyses plus poussées à venir concernant la gestion des données en particulier.

![cucd-pipeline](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/61f8ff08-b37f-4139-8bcb-8b1b0581bded)

## Plan

L’objectif de « mise en production » est celui de la soutenance Datascientest.

## Code

Le code ne sera pas modifié ou à la marge.

Le micro-service est en Java et intègre une API REST HTTP. Il utilise Spring qui est un framework open source pour construire et définir l'infrastructure d'une application Java, dont il facilite le développement et les tests. Gradle est utilisé pour la compilation de l’application JAVA et sera conservé.

On utilisera Github pour le versionning du code.

![theme_park_schema](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/c7bd493a-8f03-49b5-b56d-a0cc92e9ea5f)

## Build

Le micro-service sera encapsulé dans des conteneur Docker, les images docker seront hébergées sur github ou AWS.

## Test

Nous utiliserons PMD déjà présent dans le micros-service si cela s’avère pertinent, ou un autre outil plus adapté.

## Release

Nous utiliserons Github Actions.

## Deploy

Nous utiliserons Github Actions.

## Operate

Nous déploierons sur un cluster AWS EKS  avec un Load Balancer AWS et une BD AWS RDS pour assurer la scalabilité et la disponibilité de l’application.

Nous automatiserons le déploiement de l’infrastructure grâce à Cloud formation et des scripts python ou terraform.

![image (2)](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/9a55bc96-0021-4f63-bbb9-0312db92dc77)

## Monitor

Nous utiliserons les capacités de monitoring et de journalisation d’AWS ou des pod Prometheus/Grafana.