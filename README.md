# TechNova Attrition API
![CI/CD](https://github.com/Florentgs/technova-attrition-api/actions/workflows/ci.yml/badge.svg)

Mise en production d'un modèle de machine learning qui prédit le risque de démission des employés de TechNova Partners.

Le modèle est un CatBoost entraîné sur les données RH de 1 470 employés (SIRH, évaluations annuelles et sondage interne). Sur le jeu de test, il détecte 79 % des départs avec un seuil de 0,36.

## Installation

Il faut avoir Git et uv installés.

    git clone https://github.com/Florentgs/technova-attrition-api.git
    cd technova-attrition-api
    uv sync

Sans uv : `pip install -r requirements.txt`.

## Entraîner le modèle

    uv run python -m scripts.train

Le modèle est enregistré dans `models/model.cbm`, et ses informations (version, seuil, colonnes, résultats sur le test) dans `models/model_info.json`.

## Lancer les tests

    uv run pytest --cov=app

## Lancer l'API

Créer un fichier `.env` à la racine (voir `.env.example`) avec une clé d'API :

    API_KEY=votre_cle

Puis lancer le serveur :

    uv run uvicorn app.main:app --reload

La documentation interactive (Swagger) est disponible sur http://127.0.0.1:8000/docs.

## Routes

- `GET /health` : vérifie que l'API fonctionne et donne la version du modèle (sans authentification).
- `POST /predict` : renvoie la probabilité de départ d'un employé à partir de ses données, et indique s'il est à risque (probabilité supérieure au seuil de 0,36).
- `POST /employes` : ajoute un employé dans la base. Le modèle n'est pas réentraîné : l'employé servira au prochain entraînement.

## Authentification et sécurité

Les routes `/predict` et `/employes` demandent une clé d'API, envoyée dans l'en-tête `X-API-Key`. Sans clé valide, l'API répond 401. Dans Swagger, la clé se renseigne avec le bouton **Authorize**.

La clé est stockée dans le fichier `.env`, qui n'est pas versionné (il est dans le `.gitignore`).

Les données envoyées sont vérifiées par Pydantic (types, bornes, valeurs autorisées, cohérence des anciennetés). En cas d'erreur, l'API répond 422 en indiquant le champ concerné.

Exemple d'appel avec curl :

    curl -X POST http://127.0.0.1:8000/predict -H "X-API-Key: votre_cle" -H "Content-Type: application/json" -d @exemples/employe.json

## Base de données

La base PostgreSQL contient deux tables :

- `employes` : données RH des employés (fichiers d'origine et employés ajoutés par l'API), utilisées pour entraîner le modèle ;
- `predictions` : chaque appel au modèle, avec les données envoyées, la probabilité, le résultat, le seuil et la version du modèle.

```mermaid
erDiagram
    EMPLOYES {
        int id_employee PK
        float revenu_mensuel
        string poste
        int annees_dans_l_entreprise
        string heure_supplementaires
        int a_quitte_l_entreprise "1 parti, 0 reste, vide si inconnu"
        string source "fichier ou api"
        datetime date_ajout
    }
    PREDICTIONS {
        int id PK
        datetime date_prediction
        json donnees_entree "donnees envoyees a /predict"
        float probabilite_depart
        bool risque_depart
        float seuil
        string version_modele
    }
```

La liste complète des colonnes est dans `app/database.py`.

Création de la base, de l'utilisateur de l'API et insertion des employés (renseigner d'abord `DATABASE_URL` et `ADMIN_DATABASE_URL` dans `.env`) :

    uv run python -m scripts.create_db

L'API se connecte avec un utilisateur qui peut seulement lire et ajouter des lignes. Les identifiants de connexion sont dans `.env`, non versionné.

Exemples de requêtes et export des prédictions dans `exemples/predictions.csv` :

    uv run python -m scripts.requetes

Réentraîner le modèle à partir de la base (employés dont on sait s'ils sont partis ou restés) :

    uv run python -m scripts.train --base

## Déploiement

L'API est déployée en local. Sur une nouvelle machine :

1. Installer Git, uv et PostgreSQL.
2. Cloner le dépôt et lancer `uv sync`.
3. Créer le fichier `.env` à partir de `.env.example` (clé d'API et connexions à la base).
4. Créer la base : `uv run python -m scripts.create_db`.
5. Lancer l'API : `uv run uvicorn app.main:app`.

La route `/health` indique la version du modèle et l'environnement (variable `APP_ENV`, `local` par défaut).

## Intégration et déploiement continus

Le pipeline GitHub Actions est décrit dans `.github/workflows/ci.yml` :

- à chaque push et à chaque pull request vers `main`, les tests sont lancés et le rapport de couverture est publié (artefact `rapport-couverture`) ;
- une pull request ne peut être fusionnée dans `main` que si les tests passent ;
- après les tests, l'application est déployée dans l'environnement correspondant, puis vérifiée (`/health`, une prédiction, un appel refusé sans clé) :
  - branche `feature/...` : environnement `dev` ;
  - branche `main` : environnement `test` ;
  - tag `v...` : environnement `prod`, après validation manuelle.
- si la vérification réussit, le pipeline publie le paquet de l'application (code, modèle, dépendances figées) en artefact `application-dev`, `application-test` ou `application-prod`, prêt à être installé.

Chaque environnement a sa propre clé d'API, stockée dans les secrets GitHub (`API_KEY`). Les mots de passe de la base (`POSTGRES_PASSWORD`, `DB_PASSWORD`) sont aussi des secrets : aucun secret n'est écrit dans le code.

## Documentation du modèle

Données, variables, performances, limites et protocole de mise à jour : [docs/modele.md](docs/modele.md).

## Organisation du dépôt

- une branche `feature/...` par fonctionnalité, fusionnée dans `main` par pull request ;
- un tag par version : `v0.1.0` (modèle), `v0.2.0` (API), `v0.3.0` (base de données), `v1.0.0` (CI/CD et documentation).