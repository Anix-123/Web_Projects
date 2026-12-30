# Web_Projects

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

Avec Docker :

```bash
docker build -t web-projects site_global
docker run --rm -p 8080:80 web-projects
```

Ouvrir ensuite http://localhost:8080.

Démo en ligne : https://web-projects-psi-nine.vercel.app

## Licence

MIT — voir [LICENSE](LICENSE).
