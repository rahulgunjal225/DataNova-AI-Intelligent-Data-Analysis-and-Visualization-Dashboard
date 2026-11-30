# 🚀 DataNova AI – Intelligent Data Analysis and Visualization Dashboard

**DataNova AI** is an intelligent, web-based data analysis platform built using Python and Flask. It helps users upload datasets, clean data, generate interactive visualizations, discover meaningful insights, and download detailed PDF reports.

The platform simplifies the data analysis process by combining automated data processing, statistical analysis, interactive charts, and rule-based AI insights in one dashboard.

## ✨ Key Features

- **Interactive Dashboard:** View dataset summaries, total rows, columns, missing values, and duplicate records.
- **Dataset Upload:** Upload CSV and Excel files for analysis.
- **Automated Data Cleaning:** Detect and handle missing values, duplicates, and inconsistent data.
- **Data Visualization:** Generate interactive Bar Charts, Line Charts, Pie Charts, Histograms, Scatter Plots, and Correlation Heatmaps.
- **AI-Powered Insights:** Discover patterns, trends, outliers, correlations, and useful recommendations.
- **Data Search & Filtering:** Search and filter dataset records easily.
- **PDF Report Generation:** Download detailed data analysis reports.
- **Dynamic Analysis:** Automatically adapts to different datasets and column types.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Backend | Flask |
| Data Processing | Pandas, NumPy |
| Statistical Analysis | Scikit-learn |
| Data Visualization | Plotly |
| Frontend | HTML5, CSS3, JavaScript |
| PDF Generation | ReportLab |
| Development Tool | VS Code |
| Version Control | Git, GitHub |

## 📂 Project Structure

```text
DataNova-AI/
│
├── app.py
├── requirements.txt
├── README.md
├── LICENSE
│
├── services/
│   ├── data_store.py
│   ├── cleaning.py
│   ├── analytics.py
│   ├── visualization.py
│   ├── insights.py
│   ├── filtering.py
│   ├── report_generator.py
│   └── json_utils.py
│
├── templates/
│   └── index.html
│
├── static/
│   ├── css/
│   │   └── style.css
│   └── js/
│
└── uploads/
```

## ⚙️ Installation and Setup

Follow these steps to run DataNova AI on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/rahulgunjal225/DataNova-AI-Intelligent-Data-Analysis-and-Visualization-Dashboard.git
```

### 2. Navigate to Project Directory

```bash
cd DataNova-AI-Intelligent-Data-Analysis-and-Visualization-Dashboard
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
python app.py
```

### 7. Open in Browser

```text
http://127.0.0.1:5000
```

## 📊 How to Use DataNova AI

1. Open the DataNova AI dashboard.
2. Upload a CSV or Excel dataset.
3. Explore dataset statistics and summaries.
4. Identify missing values and duplicate records.
5. Clean the dataset using available cleaning options.
6. Generate interactive visualizations.
7. Explore automatically generated AI insights.
8. Download the final analysis report in PDF format.

## 🧠 AI and Data Analysis Capabilities

DataNova AI uses statistical and rule-based techniques to generate meaningful insights from uploaded datasets.

- Missing value analysis
- Duplicate record detection
- Outlier detection using the IQR method
- Correlation analysis
- Distribution and skewness analysis
- Trend detection
- Automated recommendations

**Note:** AI insights are generated using statistical and rule-based logic. No external AI API key is required.

## 🔮 Future Enhancements

- Integration with advanced Machine Learning models.
- Predictive analytics and forecasting.
- User authentication and personalized dashboards.
- More advanced visualization options.
- Cloud deployment and database integration.

## 👨‍💻 Developer

**Rahul Gunjal**


GitHub: [@rahulgunjal225](https://github.com/rahulgunjal225)

LinkedIn: [Rahul Gunjal](https://linkedin.com/in/rahul-gunjal-bb4657330)

## 📄 License

See the [LICENSE](LICENSE) file for licensing information.

---

⭐ If you find this project useful, consider giving it a star on GitHub!

**DataNova AI – Transforming Raw Data into Meaningful Insights.**
