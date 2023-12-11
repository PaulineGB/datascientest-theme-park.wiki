L'infrastructure choisie pour cette application est une infrastructure AWS.

# 1. Schéma d'implémentation  
# 2. Sécurisation des flux AWS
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


