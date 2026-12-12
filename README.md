# Projet Conteneurisation – Application web

Application web de catalogue de films avec environ 1 million de films issus de TMDB, conteneurisée avec **Docker** et déployée sur **Kubernetes** (Minikube).
Projet réalisé dans le cadre du l'UE CRV (Master 1).

## Auteurs

Projet réalisé par Loïc Huang, Inès Harraoui, Qinghui Lin.

## Fonctionnalités

- Affichage du catalogue sous forme de grille d'affiches.
- Recherche de films par titre
- Page de détail d'un film : affiche, note et nombre de votes, date de sortie, durée, synopsis, genres.
- Les films pour adultes et ceux sans affiche sont exclus du catalogue.

## Stack technique

- Frontend : Vue 3 
- Backend : Python, FastAPI,
- Base de données : PostgreSQL 
- Données : [TMDB Movies Dataset (Kaggle)](https://www.kaggle.com/datasets/asaniczka/tmdb-movies-dataset-2023-930k-movies) |
- Conteneurs : Docker, Docker Compose 
- Orchestration : Kubernetes (Minikube), Ingress NGINX, HPA 
- CI : GitHub Actions (`.github/workflows`) |

## Architecture des services

- Le frontend (`frontend`) : C'est l'interface visuelle du site, développée avec Vue.js. Elle est distribuée aux utilisateurs par le serveur web Nginx sur le port 80 (accessible depuis l'extérieur via le port 3000).
- Le backend (`backend`): C'est l'API REST développée avec FastAPI qui gère le traitement des données, les règles de fonctionnement de l'application et les requêtes (port 8000),
- La base de données (`db`) : C'est un serveur PostgreSQL qui stocke les informations des films et communique sur le port 5432.

Les trois services communiquent via le réseau `film-net` ou via les Services Kubernetes (`db`, `backend`, `frontend`). Les données PostgreSQL sont conservées dans le volume `postgres_data` et les identifiants de la base sont fournis par un Secret Kubernetes (`variable`), créé à partir du fichier `.env`.

## Structure du projet

- .github/workflows/ - Contient les pipelines GitHub Actions pour l'automatisation (CI/CD).
-  app/frontend/ - Application Vue.js (composants MovieCard, MovieList, SearchBar, vues Films, FilmDetail et styles CSS) accompagnée de son Dockerfile pour le déploiement avec Nginx.
- app/backend/ - Code de l'API FastAPI (main.py), dépendances (requirements.txt) et Dockerfile.
- app/backend/DB/ - Dockerfile et script SQL (init.sql) permettant de créer et remplir la table films dans PostgreSQL.
- minikube_config/ - Manifestes Kubernetes pour déployer l'architecture complète : déploiements et services (db.yaml, backend.yaml, frontend.yaml), configuration Nginx (configmap.yaml), routage HTTP vers projet.crv (ingress.yaml) et autoscaling du backend (hpa.yaml).
- docker-compose.yml - Permet de construire les images et lancer l'ensemble des services en local.
- run_linux.sh / run_mac.sh / stop.sh - Scripts automatisés pour démarrer ou arrêter l'environnement selon le système d'exploitation.
- .env - Fichier à créer à la racine pour définir les variables d'environnement (POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB, DATABASE_URL).

## Prérequis

- Docker
- Minikube
- Kubernetes (kubectl)
- Être connecté à internet pour pouvoir importer les données de la TMDB

## Configuration

Créer un fichier `.env` à la racine du projet :

```env
POSTGRES_USER=user                                              # L'utilisateur crée au démarrage 
POSTGRES_PASSWORD=password                                      # Mot de passe associé a l'utilisateur
POSTGRES_DB=liste_movies                                        # Nom de la base de données qui sera crée automatiquement au démarrage
DATABASE_URL=postgresql://user:password@db:5432/liste_movies    # L'adresse de connexion utilisée par le backend FastAPI pour retrouver la base de données
```


## Lancement

### Linux

```bash
chmod +x run_linux.sh
./run_linux.sh
```
L'application est alors accessible sur : **http://projet.crv**

### macOS

```bash
chmod +x run_mac.sh
./run_mac.sh
```
L'application est alors accessible sur : **http://localhost:8080**

Le premier démarrage peut prendre du temps (environ 1 minute), la base importe le dataset complet (plusieurs centaines de milliers de films) et crée un index de recherche. Tant que PostgreSQL n'est pas prêt, la page peut afficher une erreur ou une liste vide. 

## Arrêt

```bash
./stop.sh
```

## API du backend

Le backend FastAPI fournit une API permettant au frontend de récupérer les données des films. De plus via l'Ingress, toutes les routes sont préfixées par `/api` (le préfixe est retiré avant d'atteindre FastAPI). Les listes (`/films` et `/search`) ne renvoient pas les films pour adultes et sans images.


## Base de données

L'image `db` utilise une construction en multi-stage :

1. Tout d'abord on crée une image temporaire qui a la bibliothèque `python:3.11-slim` pour télécharger et décompresser le dataset TMDB (`TMDB_movie_dataset_v11.csv`)
2. Ensuite l'image finale récupère le CSV et le script `init.sql` dans `/docker-entrypoint-initdb.d/`. Le script est exécutés automatiquement au premier démarrage.

Le script `init.sql` :

1. importe le CSV dans une table temporaire `films_staging` ;
2. convertit les chaînes vides en `NULL` ;
3. crée la table finale `films` (clé primaire `id`, `release_date` en `DATE`) ;
4. insère les films sans doublons (`DISTINCT ON (id)`) ;
5. supprime la table temporaire ;
6. Optimise les recherches de titres en activant l'extension pg_trgm et en ajoutant un index de recherche rapide sur la colonne title

Colonnes principales de `films` : `id`, `title`, `overview`, `release_date`, `runtime`, `vote_average`, `vote_count`, `genres`, `poster_path`, `popularity`, `adult`, etc.

Le script ne s'exécute que si le répertoire de données est vide. Pour réimporter les données avec Docker Compose, supprimez le volume : `docker compose down -v`.

## Autoscaling (HPA)

Le fichier `hpa.yaml` définit un HorizontalPodAutoscaler sur le backend, il y a minimum 1 pod et au maximum 5 pods. Un nouveau pod est crée lorsque l'utilisation du CPU atteint 20 % en moyenne.


