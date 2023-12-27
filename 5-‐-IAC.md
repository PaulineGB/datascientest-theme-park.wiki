# Sauvegarde de l'état de l'infrastructure sur AWS:
 Nous avons choisi de sauvegarder l'état de notre infrastructure dans un bucket S3 d'AWS. Ce choix nous permet d'avoir un état commun pour l'ensemble du projet. Nous ne pouvions avoir pour chacun des membres de l'équipe un état local visible que par lui après une modification sur un des fichier Terraform.
 Nous avons choisi de créer le s3 bucket via la console plutôt que via Terraform qui nous obligeait à le faire de toute manière avant le déploiement du premier déploiement de notre infrastructure.
Au début de notre projet, pour des raisons de coûts, nous avions opté pour une seule et même architecture pour les environnements de dev-test et de prod.

# Dépploiement de l'infrastruture:
Les différents fichiers Terraform sont organisés en trois blocs fonctionnels: réseau, eks, rds. Nous les avons organisés par dossier que l'on ppeut trouver 