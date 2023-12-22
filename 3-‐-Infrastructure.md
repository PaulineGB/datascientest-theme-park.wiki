L'infrastructure choisie pour cette application est une infrastructure AWS.

# 1. Schéma d'implémentation & budget  
## a. Implémentation  

![image (2)](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/9a55bc96-0021-4f63-bbb9-0312db92dc77)

L'infrastructure est déployée entièrement dans le cloud AWS. Elle utilise des services managés par AWS pour des raisons de simplicité de la mise à l'échelle, de rapidité de mise en œuvre, de sécurisation, ...  

Elle est composée des éléments suivants :  
- Répartition de charge : assurée par un Network Load Balancer qui réparti le trafic entrant sur le port 443 vers les pods traefik dans le cluster EKS.  
- Cluster EKS : cluster kubernetes avec des noeuds répartis dans deux AZ et des mécanismes de montée en charge automatique pour assurer la disponibilité et l’adaptation au trafic.  Ce cluster contient en particuliers les pod suivants :  
> traefik : gestion de l'ingress vers les pods applicatifs, gestion du SSL.  
> cert-manager : pour la gestion des certificats SSL.  
> cloudwatch : pour la remontée de journaux et métriques vers AWS.  
> les pods de l'application.  
- Base de données RDS 

La haute disponibilité du service est principalement assurée par l'utilisation de service managés AWS qui fournissent un haut niveau de disponibilité et par la redondance des noeuds et des pods kubernetes sur 2 AZ. Pour des raisons de coûts la base de données n'est pas répliquées sur deux AZ mais cela reste possible pour améliorer encore un peu plus la tolérance à la panne du service.

## b. Budget  

Pour cette infrastructure sur le provider AWS, le budget prévisionnel par mois est le suivant :  
> RDS : 15 USD  
> EKS master/control plane : 75 USD  
> EC2 t2micro x 2 : 12 USD  
> Load balancer : 20 USD  
> Cloud Watch : 5 USD  

**TOTAL : 139 USD/mois**

# 2. Sécurisation des flux AWS  

La sécurisation de l'infrastructure AWS est effectuée à plusieurs niveaux.

## a. User group, user IAM et policies

Nous avons mis en place un user group Devops constitué des comptes des trois contributeurs du projets. Nous lui avons attribué deux policies gérées par AWS. De plus, nous avons créé une costumer policy pour que le user group entier dispose des mêmes droits sur EKS. L'ensemble des users et des policies se schématise comme suit :  

![aws security](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/d0a22375-5a06-4c08-9296-028c034c1b1a)

## b. Connexion sécurisée

Les membres du user group Devops ont tous créés une personal access key pour la CLI AWS afin de pouvoir accéder au cluster Kubernetes via SSH.

## c. Infrastructure

Le Load Balancer de l'infrastructure filtre le trafic sur le port 443 uniquement. Les EC2 ne sont pas accessibles depuis l'extérieur hors connexion SSH autorisées par personal access key. Les bases de données RDS ne sont pas accessibles depuis l'extérieur de l'infrastructure : seules les EC2 peuvent s'y connecter.

# 3. Base de données  

La base de données est protégée contre une suppression accidentelle dès sa création. Des sauvegardes automatiques ont été implémentées à raison d'une par jour, sur un créneau horaire de nuit, avec une période de rétention de 7 jours. Les snapchots (nom donné par AWS aux sauvegardes peuvent être restaurées sur la base existante ou bien lors de la création d'une nouvelle base .Le delai de remise en condition opérationnelle est estimé au temps nécessaire à la création d'une base RDS sur AWS à compter de la prise en charge de l'alarme implémentée par le monitoring, avec des données datant d'au maximum 24H. Ce qui nous semble acceptable dans le cadre d'une gestion de manèges de parc d'attraction.

# 4. Journalisation et monitoring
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
> Nombre et état des pods d'infrastructures (traefik, kube-system, cloudwatch, ...) et répartition par nœud.  
> Nombre et état des services (clusterIP, cloudwatch-agent,...).   
> Liste des pods par Node (affichage redondance/haute disponibilité)  
> Base de données : Nombre de connexions simultanées  
> Load Balancer : nombre de nœuds opérationnels
### Application
> Nombre et état des pods applicatifs et répartition par nœud.  
   
L'application ne fourni pas de journaux ou de métriques sur les requêtes http traitées, les codes retours, temps de réponse applicatif et temps de réponse de la base de données. Il n'a donc pas été possible de mettre en place des indicateurs sur le comportement de l'application vu de l'utilisateur. Mais une évolution du code de l'application pour lui faire générer ces métriques combinée à Cloudwatch permettrait d'y pallier. 



