# TSP Casablanca — version 25 clients

## Installation

Python 3.10 ou plus récent est recommandé.

```bash
python -m venv .venv
# Windows
.venv\\Scripts\\activate
# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
streamlit run app.py
```

## Fonctionnalités

- Carte OpenStreetMap interactive de Casablanca.
- Placement manuel de **5 à 25 clients** par clic sur la carte.
- Dépôt modifiable (coordonnées GPS).
- Import CSV (jusqu'à 25 clients) ou données de démonstration.
- Distances et durées routières calculées par OSRM.
- Aucun remplacement par des distances à vol d'oiseau si OSRM échoue.
- Algorithme génétique : sélection par tournoi, crossover OX, mutation par inversion et élitisme.
- Meilleur chemin de la génération 0 et de la génération finale.
- Courbes de distance et de temps de conduite.
- Cartes des deux tournées et export CSV de l'évolution.

## Format CSV

Colonnes obligatoires : `lat`, `lng`.
Colonne facultative : `client` (ou `name`).

Le fichier peut contenir jusqu'à 25 clients. Si plus de 25 lignes valides sont fournies, l'application conserve les 25 premières.

## Déploiement Streamlit Community Cloud

Placez `app.py`, `requirements.txt` et `README.md` à la racine d'un dépôt GitHub, puis créez une application sur https://share.streamlit.io/ avec `app.py` comme fichier principal.

## Note sur le routage

Si OSRM ne répond pas ou si une paire de points n'est pas routable, le calcul s'arrête : aucune distance à vol d'oiseau n'est utilisée. Le serveur OSRM public est destiné à la démonstration et peut être soumis à des limites d'utilisation.
