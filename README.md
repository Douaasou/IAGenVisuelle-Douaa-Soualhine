# Travaux pratiques d’IA générative visuelle

Étudiante : **Douaa Soualhine**. Énoncés originaux : **Mohammed El Hassouni**.

| TP | Notebook |
|---|---|
| 01 | [Modèles probabilistes et autorégressifs](TP01/01_Probabilites.ipynb) |
| 02 | [Autoencodeurs, VAE, CVAE et PixelCNN](TP02/02_AE_VAE_PixelCNN.ipynb) |
| 03 | [GAN et espace latent](TP03/03_GAN.ipynb) · [StyleGAN](TP03/03_StyleGAN.ipynb) |
| 04 | [Diffusion DDPM](TP04/04_DDPM.ipynb) |
| 05 | [DDIM, scores et SDE](TP05/05_DDIM_Scores.ipynb) |
| 06 | [Comparaison GAN et diffusion 3D](TP06/06_Comparaison_3D.ipynb) |
| 07 | [Diffusion latente et texte-image](TP07/07_Diffusion_Latente.ipynb) |

## Exécution locale

Depuis la racine, créer l’environnement Python 3.11 avec `conda env create -f environment.yml`, puis lancer `jupyter lab` après `conda activate tps-iavisuelle`. Avec un environnement virtuel Python 3.11, installer les dépendances avec `python -m pip install -r requirements.txt`. Les chemins des données et artefacts sont résolus depuis la racine, même lorsque le noyau démarre dans un dossier de TP.

Les sorties intégrées proviennent d’exécutions antérieures, principalement sur CPU avec un budget réduit. La remise a fait l’objet de contrôles statiques. Les ajouts du TP01 et du TP02 (génération d’ordre 2 et comparaison du débruitage) n’ont pas été réexécutés. Pour retrouver le profil réduit, définir `TP_BUDGET=small` avant de lancer Jupyter.

- TP03 : les poids du cours sont absents. `TRAIN_DC=1` permet d’entraîner et d’exporter les modèles de remplacement.
- TP04–TP05 : exécuter TP04 avant TP05 pour produire le checkpoint DDPM utilisé par TP05.
- TP06 : nécessite ModelNet10 et `torch-geometric`. Le script `download_chairs.py` récupère un sous-ensemble de chaises. Les sorties intégrées illustrent un essai court.
- TP07 : CLIP nécessite le téléchargement de poids. La section Stable Diffusion a été sautée dans les sorties intégrées. `RUN_STABLE=1` active cette section.

Les jeux de données, environnements, caches, poids et énoncés PDF sont exclus. Respecter les conditions d’utilisation des données et des modèles.
