# Gestion de Films

Application web permettant de gérer une collection de films (ajout, modification, suppression, recherche).

## Fonctionnalités
- Ajouter / modifier / supprimer un film
- Rechercher par titre, genre.
- Système de notes/favoris

## Stack technique
- **Backend** : Node.js, Express.js, JWT, bcrypt
- **Base de données** : PostgreSQL
- **Frontend** : React (JSX), JavaScript, HTML, CSS, Vite
- **Outils de développement** : Postman (tests de l'API), pgAdmin (gestion de la BDD), VS Code, Git

## Choix techniques
J’ai évalué l’API OMDb (synopsis en anglais uniquement, images basse résolution, formats de dates incohérents) et envisagé TMDB. J’ai choisi la saisie manuelle dans ma propre base PostgreSQL pour garder la maîtrise des données et travailler la modélisation de A à Z.

**Piste d'évolution** : intégrer une API alternative ou revisiter TMDB si les conditions changent.

## Authentification
L'accès à l'interface d'administration est protégé par un système d'authentification :
- Hashage des mots de passe avec **bcrypt** (jamais stocké en clair)
- Génération d'un **token JWT** lors de la connexion, vérifié à chaque requête sur les routes protégées
- Seuls les utilisateurs authentifiés peuvent ajouter, modifier ou supprimer du contenu

## Captures d'écran
(capture d'écran à venir)
