# Genetic Algorithm — Neural Network Optimization

**Classification de chiffres manuscrits et optimisation d'un MLP**
Projet universitaire — Université du Québec à Trois-Rivières (UQTR).

Python · NumPy · Scikit-learn · Matplotlib · Jupyter

## Résultats expérimentaux

| Meilleur score observé pendant la sélection | Population | Générations |
|---:|---:|---:|
| **97,78 %** | 10 | 3 |

Ce projet explore automatiquement différentes configurations d'un réseau de neurones à l'aide d'un algorithme génétique. Il utilise le jeu de chiffres manuscrits Digits de scikit-learn.

## Méthodologie

```mermaid
flowchart LR
    A[Population initiale] --> B[Entraînement des MLP]
    B --> C[Évaluation accuracy]
    C --> D[Sélection]
    D --> E[Croisement et mutation]
    E --> A
    C --> F[Meilleure configuration]
```

- Séparation entraînement/évaluation : 75 % / 25 %, graine 42.
- Un chromosome représente la structure des couches cachées, le solveur, le nombre maximal d'itérations et le taux d'apprentissage initial.
- Sélection des configurations les plus performantes, croisement et mutation (probabilité de mutation : 0,05).
- Évaluation de l'accuracy sur le jeu réservé à la sélection.

## Configuration retenue dans l'exécution documentée

| Hyperparamètre | Valeur |
|---|---|
| Couches cachées | 100 neurones |
| Solveur | Adam |
| Maximum d'itérations | 1 000 |
| Taux d'apprentissage initial | 0,001 |

## Limites et améliorations

Le score de 97,78 % est une mesure utilisée pendant la sélection des hyperparamètres. Ce n'est pas une évaluation finale indépendante. Un protocole avec validation croisée et un test final séparé serait préférable. Certaines configurations ont déclenché des avertissements de convergence. La graine du découpage et du MLP est fixée, mais la recherche génétique aléatoire peut produire des résultats différents.

Les chiffres sont issus des résultats enregistrés du notebook universitaire.

[Portfolio GitHub](https://github.com/ArnoldKamgaing) · [LinkedIn](https://www.linkedin.com/in/arnold-ulrich-kamgaing-koudjou-b89a03328)
