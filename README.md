# Lab DevOps MLIAEdu · GitHub Actions

[![CI/CD Pipeline](https://github.com/yassineAK3004/ci-cd-lab/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/yassineAK3004/ci-cd-lab/actions/workflows/ci.yml)

Cette API Express illustre comment un test en échec bloque un déploiement simulé.

## Exécution locale

Avec Node.js 18 ou supérieur et npm, exécuter à la racine du dépôt les commandes suivantes.

```sh
npm ci
npm test
npm start
```

| Requête | Statut | Réponse |
| --- | --- | --- |
| [GET /](http://localhost:3000/) | 200 | `{"message":"Hello from CI/CD Lab!"}` |
| [GET /health](http://localhost:3000/health) | 200 | `OK` |

La variable `PORT` permet de remplacer le port 3000. Jest et Supertest testent directement l’application sans lancer manuellement le serveur.

## Pipeline

Le [workflow](.github/workflows/ci.yml) se lance à chaque push sur `main` et pour les pull requests vers toutes les branches. Les dépendances `needs` imposent cet ordre.

1. **build** installe les dépendances avec `npm ci`, vérifie la syntaxe de `app.js` et publie `build-info.txt` avec le numéro d’exécution et la version de Node.js.
2. **test** télécharge cet artefact et teste les deux routes. Sur un push, il vérifie aussi l’empreinte SHA-256 du secret fictif `DEPLOY_TOKEN`. Les pull requests fonctionnent sans secret.
3. **deploy** intervient uniquement après des tests réussis sur un push vers `main`. Il publie `version.txt` avec le SHA du commit et la date UTC. Aucun serveur externe ne reçoit de code.

Les artefacts sont téléchargeables dans le résumé de chaque exécution réussie.

## Débogage de la route de santé

- [Pipeline initial](https://github.com/yassineAK3004/ci-cd-lab/actions/runs/49910193437)
- [Erreur volontaire](https://github.com/yassineAK3004/ci-cd-lab/actions/runs/49910318398) · Dans **test → Run tests**, Jest attend `OK` et reçoit `KO`. Le job **deploy** est ignoré.
- [Correction](https://github.com/yassineAK3004/ci-cd-lab/actions/workflows/ci.yml) · La route renvoie à nouveau `OK`. Le test reste inchangé.
