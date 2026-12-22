# Projet 1 : Expliquer un détecteur d'intrusion (UNSW-NB15)

Binôme : Nom 1 / Nom 2

## Données (non versionnées)
1. Page officielle : https://research.unsw.edu.au/projects/unsw-nb15-dataset (lien "HERE", puis CSV Files / Training and Testing Sets).
2. Placer `UNSW_NB15_training-set.csv` et `UNSW_NB15_testing-set.csv` dans `data/`.

Les noms des deux fichiers sont parfois inversés selon la source : le notebook se base sur le nombre de lignes (175 341 = entraînement, 82 332 = test).
Les résultats fournis ont été calculés avec une copie publique : https://github.com/alexandruchihai00-lgtm/COMP1827-NIDS-Data
Usage académique ; citer Moustafa & Slay (2015).

## Lancer (Python 3.13)
    python -m venv .venv
    .venv\Scripts\activate          (Linux/macOS : source .venv/bin/activate)
    pip install -r requirements.txt
    jupyter notebook projet1_expliquer_ids.ipynb

Puis "Restart & Run All". Compter environ 10 minutes sur 2 cœurs. Graine : 42.
