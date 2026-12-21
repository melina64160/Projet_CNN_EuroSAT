# Projet CNN : EuroSAT (UE Deep Learning, V. Guigue)

## Contenu
- `projet_CNN_Eurosat.ipynb` : le notebook du rendu (baseline, transfert ResNet-18 / EfficientNet-B0, taille d'échantillon, probing, saillance / CAM / Grad-CAM).
- `requirements.txt` : les dépendances.

## Installation (Windows, PowerShell, depuis ce dossier)
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```
Si PowerShell refuse d'activer le venv : `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

## Lancer dans VS Code
1. Ouvrir ce dossier dans VS Code, puis `projet_cnn_eurosat.ipynb`.
2. En haut à droite, « Select Kernel » → « Python Environments » → `.venv`.
3. Tout exécuter.

Au premier lancement, EuroSAT (~90 Mo) est téléchargé dans `./data` et les poids ImageNet dans le cache de torch.
