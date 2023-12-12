L'infrastructure choisie pour cette application est une infrastructure AWS.

# 1. Schéma d'implémentation  
# 2. Sécurisation des flux AWS  

La sécurisation de l'infrastructure AWS est effectuée à plusieurs niveaux.

## a. User group, user IAM et policies

Nous avons mis en place un user group Devops constitué des comptes des trois contributeurs du projets. Nous lui avons attribué deux policies gérées par AWS. De plus, nous avons créé une costumer policy pour que le user group entier dispose des mêmes droits sur EKS. L'ensemble des users et des policies se schématise comme suit :  

![aws security](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/d0a22375-5a06-4c08-9296-028c034c1b1a)

## b. Connexion sécurisée

Les membres du user group Devops ont tous créés une personal access key pour la CLI AWS afin de pouvoir accéder au cluster Kubernetes via SSH.

## c. Infrastructure

Le Load Blancer de l'infrastructure filtre le trafic sur le port 443 uniquement. Les EC2 ne sont pas accessibles depuis l'extérieur hors connexion SSH autorisées par personal access key. Les bases de données RDS ne sont pas accessibles depuis l'extérieur de l'infrastructure : seules les EC2 peuvent s'y connecter.

# 3. Journalisation et monitoring
## a. Journalisation
## b. Monitoring
### Infrastructure
* EKS
> Monitoring des indicateurs système : CPU / RAM /disque.  
* EC2
> Monitoring des indicateurs système : CPU / RAM /disque.  
* RDS
> Monitoring des indicateurs système : CPU / RAM /disque.
* Infrastructure
> Liste des Namespace, liste et état des pods, liste et état des déploiements, liste des services IP. 
> Liste des pods par Node (affichage redondance/haute disponibilité)  
> BD: Nombre de connexions simultanées  
> Load Balancer : suivi du Node Group, état du health check
### Application
> Nombre de requêtes / code retour => Données LB ou application à voir  
> Temps de réponse HTTP  
> Temps de réponse BD  


