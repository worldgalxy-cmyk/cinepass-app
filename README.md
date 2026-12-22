# CinéPass — Application

Site de réservation de places de cinéma, réalisé dans le cadre de la formation **DWWM** chez EPIE Formation.

## Liens du projet

- **Trello (suivi agile)** : https://trello.com/b/1ygBwmqK/projet-docker
- **Figma (maquettes UI/UX)** : https://www.figma.com/design/tauqM8NvamVdTJJfSrGOlC/Maquettage-CinéPass

## Prérequis

- Git
- Docker Desktop (avec WSL2 sous Windows)

## Installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/worldgalxy-cmyk/cinepass-app.git
cd cinepass-app

# 2. Créer le fichier d'environnement à partir du modèle
cp .env.example .env
# puis changer le mot de passe dans .env

# 3. Lancer les conteneurs
docker compose up -d
```

La page d'attente est ensuite disponible sur **http://localhost:8080**.

## Commandes utiles

| Action | Commande |
|---|---|
| Voir les conteneurs | `docker compose ps` |
| Voir les logs | `docker compose logs -f` |
| Arrêter | `docker compose down` |
| Se connecter à la base | `docker exec -it cinepass-db psql -U cinepass -d cinepass_db` |

## Architecture

| Service | Image | Rôle |
|---|---|---|
| `web` | `nginx:alpine` | Sert le dossier `./public` sur le port 8080 |
| `db` | `postgres:16-alpine` | Base de données isolée dans le réseau interne `projet-net`, données conservées dans le volume `pg_projet_data` |

## Branches Git

- `main` : version stable
- `dev` : branche d'intégration
- `feat/...` : une branche par fonctionnalité, fusionnée dans `dev`

Les messages de commit suivent la norme **Conventional Commits** (`feat:`, `docs:`, `chore:`…).