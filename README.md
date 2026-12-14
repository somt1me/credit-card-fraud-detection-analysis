# Fraud Detection Analysis Project

## 📊 Project Architecture

```plaintext
fraud-detection-analysis/
├── data/
│   ├── download_data.py         # Data download automation script (can use the Kaggle API)
│   └── creditcard.csv           # Raw data file (add to .gitignore to avoid pushing large files to GitHub)
├── notebooks/                   # Where the main analysis steps are performed
│   ├── 00_Data_Wrangling.ipynb  # Notebook 0: Data cleaning, checking for missing values, and type casting
│   ├── 01_Exploratory_Analysis.ipynb # Notebook 1: EDA, distribution analysis, and correlation
│   └── 02_Model.ipynb           # Notebook 2: Handling Data Imbalance & Training ML Models
├── src/                         # Directory containing shared Python functions (if any)
│   └── utils.py
├── requirements.txt             # List of libraries
└── README.md                    # Tài liệu giới thiệu dự án 

```

## 🚀 Installation instructions
To install all libraries for the project, run the following command in the Terminal:
```powershell
pip install -r requirements.txt
```
