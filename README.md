# Gestionnaire de tâches — groupe-04-taches
## Description
Application web de suivi de tâches utilisable dans un navigateur.
Elle est développée dans le cadre de l'épreuve pratique
« Fondements du DevOps et Gestion de versions » (UIYA, Licence 2).
## Fonctionnalités
- Ajouter une tâche avec le bouton « Ajouter ».
- Ignorer les champs vides (aucune tâche vide n'est créée).
- Barrer une tâche en cliquant dessus.
- Afficher le nombre exact de tâches restantes.
## Technologies utilisées
- HTML (structure de la page)
- CSS (mise en forme)
- JavaScript (comportement)
- Git et GitHub (gestion de versions et travail collaboratif)
- Visual Studio Code (éditeur)
## MEMBRE
ANO KOUAO CHRIST EMMANUEL 
## Ouvrir et tester l'application
1. Télécharger ou cloner le dépôt sur son ordinateur.
2. Ouvrir le fichier index.html dans un navigateur (double-clic).
3. Saisir une tâche et cliquer sur « Ajouter ».
4. Cliquer sur une tâche pour la barrer, puis lire le compteur.
## Répartition des rôles
| Rôle | Contenu | Branche | Fichier |
|--------|------|---------|---------|
| M1 | HTML | feature-html | index.html |
| M2 | CSS | feature-css | style.css |
| M3 | JavaScript | feature-js | script.js |
| M4 | Intégration | feature-readme | README.md |
## Processus collaboratif Git et GitHub
1. Chaque partie (HTML, CSS, JavaScript, README) a sa propre branche feature-*.
2. Personne ne commite directement sur main.
3. Chaque branche est publiée avec git push -u origin <branche>.
4. Chaque modification passe par une Pull Request vers main.
5. Le responsable (M4) relit le code (onglet Files changed), laisse des
 commentaires de revue, puis fusionne dans l'ordre HTML, CSS, JavaScript.
6. Il met ensuite à jour main en local et vérifie l'application.
Note : projet réalisé seul, à la demande de l'enseignant. Les 4 rôles ci-dessus sont tenus par le même étudiant ANO KOUAO CHRIST EMMANUEL
## Intégration continue (CI)
![CI](https://github.com/kouaochristemmanuelano-code
/groupe-04-taches/actions/workflows/ci.yml/badge.svg)
À chaque push et pull request, GitHub Actions vérifie la structure du
projet avec le script tests/verifier.php.
## Docker
Construire et lancer l'application avec Docker Compose :
 docker compose up -d --build
Puis ouvrir http://localhost:8080 dans le navigateur.
Pour arrêter l'application :
 docker compose down

