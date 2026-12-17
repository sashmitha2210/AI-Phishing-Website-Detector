# AI Phishing Website Detector

A web application that uses artificial intelligence to check whether a website is **phishing** or **legitimate**, helping users avoid online fraud.

Developed as an SDG-mapped case study for **AL23311 – Artificial Intelligence**, Department of Computer Science and Engineering, Rajalakshmi Institute of Technology.

**SDG alignment:** SDG 9 – Industry, Innovation and Infrastructure (Target 9.5)

## Features

- Enter a website URL and get an instant verdict (phishing or legitimate)
- Confidence score for each prediction
- Responsive interface for desktop and mobile

## Dataset

- **UCI Phishing Websites dataset** (Mohammad, Thabtah and McCluskey)
- Source: https://archive.ics.uci.edu/dataset/327/phishing+websites
- Binary label: phishing or legitimate

## Machine Learning Model

- Algorithm: [your algorithm, e.g. Random Forest]
- Accuracy: [__ %]   Precision: [__ %]   Recall: [__ %]   F1-score: [__ %]

## Tech Stack

- Language: [e.g. Python]
- ML library: [e.g. scikit-learn]
- Web framework / front end: [e.g. Flask, HTML, CSS, JavaScript]

## Project Structure

```
AI-Phishing-Website-Detector/
├── app.py                  # web application  [rename to your file]
├── model.pkl               # trained model    [rename to your file]
├── dataset.csv             # UCI Phishing Websites dataset
├── notebook.ipynb          # model training   [rename to your file]
├── templates/ static/      # web pages, CSS, JS
├── requirements.txt
└── README.md
```

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/AI-Phishing-Website-Detector.git
cd AI-Phishing-Website-Detector

# 2. Install the required libraries
pip install -r requirements.txt

# 3. Start the application
python app.py
```

Then open the address shown in the terminal (for example http://127.0.0.1:5000) in your browser.

## Author

M.V.SASHMITHA
B.E. CSE, Rajalakshmi Institute of Technology
Faculty In-charge: S. Avudai Selvi

## Disclaimer

This is an academic prototype. It is not a replacement for professional security software.
