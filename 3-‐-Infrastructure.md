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
Pour accéder aux journaux et aux métriques de l'infrastructure et de l'application nous avons choisi de nous appuyer sur la fonctionnalité Cloudwatch de AWS. Cela nous a permis d'avoir rapidement une solution de journalisation et de monitoring opérationnelle et efficace pour un investissement quasi nul en terme de charge de travail. Cette fonctionnalité est entièrement gérée par AWS et permet de centraliser et de traiter les journaux et métriques, les afficher sous forme de "dashboard" et de mettre en place des alarmes sur dépassement de seuil ou l'occurrence d’événements ou de messages spécifiques dans les journaux.  
Les alarmes peuvent être envoyées par mail pour alerter. Mais également déclencher des règles d'autoscaling pour provoquer une augmentation ou une diminution de capacité.   
Pour la remontée des journaux et des métriques du cluster K8S et de ses noeuds, il est nécessaire d'installer cloudwatch-agent et fluent-bit sur les noeuds K8S.  
## a. Journalisation
Les journaux sont accessibles dans la console AWS dans la section Cloudwatch/logs dans 4 "log groups" différents :  
> application : journaux applicatif des pods (ThemeParkRide mais aussi Cloudwatch-agent, traefik, coredns, cert-manager,....). On trouvera ici entre autres les journaux applicatifs de l'application ThemeParkRide.  
> dataplane :  journaux applicatifs du "control plane" K8S (kubelet, kube-proxy, containerd).  
> host : journaux applicatifs des noeuds du cluster K8S.  
> performance : journaux des requêtes Cloudwatch faites sur les noeuds du cluster K8S.  
En plus de pouvoir les consulter et faire des recherches dans ces journaux, il est possible de faire des graphiques et mettre en place des alarmes sur des messages spécifiques comme un message indiquant le démarrage de l'application.

## b. Monitoring
La consultation des métriques est possible dans la console AWS, en particulier dans les sections CloudWatch/Metrics et Insights/Container Insights. Des Dashboards ont été mis en place pour faire le suivi des métriques suivantes et positionner des alarmes sur certains indicateurs :   
### Infrastructure
* EKS
> Monitoring des indicateurs système : CPU / RAM / disque / utilisation réseau.  
* EC2
> Monitoring des indicateurs système : CPU / RAM / disque / utilisation réseau.  
* RDS
> Monitoring des indicateurs système : CPU / RAM / disque.
* Infrastructure
> Nombre et état des nœuds K8S.   
> Nombre et état des pods d'infrastructures (traefik, kube-system, cloudwatch, ...)
> Nombre et état des services IP. 
> Liste des pods par Node (affichage redondance/haute disponibilité)  
> Base de données : Nombre de connexions simultanées  
> Load Balancer : nombre de nœuds opérationnels
### Application
> Nombre de requêtes / code retour => Données LB ou application à voir  
> Temps de réponse HTTP  
> Temps de réponse BD  


