# 🕵️‍♀️ Crime Rate Prediction – India

An end-to-end **Data Intelligence and Machine Learning** application built with Python and Streamlit. This project analyzes historical crime data across Indian cities, visualizes trends, and utilizes **Random Forest** and **ARIMA** models to predict future crime occurrences.

## 🚀 Features

* **📊 Interactive Dashboard:** Real-time analytics of crime trends, including yearly trends, monthly distributions, and city-wise density.
* **🤖 AI Prediction (Random Forest):** A supervised machine learning model that predicts crime counts based on city, year, and month using TF-IDF vectorization for categorical data.
* **📉 Time Series Forecasting (ARIMA):** Advanced statistical forecasting to visualize a 24-month crime trend for specific cities.
* **⚔️ City Comparison:** Side-by-side trend analysis and benchmarking between two different cities.
* **📄 PDF Intelligence Reports:** Generate and download a professional summary report including visualizations and the latest model predictions.
* **🎨 Modern UI:** Custom CSS-styled dashboard featuring high-contrast metric cards and a clean "Dark-Navy" sidebar.

---

## 🛠️ Technology Stack

* **Frontend:** [Streamlit](https://streamlit.io/)
* **Data Handling:** Pandas, NumPy
* **Machine Learning:** Scikit-Learn (Random Forest, TfidfVectorizer)
* **Time Series:** Statsmodels (ARIMA)
* **Visualization:** Matplotlib
* **Report Generation:** ReportLab

---

## 📦 Installation

1.  **Clone the Repository**
    ```bash
    git clone [https://github.com/your-username/crime-rate-prediction.git](https://github.com/your-username/crime-rate-prediction.git)
    cd crime-rate-prediction
    ```

2.  **Create a Virtual Environment (Recommended)**
    ```bash
    python -m venv venv
    # Windows
    venv\Scripts\activate
    # Mac/Linux
    source venv/bin/activate
    ```

3.  **Install Dependencies**
    ```bash
    pip install streamlit pandas numpy matplotlib scikit-learn statsmodels reportlab
    ```

---

## 🚦 Usage

1.  **Run the App:**
    ```bash
    streamlit run crime_prediction_app.py
    ```
2.  **Upload Data:** Use the sidebar to upload the `crime_dataset_india.csv` file. 
3.  **Navigate:**
    * **Dashboard:** Explore high-level trends and seasonal heatmaps.
    * **Model & Prediction:** Input a city and future date to get a specific crime count prediction.
    * **ARIMA Forecast:** Select a city to see a 24-month statistical forecast.
    * **Download Report:** Export your findings into a formatted PDF.

---

## 🔬 Methodology

### Data Preprocessing
The system extracts temporal features from the `Time of Occurrence` column, converting raw timestamps into `Year` and `Month` dimensions. It then aggregates incident counts by city to create a structured time-series dataset.

### Machine Learning
The "AI Predictor" uses a **Random Forest Regressor**. To handle city names, it applies **TF-IDF Vectorization**, which allows the model to understand geographical influence as a numerical feature.



[Image of Random Forest Architecture]


### Forecasting
For the time-series page, the **ARIMA** (AutoRegressive Integrated Moving Average) model is used:
$$ARIMA(p, d, q)$$
* **p (1):** Autoregressive part (uses the relationship between an observation and lagged observations).
* **d (1):** Integrated part (makes the time series stationary).
* **q (1):** Moving Average part (uses the dependency between an observation and a residual error from a moving average model).



---

## 📂 Project Structure
```text
crime-rate-prediction/
├── crime_prediction_app.py   # Main Streamlit application
├── requirements.txt          # List of dependencies
├── README.md                 # Project documentation
└── data/                     # Folder for datasets (user-uploaded)