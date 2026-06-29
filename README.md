
# Crop Disease CNN Project

## Folder Structure

dataset/
    train/
    validation/
    test/

models/
    best_crop_model.keras
    final_crop_model.keras
    history.pkl
    accuracy.png
    loss.png

Files:
- train.py : Train the CNN
- predict.py : Predict disease from a single image

Install:
pip install tensorflow matplotlib scikit-learn

Run:
python train.py
python predict.py
