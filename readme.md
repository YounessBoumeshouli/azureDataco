# Projet de Prédiction de la Consommation Énergétique (Forecasting)

Ce projet implémente un pipeline de données de bout en bout, allant de l'ingestion automatisée de données brutes depuis GitHub jusqu'à l'entraînement d'un modèle de Machine Learning sur Azure.

##  Architecture du Projet

Le projet est divisé en deux phases majeures :

### 1. Ingestion et Stockage (Data Engineering)
* **Source :** Fichiers CSV hébergés sur GitHub.
* **Orchestration :** **Azure Data Factory (ADF)** utilise un pipeline de copie avec une activité `Copy Data` pour extraire les données via un service lié HTTP.
* **Stockage :** Les données sont centralisées dans un **Azure Data Lake Storage Gen2** (compte de stockage `briefstorageaccount`) avec un espace de noms hiérarchique activé pour une gestion optimale des fichiers.

### 2. Analyse et Machine Learning (Data Science)
* **Plateforme :** **Azure Machine Learning Studio (Designer)**.
* **Préparation des données :**
    * **Analyse :** Utilisation du module `Summarize Data` (format Tabulaire requis) pour l'analyse statistique initiale.
    * **Nettoyage :** Traitement des valeurs manquantes avec `Clean Missing Data` via interpolation linéaire pour maintenir la continuité de la série temporelle.
    * **Typage :** Transformation via `Edit Metadata` pour définir le format `DateTime` indispensable au traitement temporel.
* **Feature Engineering :** Utilisation du module `Execute Python Script` pour extraire des caractéristiques temporelles : Heure, Jour de la semaine et Mois.
* **Modélisation :**
    * **Algorithme :** `Boosted Decision Tree Regression`, choisi pour sa performance sur les régressions complexes.
    * **Validation :** Découpage temporel (`Split Data` avec `Randomized split: False`) pour respecter la chronologie : 80% Entraînement / 20% Test.

## 🛠 Technologies Utilisées

* **Cloud :** Microsoft Azure (Workspace AML)
* **ETL :** Azure Data Factory (Pipelines & Datasets)
* **Stockage :** Azure Data Lake Gen2 (Containers & Datastores)
* **ML :** Azure Machine Learning Designer
* **Calcul :** Compute Clusters pour l'exécution des jobs
* **Langage :** Python (Scripting interne)

##  Étapes d'Exécution

1.  **Ingestion :** Exécuter le pipeline `CopyData` dans ADF pour peupler le conteneur `date` du Data Lake.
2.  **Asset :** Créer un `Data Asset` tabulaire dans Azure ML en utilisant le chemin du Datastore configuré.
3.  **Pipeline ML :** Lancer le job d'entraînement dans le Designer sur un cluster de calcul dédié.
4.  **Évaluation :** Analyser les métriques de performance via le module `Evaluate Model` pour valider la précision du forecasting.

---
*Projet réalisé dans le cadre de la formation Cloud Data & ML.*