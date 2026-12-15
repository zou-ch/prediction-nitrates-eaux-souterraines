# 💧 Prédire les nitrates dans les eaux souterraines

Projet de machine learning : estimer la concentration en nitrates (NO₃) de l'eau des puits à partir d'une centaine de facteurs environnementaux (caractéristiques du puits, nappe, géologie et karst, sols, climat et relief, sources d'azote agricoles et domestiques).

**🌐 Site interactif : [Ce que cache l'eau sous nos pieds](https://zeyneb2003-nitrates-eaux-souterraines.static.hf.space/)**

![Aperçu du site](images/apercu_site.png)

---

## Objectif

Les nitrates sont l'un des principaux polluants des nappes, surtout dans les zones agricoles. Mesurer chaque puits coûte cher : un modèle capable d'estimer la teneur en nitrates à partir de données géographiques et environnementales permet de repérer les zones à risque et de comprendre quels facteurs comptent le plus.

## Données

- **Train** : 36 839 mesures × 107 colonnes · **Test** : 9 210 mesures × 107 colonnes
- Environ 4 800 puits, mesures de 1988 à 2018
- Cible : `LNNO3`, le logarithme de la concentration en nitrates (la distribution de `NO3` est très asymétrique)
- Beaucoup de valeurs manquantes, réparties par groupes de variables

Les données ne sont pas publiées ici : voir [data/README.md](data/README.md).

## Démarche

### 1. Imputation des valeurs manquantes
Plutôt qu'une simple médiane, les variables sont imputées **groupe par groupe** (puits, nappe, drainage, sols, azote, etc.) avec un modèle **ExtraTrees** entraîné sur les autres variables. Pour chaque groupe, l'ExtraTrees est comparé à la médiane.

- Validation avec **GroupKFold sur les coordonnées** : un même puits n'est jamais à la fois dans l'entraînement et dans la validation, ce qui évite des scores trop optimistes.
- Le modèle d'imputation est appris sur le train uniquement, puis appliqué au train et au test.

### 2. Détection d'une fuite de données
Un premier modèle donnait un R² de 0,99 : trop beau pour être vrai. La variable `P00631` (nitrate + nitrite mesurés en laboratoire) contenait en fait la réponse. Elle a été retirée, comme `NO3`, `NO3_RL`, `R00631`, `SITE_NO` et les coordonnées.

### 3. Comparaison des modèles
Même validation croisée (GroupKFold par puits) pour tous les modèles, sur `LNNO3` :

| Modèle | R² | RMSE |
|---|---|---|
| Médiane (référence) | ≈ 0 | – |
| Régression linéaire | 0,29 | – |
| Random Forest | 0,47 | – |
| ExtraTrees | 0,47 | – |
| **LightGBM** | **0,49** | **1,70** |
| LightGBM optimisé (RandomizedSearchCV) | – | **1,697** |

### 4. Variables les plus influentes
Profondeur du puits (`DEPTH`), haut de la crépine (`TOP`), `DSD1`, indice d'humidité topographique (`TWI`), distance au cours d'eau (`STRM_DIST`), présence de karst et densité de fosses septiques.

Regroupées par familles, les caractéristiques du puits et les sources d'azote pèsent le plus dans les prédictions :

![Familles de facteurs](images/familles_facteurs.png)

### 5. Interface web
Le modèle final est exporté en JSON et tourne directement dans le navigateur (aucun serveur). Le site permet :
- d'**explorer un puits** du jeu test : nitrate estimé, valeur mesurée, coupe du sous-sol et explication par famille de facteurs ;
- de **simuler un paysage** (profondeur, sols, karst, azote…) et voir l'effet sur le risque ;
- de voir **le poids de chaque famille** de facteurs ;
- d'**analyser ses propres puits** à partir d'un fichier CSV.

Code du site : [site/](site/).

## Organisation du dépôt

```
├── notebooks/
│   ├── 01_imputation_valeurs_manquantes.ipynb   # exploration + imputation complète (avec résultats)
│   ├── 01b_imputation_version_rapide.ipynb      # même démarche, allégée pour Colab gratuit
│   └── 02_modelisation_nitrates.ipynb           # comparaison des modèles, optimisation, sauvegarde
├── site/
│   ├── index.html                               # le site interactif
│   └── export_modele_json.py                    # export du modèle LightGBM en JSON
├── images/                                      # captures d'écran
├── data/README.md                               # comment obtenir les données
└── requirements.txt
```

## Lancer le projet

Les notebooks sont prévus pour **Google Colab** :
1. Placer les données dans `MyDrive/nitrate_project/input/` (voir [data/README.md](data/README.md)).
2. Ouvrir `01b_imputation_version_rapide.ipynb` dans Colab et l'exécuter (il enregistre les données imputées dans `output/`).
3. Ouvrir `02_modelisation_nitrates.ipynb` et l'exécuter.

En local : `pip install -r requirements.txt` puis adapter les chemins en début de notebook.

## Outils

Python · pandas · NumPy · scikit-learn · LightGBM · Matplotlib · Seaborn · Google Colab · HTML/JavaScript · Hugging Face Spaces

## Auteur

[@fadichiha2-maker](https://github.com/fadichiha2-maker)
