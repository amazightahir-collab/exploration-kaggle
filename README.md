# Analyse exploratoire : quels facteurs sont liés à un revenu supérieur à 50 000 $ ?

> **En une phrase :** sur 32 561 personnes du recensement américain, j'explore, nettoie et enrichis les données pour identifier les variables les plus liées au fait de gagner plus de 50 000 $ par an.

> 📓 **[Voir le notebook complet](https://nbviewer.org/github/amazightahir-collab/exploration-kaggle/blob/main/eda_census_income.ipynb)** (si l'aperçu GitHub ne s'affiche pas)

## 1. Contexte et question métier
Le jeu de données « Adult Census Income » (US Census Bureau, 1994) est souvent utilisé pour prédire si une personne gagne plus de 50 000 $ par an. Avant toute modélisation, il faut comprendre les données : qualité, distributions et variables qui séparent le mieux les deux classes de revenu.

## 2. Données
- **Adult Census Income** (Kaggle), téléchargé dans le notebook avec `kagglehub`.
- **32 561 lignes, 15 variables** : 6 quantitatives (âge, heures travaillées, capital…) et 9 qualitatives (profession, niveau d'études, situation familiale…).
- Classe cible déséquilibrée : 76 % ≤ 50K, 24 % > 50K.

## 3. Méthode
1. **Qualité des données** : types, valeurs manquantes et doublons. Pour l'exercice, des valeurs manquantes sont simulées sur les variables quantitatives, puis traitées.
2. **Enrichissement** : création de `net_capital` (gain − perte en capital) et de `work_ratio` (heures / 40 : temps partiel, temps plein, heures supplémentaires).
3. **Visualisations** : nuage de points, histogrammes, boîtes à moustaches, heatmap de corrélations.
4. **Discrétisation** : tranches d'âge et intensité de travail, pour comparer plus simplement les profils.

Outils : Python (Pandas, NumPy, Matplotlib, Seaborn, kagglehub).

## 4. Résultats clés
- **Temps de travail** : la plupart des personnes travaillent 40 h par semaine, et les variables de temps de travail (heures, work_ratio) portent un signal utile pour distinguer les deux classes de revenu.
- **Capital** : les gains en capital élevés sont presque exclusivement associés à la classe > 50K.
- **Profession, niveau d'études et type d'employeur** structurent fortement la distribution du revenu.
- Les classes d'âge 25-39 et 40-54 ans dominent le jeu de données.

![Heures travaillées et capital net selon le revenu](images/fig1.png)
![Répartition par intensité de travail](images/fig6.png)

## 5. Suite possible
Ces variables enrichies peuvent servir de base à un modèle de classification (régression logistique, arbre de décision), en tenant compte du déséquilibre des classes.

## 6. Structure du dépôt
```
├── eda_census_income.ipynb   # analyse complète
├── images/                   # graphiques
└── README.md
```

---
Amazigh TAHIR · [Portfolio](https://amazightahir-collab.github.io) · [LinkedIn](https://www.linkedin.com/in/amazigh-tahir)
