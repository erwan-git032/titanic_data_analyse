# Analyse Exploratoire et Modélisation du Dataset Titanic

Ce projet est une analyse exploratoire des données (EDA) et une modélisation simple du dataset Titanic. Il utilise un notebook Jupyter pour charger les données, nettoyer le dataset, extraire des features, analyser les facteurs influençant la survie, et entraîner un modèle de machine learning pour prédire la survie des passagers.

Le dataset provient du fichier `train.csv` (non inclus dans ce dépôt, mais disponible sur des plateformes comme Kaggle). L'objectif est de prédire si un passager a survécu au naufrage du Titanic en fonction de variables comme l'âge, le sexe, la classe, etc.


## Description
Ce notebook effectue les étapes suivantes :
- **Chargement et Exploration** : Lecture du fichier CSV, affichage des premières lignes, infos sur les colonnes, et détection des valeurs manquantes.
- **Nettoyage des Données** : Suppression de colonnes inutiles (ex. : `Cabin`), imputation des valeurs manquantes pour `Age` (médiane) et `Embarked` (mode).
- **Feature Engineering** : Extraction du titre des noms (ex. : Mr, Mrs), regroupement des titres rares, et création de groupes d'âge.
- **Analyse Exploratoire** : 
  - Taux de survie par titre (ex. : femmes et enfants prioritaires).
  - Taux de survie par groupe d'âge (visualisé avec un barplot).
- **Préparation pour ML** : Encodage des variables catégorielles (one-hot encoding), suppression de colonnes non pertinentes.
- **Modélisation** : Entraînement d'un modèle de Régression Logistique, évaluation avec une précision d'environ 80% sur l'ensemble de test.

Le projet met en évidence l'impact du genre, de l'âge et de la classe sociale sur la survie, confirmant la règle "Femmes et enfants d'abord".

## Prérequis
- Python 3.x
- Bibliothèques :
  - pandas
  - numpy
  - seaborn
  - matplotlib
  - scikit-learn

## Installation
1. Clonez le dépôt :
   ```
   git clone https://github.com/erwan-git032/titanic_data_analyse.git
   cd titanic-analysis
   ```
2. Installez les dépendances (créez un `requirements.txt` si nécessaire) :
   ```
   pip install pandas seaborn matplotlib scikit-learn
   ```
   Ou utilisez le fichier `requirements.txt` fourni :
   ```
   pip install -r requirements.txt
   ```

## Utilisation
1. Téléchargez le dataset Titanic (`train.csv`) depuis [Kaggle](https://www.kaggle.com/c/titanic/data) et placez-le dans le répertoire du projet.
2. Lancez Jupyter Notebook :
   ```
   jupyter notebook
   ```
3. Ouvrez `titanic_analysis.ipynb` et exécutez les cellules pas à pas.

Le notebook est auto-explicatif avec des commentaires et des markdowns pour chaque étape.

## Structure du Projet
- `titanic_analysis.ipynb` : Le notebook principal contenant l'analyse et la modélisation.
- `train.csv` : Dataset Titanic (non inclus ; à télécharger séparément).
- `README.md` : Ce fichier.
- `requirements.txt` : Liste des dépendances Python .

## Insights Principaux
- **Valeurs Manquantes** : `Age` (177 manquantes), `Cabin` (687, supprimée), `Embarked` (2).
- **Survie par Titre** :
  - Mrs : ~79% de survie.
  - Miss : ~70%.
  - Mr : ~16%.
  - Enfants (Master) : ~58%.
- **Survie par Âge** : Les enfants ont le taux le plus élevé (~60%), suivis des adolescents ; les jeunes adultes ont le plus faible.
- Conclusion : Le genre et l'âge sont des facteurs clés de survie.

## Modélisation
- **Modèle** : Régression Logistique (sklearn).
- **Split** : 80% train / 20% test.
- **Précision** : ~79.89% sur l'ensemble de test.
- Variables utilisées : `Pclass`, `Age`, `Sex`, `Embarked`, `Title`, `Age_Group`.

## Améliorations Possibles
- Tester d'autres modèles (Random Forest, XGBoost) pour améliorer la précision.
- Ajouter plus de features (ex. : taille de la famille combinant `SibSp` + `Parch`).
- Utiliser la validation croisée pour une évaluation plus robuste.
- Visualiser plus de graphiques (ex. : corrélation heatmap).
- Appliquer sur le dataset de test Kaggle pour soumettre des prédictions.

## Auteur
ATAYI Axel
[https://github.com/erwan-git032](https://github.com/erwan-git032)