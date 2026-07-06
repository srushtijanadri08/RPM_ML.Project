# RPM Project — Remote Patient Monitoring

This repository brings together the four components of the project:

- **`ml/`** — Machine learning model (Python + R) for remote patient monitoring / heart-health prediction.
- **`iot/`** — IoT simulator that mimics ESP32 + DHT22 + MAX30102 sensors and sends readings to the Flask API.
- **`mad/`** — Mobile App Development component. *(add your files here)*
- **`web/`** — Web component (expects a Flask API with a `/predict` endpoint). *(add your files here)*

## ML Component (`ml/`)

```
ml/
├── data/                     Raw and cleaned datasets
│   ├── heart.csv
│   ├── patient_data_clean.csv
│   ├── real_patient_data.csv
│   └── predictions.csv
├── models/                   Trained model artifacts
│   ├── best_model.pkl
│   ├── rf_model.pkl
│   ├── svm_model.pkl
│   └── scaler.pkl
├── scripts/                  Python pipeline (run in order)
│   ├── step1_prepare.py
│   ├── step2_train.py
│   ├── step3_evaluate.py
│   ├── step4_predict.py
│   └── step5_save.py
├── r/                         R implementation
│   └── RPM R MODEL.R
└── results/                   Evaluation plots
    ├── confusion_matrix.png
    ├── feature_importance.png
    └── model_comparison.png
```

### Running the pipeline

```bash
cd ml/scripts
python step1_prepare.py
python step2_train.py
python step3_evaluate.py
python step4_predict.py
python step5_save.py
```

### R model

```bash
Rscript "ml/r/RPM R MODEL.R"
```

## Mobile App (`mad/`)
_Add your mobile app files here, e.g. an Android Studio / Flutter project folder._

## Web (`web/`)
_Add your web project files here, e.g. an HTML/CSS/JS or framework-based folder._

## Setup

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt   # add your Python dependencies here
```
