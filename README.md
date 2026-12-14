# Fraud Detection Analysis Project

## 📊 Cấu trúc dự án (Project Architecture)

```plaintext
fraud-detection-analysis/
├── data/
│   ├── download_data.py         # Script tự động hóa tải dữ liệu (có thể dùng Kaggle API)
│   └── creditcard.csv           # File dữ liệu thô (đưa vào .gitignore để không đẩy file nặng lên GitHub)
├── notebooks/                   # Nơi thực hiện các bước phân tích chính
│   ├── 00_Data_Wrangling.ipynb  # Notebook 0: Làm sạch, kiểm tra missing values, ép kiểu
│   ├── 01_Exploratory_Analysis.ipynb # Notebook 1: EDA, phân tích phân phối, tương quan
│   └── 02_Model.ipynb           # Notebook 2: Xử lý mất cân bằng dữ liệu & Huấn luyện mô hình ML
├── src/                         # Thư mục chứa các hàm Python dùng chung (nếu có)
│   └── utils.py
├── requirements.txt             # Danh sách thư viện (pandas, scikit-learn, xgboost, imbalanced-learn)
└── README.md                    # Tài liệu giới thiệu dự án cực kỳ chi tiết

```

## 🚀 Hướng dẫn cài đặt
Để cài đặt toàn bộ thư viện cho dự án, chạy lệnh sau trong Terminal:
```powershell
pip install -r requirements.txt
```
