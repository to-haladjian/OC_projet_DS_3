# Anticipez les besoins en consommations de bâtiments

Projet 3 — parcours Data Scientist, OpenClassrooms.
Prédiction de la consommation énergétique annuelle des bâtiments **non résidentiels** de Seattle
à partir de leurs seules données structurelles (surface, usage, âge, localisation).

## Livrables

| Fichier | Contenu | Étapes du brief |
|---|---|---|
| `Haladjian_Thomas-Oshagan_1_notebook_072025.ipynb` | Analyse exploratoire et feature engineering | 1, 2 |
| `Haladjian_Thomas-Oshagan_2_notebook_072025.ipynb` | Préparation, comparaison de modèles, optimisation et interprétation | 3, 4, 5 |
| `Haladjian_Thomas-Oshagan_3_presentation_072025.pptx` | Présentation de soutenance (12 slides) | 6 |

Les sections des notebooks reprennent les titres du template fourni avec l'énoncé.

## Résultats

- **Cible** : `SiteEnergyUse(kBtu)` — consommation annuelle totale, toutes sources confondues.
- **Jeu préparé** : 1 535 bâtiments non résidentiels conformes, 19 variables explicatives. Le test
  (307 bâtiments) est isolé d'abord ; l'entraînement exclut 14 bâtiments extrêmes (1 214 restants).
- **Modèle retenu** : `XGBRegressor` optimisé par `GridSearchCV` (108 combinaisons). `Ridge` reste
  presque équivalent.
- **Performance sur le parc courant** (test sans les 8 bâtiments hors des bornes de l'entraînement) :
  MAE de 2,8 M kBtu contre 7,1 M pour une prédiction à la moyenne, R² de 0,71.
- **Performance sur le test complet** : MAE de 4,7 M kBtu contre 9,3 M, R² de 0,31. L'erreur relative
  médiane reste d'environ 35 à 36 %, mais les très gros consommateurs et les totaux sont sous-estimés.
- **Facteur dominant** : la surface totale, près de dix fois plus influente que la variable suivante
  (la famille d'usage).

## Prévention de la fuite de données

Point central du projet. Treize colonnes sont écartées parce qu'elles ne sont pas connues pour un
bâtiment jamais relevé :

- les intensités énergétiques (`SiteEUI`, `SourceEUI`, variantes `WN`) — cible ÷ surface ;
- les consommations par source (`SteamUse`, `Electricity`, `NaturalGas`) — leur somme *est* la cible ;
- les émissions (`TotalGHGEmissions`, `GHGEmissionsIntensity`) ;
- l'`ENERGYSTARScore`, attribué à partir de la consommation mesurée.

Les sources d'énergie sont malgré tout exploitées, mais uniquement sous forme d'**indicateurs
binaires de présence** (`HasSteam`, `HasNaturalGas`), autorisés par l'énoncé. Comme ils sont dérivés
d'une consommation mesurée, ils devront provenir d'une autre source pour un bâtiment non relevé. Un
contrôle automatique (`assert`) en fin de notebook 1 vérifie qu'aucune colonne interdite ne subsiste.

## Installation

```bash
python3 -m venv .venv
.venv/bin/pip install -e .
```

Puis exécuter les notebooks dans l'ordre : le notebook 1 produit `data/df_prepared.parquet` et
`data/df_colonnes_ecartees.parquet`, consommés par le notebook 2.

Vérification de bout en bout :

```bash
.venv/bin/jupyter nbconvert --to notebook --execute --inplace \
  Haladjian_Thomas-Oshagan_1_notebook_072025.ipynb \
  Haladjian_Thomas-Oshagan_2_notebook_072025.ipynb
```

## Arborescence

```
data/      2016_Building_Energy_Benchmarking.csv   (source)
           df_prepared.parquet                     (généré par le notebook 1)
           df_colonnes_ecartees.parquet            (généré par le notebook 1, pour l'étude d'ablation)
results/   model_results_energy.xlsx               (généré par le notebook 2)
```
