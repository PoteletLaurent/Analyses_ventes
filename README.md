# Analyse des Ventes d'une Librairie en Ligne

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Pandas](https://img.shields.io/badge/Pandas-Latest-green.svg)
![Statistical Analysis](https://img.shields.io/badge/Stats-Chi2%20|%20ANOVA%20|%20Pearson-orange.svg)

## Contexte du Projet
Ce projet s'inscrit dans une démarche de **Business Intelligence**. L'objectif est d'analyser les indicateurs de vente d'une librairie en ligne, d'étudier le comportement des clients et de détecter des corrélations significatives entre leurs profils (âge, sexe) et leurs habitudes d'achat.

L'analyse repose sur trois jeux de données :
* `customers.csv` : Données démographiques des clients.
* `products.csv` : Catalogue des livres (prix, catégorie).
* `transactions.csv` : Historique des ventes sur deux ans.

---

## Méthodologie & Data Cleaning
Un soin particulier a été apporté à la **qualité des données** avant toute analyse :
* **Traitement des anomalies temporelles** : Correction des erreurs d'horodatage (heures > 24h).
* **Jointures SQL-like** : Utilisation de `Outer Joins` pour identifier les "clients fantômes" (comptes sans achat) et les "produits invendus".
* **Feature Engineering** : Calcul de l'âge des clients au moment de l'analyse et segmentation par tranches d'âge.
* **Filtrage** : Exclusion des transactions de test pour garantir la fiabilité des indicateurs.

---

## Analyses Réalisées

### 1. Analyse des Ventes (Time Series)
* Évolution du Chiffre d'Affaires (CA) quotidien et mensuel.
* Utilisation de **moyennes mobiles** (7 et 30 jours) pour lisser la volatilité et identifier les tendances de fond.
* Analyse de la saisonnalité par jour de la semaine (pics de transactions le week-end).

### 2. Étude de la Concentration (Indicateurs d'Équité)
* Calcul et tracé de la **Courbe de Lorenz** pour mesurer l'inégalité des ventes entre les clients.
* Comparaison de la concentration du CA par sexe.

### 3. Analyses de Corrélation (Tests Statistiques)
Pour valider nos hypothèses, plusieurs tests paramétriques et non-paramétriques ont été effectués :
| Variable A | Variable B | Test Utilisé | Résultat |
| :--- | :--- | :--- | :--- |
| **Genre** | **Catégorie** | Chi-Carré ($\chi^2$) | Association significative |
| **Âge** | **Montant total** | Pearson ($r$) | Corrélation négative très faible |
| **Âge** | **Panier Moyen** | Pearson ($r$) | **Corrélation négative modérée (-0.51)** |
| **Âge** | **Catégorie** | ANOVA | Différence d'âge moyenne réelle |

---

## Conclusions & Insights Clés
* **L'âge est le facteur le plus discriminant** : Les jeunes clients (18-29 ans) ont un panier moyen nettement plus élevé que les clients seniors, bien qu'ils commandent moins fréquemment.
* **Segmentation par genre** : Il existe des préférences marquées par catégorie de livres selon le sexe, ce qui ouvre des opportunités de marketing ciblé.
* **Artefacts techniques** : L'analyse a permis d'identifier que la chute brutale de CA en octobre 2021 était due à un problème technique de remontée de données et non à une baisse de performance commerciale.

---

## Installation et Utilisation
1. Clonez le dépôt :
   git clone [https://github.com/votre-nom/projet-librairie.git](https://github.com/votre-nom/projet-librairie.git)

2. Installez les dépendances :
    pip install pandas matplotlib seaborn scipy

3. Lancez le jupyter Notebook :
    jupyter notebook notebooks/analyse_ventes.ipynb

--- 

## Technologies utilisées

* **Langage** : Python 
* **Librairies** : 
    * **Pandas** : Manipulation et nettoyage des données
    * **Matplotlib & Seaborn** : Visualisation de données
    * **Scipy.stats** : Calculs statistiques avancés

