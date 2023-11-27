L'implémentation est susceptible d’évoluer suite aux analyses plus poussées à venir concernant la gestion des données en particulier.

![Pipeline CICD.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/59366fc7-4e49-4324-936d-8e0604261244/826b933c-c9b0-4eb2-84c6-fd76ae288d24/Pipeline_CICD.png)

## Plan

L’objectif de « mise en production » est celui de la soutenance Datascientest.

## Code

Le code ne sera pas modifié ou à la marge.

Le micro-service est en Java et intègre une API REST HTTP. Il utilise Spring qui est un framework open source pour construire et définir l'infrastructure d'une application Java, dont il facilite le développement et les tests. Gradle est utilisé pour la compilation de l’application JAVA et sera conservé.

On utilisera Github pour le versionning du code.

![theme_park_schema.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/59366fc7-4e49-4324-936d-8e0604261244/96e3907e-a2b0-4abc-ae21-88edde7bd26f/theme_park_schema.png)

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

![image (2).png](https://prod-files-secure.s3.us-west-2.amazonaws.com/59366fc7-4e49-4324-936d-8e0604261244/f63ef2fb-0a97-410c-bebf-c22bdbb7643c/image_(2).png)

## Monitor

Nous utiliserons les capacités de monitoring et de journalisation d’AWS ou des pod Prometheus/Grafana.