# AvisCompare — Data Engineering & Intelligence Artificielle

## Présentation du projet

AvisCompare est une plateforme d'aide à la décision d'achat de produits électroniques reposant sur la collecte, le traitement et l'analyse des avis clients.

Ce projet académique couvre les différentes étapes du cycle de vie des données, de leur collecte à leur exploitation dans une application intégrant un service d'intelligence artificielle.

## Objectifs

- Collecter des données provenant de plusieurs sources.
- Nettoyer, normaliser et fiabiliser les données.
- Concevoir un pipeline d'intégration de données.
- Structurer et stocker les données dans PostgreSQL.
- Exploiter le traitement automatique du langage naturel pour analyser les sentiments.
- Exposer les données et les résultats d'analyse via une API REST.
- Automatiser les tests et la livraison de l'application.

## Résultats clés

| Indicateur | Résultat |
|---|---:|
| Produits importés | 15 977 |
| Avis clients importés | 19 995 |
| Total des produits et avis importés | 35 972 |
| Catégories de sentiments | 3 |
| Incidents CI/CD diagnostiqués et résolus | 4 |

## Architecture technique

```text
Sources de données
Scraping + Dataset + API de taux de change
                    ↓
Collecte et traitement des données
                    ↓
Nettoyage, normalisation et validation
                    ↓
Base de données PostgreSQL
                    ↓
API REST FastAPI
         ┌──────────┴──────────┐
         ↓                     ↓
  Services Data         Analyse NLP
         └──────────┬──────────┘
                    ↓
            Interface Vue 3
```

## Principales réalisations

### Data Engineering

- Collecte de données issues de sources multiples.
- Nettoyage et normalisation des données Amazon.
- Validation de la qualité des données.
- Transformation et intégration des données.
- Modélisation d'une base de données relationnelle.
- Automatisation de l'import des produits et des avis.
- Mise en place de contraintes d'intégrité dans PostgreSQL.

### Intelligence Artificielle et NLP

- Intégration d'un modèle multilingue pré-entraîné.
- Analyse automatique des sentiments des avis clients.
- Classification des sentiments : positif, neutre et négatif.
- Évaluation du modèle d'analyse des sentiments.
- Exploitation des bibliothèques Hugging Face et Transformers.

**Modèle utilisé :** `cardiffnlp/twitter-xlm-roberta-base-sentiment`

### API REST et développement informatique

- Développement d'une API REST avec FastAPI.
- Validation automatique des données avec Pydantic.
- Documentation interactive avec Swagger.
- Exposition des données relatives aux produits et aux avis.
- Intégration du service d'analyse des sentiments.
- Architecture applicative intégrant une interface Vue 3.

### Qualité logicielle et CI/CD

- Mise en place de tests automatisés avec Pytest.
- Tests d'intégration de l'API Data et du service IA.
- Mesure de la couverture du code avec Pytest-cov.
- Automatisation de l'environnement de test avec GitHub Actions.
- Mise en cache du modèle Hugging Face dans la CI.
- Diagnostic et résolution d'incidents techniques.
- Conteneurisation de l'API avec Docker.
- Publication automatisée de l'image sur GitHub Container Registry.

## Technologies utilisées

| Domaine | Technologies |
|---|---|
| Programmation | Python 3.12 |
| Data Engineering | ETL, collecte, nettoyage, validation, intégration |
| Base de données | PostgreSQL 15, SQL, Psycopg |
| Intelligence Artificielle | PyTorch, Hugging Face, Transformers |
| NLP | XLM-RoBERTa, SentencePiece |
| Back-end | FastAPI, Uvicorn, Pydantic |
| Front-end | Vue 3 |
| Documentation API | Swagger |
| Tests | Pytest, Pytest-cov, HTTPX |
| Conteneurisation | Docker |
| CI/CD | GitHub Actions |
| Registre d'images | GitHub Container Registry |
| Versionnement | Git, GitHub |

## Organisation du projet

```text
avis-compare-data-pipeline/
│
├── .github/workflows/       # Intégration et livraison continues
├── data/processed/          # Données traitées
├── database/                # Schéma PostgreSQL
├── docs/                    # Documentation technique
├── src/
│   ├── ai/                  # Analyse et évaluation des sentiments
│   ├── api/                 # API REST FastAPI
│   ├── cleaning/            # Nettoyage et validation
│   ├── collectors/          # Collecte des données
│   ├── database/            # Intégration des données
│   └── processing/          # Traitement des données
├── tests/                   # Tests automatisés
├── ARCHITECTURE.md          # Justification des choix techniques
├── INCIDENT.md              # Résolution des incidents CI/CD
├── Dockerfile               # Conteneurisation de l'API
├── pytest.ini               # Configuration des tests
└── requirements.txt         # Dépendances Python
```

## Documentation technique

- [Architecture et justification des choix techniques](ARCHITECTURE.md)
- [Diagnostic et résolution des incidents CI/CD](INCIDENT.md)
- [Pipeline d'intégration continue](.github/workflows/ci.yml)
- [Pipeline de livraison continue](.github/workflows/cd.yml)
- [Configuration Docker](Dockerfile)
- [Documentation complémentaire](docs/)
- [Tests automatisés](tests/)

## Perspectives d'amélioration

- Mise en cache des résultats d'analyse des sentiments.
- Séparation des services Data et IA.
- Optimisation des performances de l'API.
- Adaptation du modèle NLP aux avis de produits électroniques.
- Amélioration de la reproductibilité des environnements.
- Conditionnement de la publication Docker à la réussite des tests.
- Déploiement de l'application dans un environnement de production.

## Compétences mobilisées

Data Engineering · Data Analytics · Data Quality · SQL · Python · NLP · Intelligence Artificielle · API REST · Architecture logicielle · Docker · CI/CD · Tests automatisés · Documentation technique

## Auteur

**Assitan Yayi TOURE**

Étudiante en Mastère Data Engineering et Intelligence Artificielle à l'Efrei Paris.

Data Analytics & Data Engineering | Business Intelligence & Artificial Intelligence

[GitHub](https://github.com/Assitan2004) | [LinkedIn](https://www.linkedin.com/in/assitan-yayi-tour%C3%A9-0667902b1/) | [Portfolio](https://assitan2004.github.io/portfolio/)
