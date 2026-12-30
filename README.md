# Web_Projects

[![Technologies : PHP, Docker](https://img.shields.io/badge/tech-PHP%20%7C%20Docker-blue)](#)
[![Licence : MIT](https://img.shields.io/badge/licence-MIT-green)](LICENSE)
[![Site en ligne](https://img.shields.io/badge/site-en%20ligne-2ea44f)](https://web-projects-psi-nine.vercel.app)
[![Dernier commit](https://img.shields.io/github/last-commit/Anix-123/Web_Projects?label=mise%20%C3%A0%20jour)](https://github.com/Anix-123/Web_Projects/commits/main)

Projets web en PHP, réunis dans un seul dépôt.

## Projet : site_global

Site PHP organisé en MVC (modèles, vues, contrôleurs), avec un `Dockerfile` pour le lancer facilement.

### Structure

```
site_global/
├── assets/         fichiers statiques (CSS, images, scripts)
├── controllers/    logique des pages
├── models/         accès aux données et requêtes SQL
├── views/          vues HTML
├── config.php      configuration
├── index.php       point d'entrée
└── Dockerfile
```

### Lancer le projet

Avec Docker (le serveur PHP écoute sur le port 10000 dans le conteneur) :

```bash
docker build -t web-projects site_global
docker run --rm -p 8080:10000 web-projects
```

Ouvrir ensuite http://localhost:8080.

Démo en ligne : https://web-projects-psi-nine.vercel.app

## License

MIT — voir [LICENSE](LICENSE).
