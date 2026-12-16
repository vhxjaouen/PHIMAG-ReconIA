# PHIMAG - Reconstruction TEP avancée (MLEM & DIP)

TP de reconstruction tomographique TEP : simulation par transformée de Radon, reconstruction MLEM bruitée Poisson, débruitage par Deep Image Prior (DIP) et challenge PSNR.

## Ouvrir dans Google Colab

Cliquer sur le badge (ou le lien) ci-dessous, puis exécuter les cellules dans l'ordre :

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/vhxjaouen/PHIMAG-ReconIA/blob/main/TP_reconstruction_TEP_avancee.ipynb)

https://colab.research.google.com/github/vhxjaouen/PHIMAG-ReconIA/blob/main/TP_reconstruction_TEP_avancee.ipynb

Au lancement de la cellule de configuration, Colab clone automatiquement le dépôt dans `/content/PHIMAG-ReconIA` (données, `models/`, `utils/`). Un GPU est recommandé (`Exécution > Modifier le type d'exécution > GPU`).

## Installation locale

```bash
git clone https://github.com/vhxjaouen/PHIMAG-ReconIA.git
cd PHIMAG-ReconIA
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter notebook TP_reconstruction_TEP_avancee.ipynb
```

Pour un environnement CPU uniquement, remplacer la ligne `pip install -r requirements.txt` par :

```bash
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

## Contenu

- `TP_reconstruction_TEP_avancee.ipynb` : notebook du TP
- `P01_FDG.nii.gz` : coupe TEP de test
- `models/`, `utils/` : architectures DIP et utilitaires
