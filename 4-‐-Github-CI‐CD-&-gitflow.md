# Gitflow  

Le gitflow mis en place utilise une branche `main` comme branche principale et une branche `dev` comme branche secondaire.
Les nouvelles features ou les fix sont effectués sur des branches individuelles tirées depuis la branche `dev` et font l'objet d'une pull request sur la branche `dev` lorsque le travail est terminé. Une fois par semaine environ, une pull request est effectuée de la branche `dev` vers la branche `main`. Ce merge est protégé et soumis aux reviews de tous les contributeurs du projet. Tant que les reviewers n'ont pas approuvé la pull request, celle-ci ne peut pas être mergée.  

![image](https://github.com/PaulineGB/datascientest-theme-park/assets/78656191/7380c55a-72e5-494d-a855-18ea1bf6d134)

Les branches `main` et `dev` sont protégées contre les suppressions accidentelles.  
  
Les branches de travail sont supprimées automatiquement une fois le merge effectué dans `dev`.
  
La branche `dev` pointe vers l'environnement de dev aussi appelé préprod tandis que la branche `main` pointe vers l'environnement de production.

# CI/CD github actions  
## a. Principes généraux  

Notre pipeline CI/CD se base sur plusieurs workflows github actions qui font appel à des `reusable workflows`. La réutilisation de workflows évite la duplication de code et renforce les bonnes pratiques DevOps. Les workflows réutilisables peuvent être appelés par tous les autres workflows de la pipeline pour effectuer des tâches au niveau des jobs.  
  
Notre pipeline CI/CD utilise également le principe des `artifacts`. Les artifacts github permettent de partager des données d'un job à un autre dans un même workflow. Il s'agit d'un fichier ou d'une collection de fichier. Dans notre projet, l'artifact est le build de l'application après lancement des tests, qui est conservé pour pouvoir être utilisé par les jobs docker et aws par la suite.

## b. Reusable workflows  

Le workflow `reusable-docker-build-push` construit l'image docker à partir de l'artifact buildé au job précédent et pousse cette image docker sur le registery Dockerhub. Nous utilisons les secrets de Github pour stocker les credentials et informations sensibles.  

Le workflow `reusable-deploy` se connecte à AWS grâce à la CLI AWS afin de gérer EKS et lance la commande Helm pour déployer l'application sur l'infrastructure. Là encore, nous utilisons les secrets de Github pour stocker les credentials.

## c. Build & tests  

Le workflow `build-test` nous permet de lancer une base de données de test afin de tester l'application, de builder le `.jar` de l'application pour réaliser ces tests et de s'assurer que l'application fonctionne.

## d. Build, deploy on dev  

Le workflow `build-deploy-dev`est déclenché lorsqu'un merge se fait sur la branche `dev`. Il build et teste l'application. Le résultat de ce job est stocké dans un artifact github. Le workflow appelle ensuite le `reusable-docker-build-push` afin de pousser l'image docker sur Dockerhub. Enfin, le workflow appelle le `reusable-deploy` afin de déployer l'image sur l'infrastructure AWS dans l'environnement de dev et sur l'url de dev grâce au workflow reusable `reusable-deploy`.

## e. Build, deploy on prod  

Le workflow `build-deploy-prdo` est déclenché lorsqu'un merge est fait sur la branche `main`. Il build et teste l'application. Le résultat de ce job est stocké dans un artifact github.  Le workflow appelle ensuite le `reusable-docker-build-push` afin de pousser l'image docker sur Dockerhub. Elle workflow appelle le `reusable-deploy` afin de déployer l'image sur l'infrastructure AWS dans l'environnement de prod et sur l'url de prod.