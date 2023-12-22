# Gitflow  

Le gitflow mis en place utilise une branche `main` comme branche principale et une branche `dev` comme branche secondaire.
Les nouvelles features ou les fix sont effectués sur des branches individuelles tirées depuis la branche `dev` et font l'objet d'une pull request sur la branche `dev` lorsque le travail est terminé. Une fois par semaine environ, une pull request est effectuée de la branche `dev` vers la branche `main`. Ce merge est protégé et soumis aux reviews de tous les contributeurs du projet.  
  
Les branches `main` et `dev` sont protégées contre les suppressions accidentelles. Les branches de travail sont supprimées automatiquement une fois le merge effectué dans `dev`.
  
La branche `dev` pointe vers l'environnement de dev ou de préprod tandis que la branche `main` pointe vers l'environnement de production.

# CI/CD