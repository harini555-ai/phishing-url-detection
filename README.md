# Phishing URL Detection System

A machine-learning web application that classifies submitted URLs as legitimate or phishing using URL-based feature extraction.

## Features

- Extracts features from URL strings, such as URL length, dots, hyphens, digits, special characters, HTTPS scheme, suspicious keywords, and subdomain count.
- Compares Logistic Regression and Random Forest models.
- Evaluates models using accuracy, precision, recall, F1-score, and confusion matrix.
- Provides a Flask-based web interface for URL prediction.
- Saves trained models and evaluation reports locally.
- Analyses URL text only; it does not open or visit submitted websites.

## Technologies Used

- **Programming Language:** Python
- **Machine Learning:** Scikit-learn
- **Web Framework:** Flask
- **Data Processing:** Pandas, NumPy
- **Visualization:** Matplotlib
- **Frontend:** HTML, CSS, JavaScript

## Project Structure

```text
phishing-url-detection/
├── app.py
├── train_model.py
├── download_dataset.py
├── feature_extractor.py
├── requirements.txt
├── data/
├── models/
├── reports/
├── templates/
├── static/
└── tests/
```

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/harini555-ai/phishing-url-detection.git
```

2. Navigate to the project directory:

```bash
cd phishing-url-detection
```

3. Create a virtual environment:

```bash
python -m venv venv
```

4. Activate the environment on Windows:

```bash
venv\Scripts\activate
```

5. Install the required packages:

```bash
pip install -r requirements.txt
```

## Download Dataset

Run the following command to download the dataset:

```bash
python download_dataset.py
```

Dataset: [UCI PhiUSIIL Phishing URL Dataset](https://archive.ics.uci.edu/dataset/967/phiusil+phishing+url+dataset)

## Train the Model

```bash
python train_model.py
```

The training script extracts URL-based features, compares machine-learning models, and saves the selected model and evaluation reports.

## Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

Enter a URL to get its predicted classification.

## Limitations

- This is an educational machine-learning project, not a complete security solution.
- Predictions may be incorrect.
- The application analyses URL text only.
- It does not inspect webpage content, redirects, certificates, or live website reputation.
- Do not rely on this application as the only protection against phishing.

## Future Improvements

- Evaluate using newer phishing datasets.
- Improve model performance through feature engineering.
- Add explainability for individual predictions.
- Explore safe webpage analysis as a separate feature.

## Author

**Harini M**

GitHub: [harini555-ai](https://github.com/harini555-ai)
