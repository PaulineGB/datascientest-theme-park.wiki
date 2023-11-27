Pour ce projet, on partira du micro service Theme Park Ride disponible sur le [gitlab](https://gitlab.com/jhiberne/theme-park-ride-gradle).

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

## Pipeline CI/CD

* Effectuer des tests automatisés et des tests d'intégration pour s'assurer que le code fonctionne correctement
* Déployer	le code sur un environnement de production ou de test en utilisant des outils automatisé
* Intégrer le code source dans un environnement de développement centralisé
* Limiter les interruptions de du déploiement/livraison continue (blue/green)
* Collecter	les KPI afin de mesurer l'efficacité et le succès des pratiques DevOps. (Deployment Cycle Time, Deployment Frequency, Deployment Success Rate)

## Supervision

* Configurer des tableaux de bord de surveillance pour suivre des métriques clés	et configurer des alertes pour notifier les problèmes potentiels
* Définir les valeurs seuils et créer des alarmes pertinentes selon les métriques mesurées
* Définir et créer des actions automatiques en réponse à ces alarmes
* Lorsque la console fait apparaître un défaut sur un indicateur, déterminer l’origine du problème
* Régulièrement, rapporter aux développeurs les statistiques de performance de leurs applications en production

## Automatisation

* Créer des templates déclaratifs (YAML) pour déployer l’infrastructure,	les environnements et l’application
* Utiliser les variables d’environnement pour sécuriser les données sensibles et éviter la redondance de template.
* Ces templates seront réutilisable, répétables peut importe l’environnement déployé

![CICDBlog.webp](https://prod-files-secure.s3.us-west-2.amazonaws.com/59366fc7-4e49-4324-936d-8e0604261244/9cabe36d-66a1-4ed3-a235-e5f6a6126e51/CICDBlog.webp)