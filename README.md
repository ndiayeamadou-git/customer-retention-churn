# AI for Customer Retention : prédiction du churn et ciblage sous contrainte budgétaire

Projet réalisé en binôme dans le cadre du Master 2 MIASHS (Université Lumière Lyon 2, 2026-2027), avec Abdoul Hamid Hamidou Garba.

**Contexte** : l'équipe Data d'un opérateur télécom fictif doit anticiper les résiliations et cibler une campagne de fidélisation avec un budget limité. Le jeu de données IBM Telco Customer Churn est un jeu pédagogique : il ne mesure ni l'effet réel d'une campagne ni la performance future.

## Ce que fait le notebook

1. **Compréhension métier** : cadrage, coût des deux types d'erreurs, seuil économique (environ 16,7 %).
2. **Exploration et préparation** : contrôle qualité, graphiques, carte de risque contrat × ancienneté, découpage stratifié (60 % entraînement, 20 % validation, 20 % test, `random_state=42`) et pipeline appris sur le train uniquement. La variable `gender` est exclue des prédicteurs.
3. **Modèles** : baseline (`DummyClassifier`), régression logistique, arbre de décision, forêt aléatoire et gradient boosting, réglés par validation croisée à 5 plis (critère ROC-AUC). Courbes ROC et calibration.
4. **Évaluation** : matrices de confusion, compromis précision/rappel selon le seuil, analyse des erreurs, importance des variables par permutation, audit d'équité.
5. **Stratégie de fidélisation** : simulation économique de six dispositifs sous contrainte (budget de 5 000 €, 500 contacts maximum, 10 € par contact, 200 € par client conservé, 30 % de succès), bootstrap, analyse de sensibilité, actions par profil et protocole d'expérimentation contrôlée.
6. **Évaluation finale** : règle de ciblage figée avant d'utiliser le test, liste des clients ciblés et synthèse exécutive.

## Données

Fichier `Telco-Customer-Churn.csv` (IBM Telco Customer Churn, 7 043 clients, 21 colonnes). Il n'est pas versionné : voir [`data/README.md`](data/README.md).

## Reproduire

```bash
git clone https://github.com/ndiayeamadou-git/customer-retention-churn.git
cd customer-retention-churn
python -m venv .venv
source .venv/bin/activate        # sous Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook customer_retention.ipynb
```

Placez le CSV dans `data/`, puis exécutez le notebook de haut en bas. La dernière cellule écrit les figures, les tableaux, la liste des clients ciblés et un résumé JSON dans un dossier `livrables/`.

## Limites

Les données sont un instantané sans dates : le modèle estime un risque de départ, sans horizon de prédiction. Le jeu de données étant fictif, le gain économique simulé repose sur des hypothèses imposées et ne démontre aucun effet causal d'une campagne.

## Auteurs

Abdoul Hamid Hamidou Garba et Amadou Ndiaye.
