# Modele manuel ou modele AutoML ? (TP05)

| Critere | Manuel (rf 500/16) | AutoML (FLAML 90 s) |
|---|---|---|
| Famille de modele | foret aleatoire (RandomForestClassifier) | LightGBM (LGBMClassifier) |
| F1 sur le jeu de test | 0.8669 | 0.8409 |
| Temps de recherche machine | 1.1 s (entrainement seul) | 90.0 s (budget FLAML) |
| Temps humain (estimation) | ~45 min (reglages manuels TP2) | ~5 min (ecriture du script) |
| Latence mediane (ms) | 28.6 ms (29.0 / 28.2) | 5.25 ms (5.4 / 5.1) |
| Latence p95 (ms) | 32.35 ms (33.8 / 30.9) | 6.6 ms (6.8 / 6.4) |
| Taille du fichier (Mo) | 14.0 Mo | 0.06 Mo (64 Ko) |
| Explicabilite | Importance MDI / permutation, 500 arbres, prof. 16 | Importance des variables LightGBM, SHAP TreeExplainer |

## Decision (5 lignes) : quel modele mettre en production, et pourquoi ?
Pour un service de detection de fraude en temps reel, le modele AutoML (LightGBM) est tres interessant pour sa latence ~5,5x plus faible (5,25 ms contre 28,6 ms) et sa taille ~220x plus legere (64 Ko contre 14 Mo), ideales pour un conteneur Docker ou un deploiement contraint.
Cependant, le modele manuel (RandomForest 500/16) obtient un F1 superieur sur le jeu de test (0.8669 contre 0.8409, soit +0.0260), ce qui reduit directement les fraudes manquees et les faux blocages.
Avec une latence de ~29 ms qui reste largement acceptable pour un paiement en ligne, on choisit de conserver `fraude-manuel` en production si la priorite metier est la qualite de detection, tout en gardant `fraude-automl` pret a etre promu via l'alias `production` si des contraintes de latence ou d'empreinte memoire deviennent critiques.
