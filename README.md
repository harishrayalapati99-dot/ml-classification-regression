# ML Classification & Regression (Production)

## Features
- Data preprocessing
- Model training (RandomForest)
- Prediction API (FastAPI)
- Modular structure

## Run

pip install -r requirements.txt
python src/train.py
uvicorn api.app:app --reload
