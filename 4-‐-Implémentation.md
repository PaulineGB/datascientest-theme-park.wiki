L'implémentation

![Design sans titre](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/7b83dbc0-fe92-41e6-a01a-653fa7776095)
on est susceptible d’évoluer suite aux analyses plus poussées à venir concernant la gestion des données en particulier.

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