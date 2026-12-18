# Photovoltaic Power Generation Forecasting — Lab v2

Version corrigée du lab. La v1, dans le dossier parent, n'est pas modifiée.

## Fichiers

| Fichier | Rôle |
|---|---|
| `lab_script_v2.ipynb` | Notebook complet, déjà exécuté |
| `solarpowergeneration.csv` | Données (copie identique à la v1) |
| `results.csv`, `results.json` | Métriques par modèle et par split |
| `figures/` | 7 graphiques PNG, prêts pour le rapport |

## Reproduire

```bash
pip install numpy pandas scipy matplotlib seaborn scikit-learn statsmodels torch jupyter
pip install xgboost lightgbm      # facultatif
jupyter lab lab_script_v2.ipynb   # puis Kernel > Restart & Run All
```

Lancer le notebook depuis ce dossier. Durée : environ 15 minutes sur 2 cœurs, sans GPU. SARIMA est l'étape la plus longue.

Versions utilisées : Python 3.11, numpy 1.25.2, pandas 2.2.2, scikit-learn 1.5.0, statsmodels 0.14.2, torch 2.3.1, xgboost 3.2.0, lightgbm 4.7.0.
Les graines sont fixées. Sur une autre machine, de petits écarts restent possibles, surtout pour LSTM et GRU.

## Corrections par rapport à la v1

1. **Temps.** Le fichier ne contient que les heures de jour (médiane de 12 lignes par jour). Reculer de 24 lignes ne revient donc pas 24 h en arrière. La date et l'heure sont déduites du zénith et de l'azimut, sans utiliser la cible.
2. **Variables.** Vraie heure, vraie « même heure la veille », moyenne sur 7 jours à la même heure. Le jour de la semaine est supprimé.
3. **Baselines.** Le baseline imposé est conservé à la lettre. `persistence` et `seasonal_naive_true24h` sont ajoutés.
4. **Comparaison équitable.** Tous les modèles prédisent une heure à l'avance. Les clés `*_multistep` donnent l'horizon long.
5. **ARMA.** Constante ajoutée : sans elle, les prévisions à long terme tombaient à 0.
6. **LSTM et GRU.** Ils reçoivent la météo de l'heure à prédire, comme RF et SVR.
7. **Réglage.** Fait sur les lignes 1 à 2950. En v1, il utilisait 3370 lignes, dont le test du fold 1.
8. **SVR.** Cible standardisée et grille élargie.
9. **Métriques et erreurs.** `mape_ge50kw`, `nmae`, graphiques réel/prédit, erreurs par heure, nébulosité et puissance, intervalles de confiance.

## Résultats (MAE en kW)

| Modèle | 80/20 | Fold 1 | Fold 2 | Fold 3 | v1, 80/20 |
|---|---|---|---|---|---|
| `lstm` | 241 | 234 | 230 | 243 | 486 |
| `gru` | 252 | 220 | 224 | 242 | 481 |
| `svr` | 256 | 215 | 241 | 260 | 517 |
| `sarima` | 265 | 235 | 276 | 253 | 2011 |
| `random_forest` | 271 | 224 | 254 | 245 | 313 |
| `lightgbm` | 279 | 229 | 259 | 266 | – |
| `xgboost` | 290 | 231 | 266 | 276 | – |
| `arima` | 314 | 307 | 296 | 334 | 806 |
| `arma` | 316 | 309 | 301 | 331 | 1021 |
| `persistence` | 432 | 432 | 406 | 458 | – |
| `seasonal_naive_true24h` | 471 | 436 | 462 | 481 | – |
| `sarima_multistep` | 604 | 429 | 607 | 468 | – |
| `arma_multistep` | 781 | 894 | 782 | 785 | – |
| `arima_multistep` | 792 | 903 | 783 | 775 | – |
| `seasonal_naive` | 1181 | 652 | 1019 | 1346 | 1181 |

La baisse d'ARMA, ARIMA et SARIMA vient en grande partie du passage à un horizon d'une heure : leurs chiffres v1 et v2 ne se comparent pas directement. L'équivalent v1 est dans les lignes `*_multistep`.

## Colonnes de `results.csv`

`model`, `split`, `mae` (kW), `mse` (kW²), `mape` (%), `mape_ge50kw` (%, lignes d'au moins 50 kW), `smape` (%), `nmae` (MAE / puissance moyenne, %).

Clés obligatoires : `seasonal_naive`, `random_forest`, `svr`, `arma`, `arima`, `lstm`.

## Reste à faire

Le rapport de recherche en PDF. Extensions suggérées non réalisées : VAR et BiLSTM.
