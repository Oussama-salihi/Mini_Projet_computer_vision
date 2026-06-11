# Détection d'Objets avec YOLOv5 (Streamlit)

Ce petit projet permet de tester la détection d'objets avec **YOLOv5s** via une interface web minimale construite avec `streamlit`.

**Points clés**
- Frontend: `streamlit` (interface interactive pour téléverser/choisir une image).
- Modèle: `yolov5s` (chargé via `torch.hub` par défaut). Un fichier local `yolov5s.pt` est présent et peut être utilisé si vous préférez charger localement.
- Résultat: image annotée + liste des détections (coordonnées, confiance, classe).

## Prérequis
- Python 3.8+
- Accès à Internet si vous chargez le modèle via `torch.hub` (premier téléchargement).

## Installer les dépendances
Recommander d'utiliser un environnement virtuel (venv/conda) puis:

```bash
pip install -r requirements.txt
```

Note: pour une installation optimisée avec CUDA, installez `torch`/`torchvision` depuis le site officiel (`https://pytorch.org`) en choisissant la commande adaptée à votre GPU/OS.

## Lancer l'application
Depuis la racine du projet, exécutez:

```bash
streamlit run app.py
```

Puis ouvrez l'URL affichée (généralement `http://localhost:8501`).

## Options modèles
- Par défaut, `model_loader.load_model()` utilise `torch.hub.load('ultralytics/yolov5', 'yolov5s', pretrained=True)`.
- Si vous préférez charger le fichier local `yolov5s.pt`, modifiez `model_loader.py` pour charger avec `torch.load("yolov5s.pt")` ou adaptez la logique de chargement.

## Structure des fichiers
- `app.py` : interface Streamlit, sélection d'images, affichage des résultats.
- `model_loader.py` : fonctions `load_model()` et `run_inference()`.
- `helpers.py` : conversions d'images entre OpenCV et PIL.
- `requirements.txt` : dépendances Python.
- `yolov5s.pt` : (optionnel) modèle local pré-téléchargé.
- `assets/` : images d'exemples et ressources.

## Utilisation
1. Lancez l'app (voir ci-dessus).
2. Téléversez une image ou choisissez une image d'exemple.
3. Ajustez le seuil de confiance dans la barre latérale.
4. Cliquez sur "Lancer la détection" pour obtenir l'image annotée et la liste des détections.

## Dépannage
- Erreur au chargement du modèle : vérifiez la connexion internet ou utilisez un modèle local.
- Problèmes liés à `torch` et CUDA : installez la bonne version de `torch` compatible avec votre GPU.
- Formats d'images : JPG/PNG supportés.

## Licence
MIT — libre d'utilisation pour expérimentation et apprentissage.

## Remarques
Le code est rédigé en français pour les messages d'interface et les commentaires. N'hésitez pas à demander une version README en anglais si nécessaire.
