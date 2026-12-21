# Projet CNN : EuroSAT (UE Deep Learning, V. Guigue)

## Contenu
- `projet_cnn_eurosat.ipynb` : le notebook du rendu (baseline, transfert ResNet-18 / EfficientNet-B0, taille d'échantillon, probing, saillance / CAM / Grad-CAM).
- `requirements.txt` : les dépendances.

## Installation (Windows, PowerShell, depuis ce dossier)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```
Si PowerShell refuse d'activer le venv : `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

**GPU NVIDIA ?** La commande ci-dessus installe PyTorch pour le processeur. Pour utiliser la carte graphique, réinstaller torch avec la commande donnée sur https://pytorch.org/get-started/locally/ (ex. `pip install torch torchvision --index-url https://download.pytorch.org/whl/cu126`).

## Lancer dans VS Code
1. Ouvrir ce dossier dans VS Code, puis `projet_cnn_eurosat.ipynb`.
2. En haut à droite, « Select Kernel » → « Python Environments » → `.venv`.
3. Tout exécuter.

Au premier lancement, EuroSAT (~90 Mo) est téléchargé dans `./data` et les poids ImageNet dans le cache de torch. Les modèles entraînés sont sauvegardés dans `./models` et les scores dans `results.json` : relancer le notebook ne ré-entraîne rien.

Courbes TensorBoard : `tensorboard --logdir runs`.
