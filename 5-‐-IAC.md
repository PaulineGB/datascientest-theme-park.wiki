# Sauvegarde de l'état de l'infrastructure sur AWS:
 Nous avons choisi de sauvegarder l'état de notre infrastructure dans un bucket S3 d'AWS. Ce choix nous permet d'avoir un état commun pour l'ensemble du projet. Nous ne pouvions avoir pour chacun des membres de l'équipe un état local visible que par lui après une modification sur un des fichier Terraform.
 Nous avons choisi de créer le s3 bucket via la console plutôt que via Terraform qui nous obligeait de toute manière à le faire  avant le  du premier déploiement de l'infrastructure.
Au début de notre projet, pour des raisons de coûts, nous avions opté pour une seule et même architecture pour les environnements de dev-test et de prod.

# Déploiement de l'infrastruture:
Les différents fichiers Terraform sont organisés en trois blocs fonctionnels:  EKS, réseau, RDS. Leurs 3 dossiers respectifs se situent dans le dossier .terraform-iac à la racine du projet.
###  Module ou dossier eks:
L'approvisionnement du cluster se fait principalement dans le fichier main.tf dans lequel on retrouve:
- le provider kubernetes et le module eks pour la création du groupe de noeuds, le type et le nombre de workers et les utilisateurs autorisés sur le cluster.
- le provider helm pour l'installation du chart cert-manager.
Dans ce même dossier, on trouve les fichiers yaml du clusterissuer et de traefik et les variable du fichier main.tf.
###  Module network:
- on retrouve dans le fichier main.tf, la déclaration du vpc avec son nom , les réseaux , leur type et le range des adresses IP.
- la déclaration du load balancer, avec en outre , ses listeners et ses groupes de sécurité.
### Module rds:
- le module rds avec la déclaration du moteur de bases de données, le nom et mdp du root user, la création d'un réseau BD.
- le module rds_sg pour la création d'un groupe de sécurité avec des règles d'ingress et d'egress.
