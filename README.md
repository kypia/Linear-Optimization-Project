# Linear-Optimization-Project
Recherche de la perturbation minimale d'une chaîne de Markov en vue d'atteindre une stationnarité cible en utilisant *linprog* de la librairie scipy.optimize

---

## ⚙️ Configuration et Installation (Conda)

Ce projet utilise un environnement Conda pour garantir la reproductibilité. 

  **Créer et Activer l'Environnement :**
    L'environnement sera créé à partir du fichier `environment.yml` inclus.
    ```bash
    conda env create -f environment.yml
    conda activate DataScience  # (ou le nom spécifié dans le fichier .yml)
    ```
    *Si vous utilisez Spyder*, il doit être lancé depuis cet environnement.

---

## 💡 Guide d'utilisation

Le fichier `markov.ipynb`à la racine du projet contient toutes les fonctions et cellules de code nécessaires à la résolution du problème. Il suit la structure du rapport selon ces différentes sections :

  * Chargement des données
  * Formulation du problème d'optimisation
    * définition de l'ensemble &#937;
    * Construction de la matrice des coefficients des contraintes
  * Résolution du problème de minimisation standard
  * Reconstruction des matrices &#284; et &Delta;<sup>*</sup> 
  * Visualisations et interprétations
  * Sensibilité à la cible
