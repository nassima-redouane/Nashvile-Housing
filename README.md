# Nashville Housing — Analyse des ventes immobilières et prédiction du prix de vente

Projet d'analyse de données réalisé au Collège La Cité (Sciences des données appliquées).

## Question principale

Quelles caractéristiques sont associées au prix de vente des logements à Nashville, et dans quelle mesure permettent-elles de prédire le prix de nouvelles ventes ?

## Données

- **56 477 transactions** immobilières à Nashville, de 2013 à 2016
- **19 variables**, variable cible : `SalePrice`
- Prix médian : **205 100 $**, en hausse de 27,5 % entre 2013 et 2016

## Résultats clés

- **Valeurs manquantes structurées (MAR)** : 53,94 % de manquants sur la superficie et les valeurs foncières, liés au type d'utilisation du terrain. L'imputation de la superficie a été testée et rejetée (R² = 0,032) : la limite est documentée plutôt que comblée par des données inventées.
- **Cinq hypothèses testées** (superficie, type de propriété, localité, valeurs foncières, période) : toutes confirmées ou soutenues, avec des tests non paramétriques (Kruskal-Wallis).
- **Modèle prédictif** : forêt aléatoire, R² = 0,846, MAE = 52 112 $, contre R² = 0,82 pour la régression linéaire de référence.
- **Limite déclarée** : les valeurs du terrain et du bâtiment (estimations municipales) représentent 82 % de l'importance des variables.
- **Segmentation** : ACP (4 composantes, 83,4 % de la variance) puis K-Means en 4 profils de logements — anciens et modestes, familiales classiques, récentes et équipées, haut de gamme. Le nombre de groupes est appuyé par la méthode du coude et vérifié par la silhouette.
- **Tableau de bord décideurs** (Power BI) : indicateurs clés, prix médian par type et par ville, prix moyen par profil.

## Contenu du dépôt

- `Nashvile V2.ipynb` — notebook principal : préparation, exploration, tests d'hypothèses, modélisation, ACP et segmentation
- `Nashville Housing Data for Data Cleaning.csv` — données brutes
- `nashville_transactions.csv`, `nashville_prix_par_type.csv`, `nashville_prix_par_ville.csv`, `nashville_profils_groupes.csv` — exports pour le tableau de bord Power BI
- `plan_factoriel.png` — représentation des groupes sur le plan factoriel

## Méthodes et outils

Python (pandas, scikit-learn, matplotlib), Power BI, Git/GitHub (branches et Pull Requests, travail en équipe Scrum).
