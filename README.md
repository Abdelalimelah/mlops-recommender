# TP1 - MLOps : Movie Recommender

## Description

Ce projet consiste à mettre en place un pipeline Machine Learning pour un système de recommandation de films en utilisant le dataset MovieLens 1M.

## Objectifs

- Configurer un environnement MLOps.
- Structurer un projet Machine Learning.
- Préparer et nettoyer les données.
- Entraîner et évaluer un modèle baseline.
- Suivre les expérimentations avec MLflow.
- Versionner le code avec Git et GitHub.

## Technologies utilisées

- Python
- Pandas et NumPy
- Scikit-learn
- MLflow
- DVC
- PyYAML
- Git et GitHub

## Installation

Cloner le dépôt :

```bash
git clone URL_DU_DEPOT
cd mlops-recommender
```

Créer et activer l'environnement virtuel :

```bash
python3 -m venv venv
source venv/bin/activate
```

Installer les dépendances :

```bash
pip install -r requirements.txt
```

## Télécharger le dataset

```bash
curl -L https://files.grouplens.org/datasets/movielens/ml-1m.zip -o data/raw/ml-1m.zip
unzip data/raw/ml-1m.zip -d data/raw/
```

## Exécuter le pipeline

### 1. Ingestion et preprocessing

```bash
python src/data/load_data.py
```

### 2. Entraînement et évaluation

```bash
python src/models/train.py
```

### 3. Visualisation des expérimentations

```bash
mlflow ui --port 5000
```

Accéder à l'interface MLflow : http://127.0.0.1:5000

## Modèle utilisé

Le modèle baseline prédit les notes des films en calculant la moyenne des notes de chaque film dans l'ensemble d'entraînement.

L'évaluation est réalisée avec la métrique RMSE.

## Résultats générés

- `data/processed/ratings_clean.csv` : données prétraitées.
- `models/recommender.pkl` : modèle sauvegardé.
- `models/metrics.json` : métrique RMSE.
- Expérimentations enregistrées dans MLflow.

## Perspectives

- Implémentation du modèle SVD.
- Versionnement des données avec DVC.
- Automatisation du pipeline ML.
- Déploiement et monitoring du modèle.