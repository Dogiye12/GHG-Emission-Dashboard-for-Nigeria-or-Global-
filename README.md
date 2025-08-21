# 🌍 GHG Emission Dashboard — Nigeria or Global (Synthetic)

This repository hosts a **Streamlit-powered dashboard** for exploring **synthetic greenhouse gas (GHG) emissions data** for **Nigeria** or **Global regions**. The project is designed for **prototyping, visualization, and educational purposes**, and does **not** use real emissions inventories.

---

## ✨ Features

* 📊 **Interactive Dashboard** with Streamlit
* 🗺️ Switch between **Nigeria** and **Global** synthetic datasets
* ⏳ Filter emissions by **year range, sector, and gas type**
* 🔢 **Key Performance Indicators (KPIs)** such as total emissions, YoY change, CAGR, and leading sector
* 📈 **Visualizations**:

  * Time series trends
  * Stacked area by sector
  * Sector–Gas bar breakdowns
  * Heatmaps (Sector × Year)
  * Scatter plots (Emissions vs Uncertainty)
* ⬇️ **Export filtered datasets** to CSV
* 🔄 Adjustable random seed and optional noise injection for *what‑if* scenarios

---

## 📂 Project Structure

```
├── app.py                        # Streamlit dashboard application
├── GHG_Emissions_Nigeria_Synthetic.xlsx   # Sample Nigeria dataset (synthetic)
├── requirements.txt              # Python dependencies
└── README.md                     # Project documentation
```

---

## 🛠️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/GHG-Emission-Dashboard-for-Nigeria-or-Global.git
cd GHG-Emission-Dashboard-for-Nigeria-or-Global
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
source venv/bin/activate   # Linux / Mac
venv\Scripts\activate      # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Streamlit app

```bash
streamlit run app.py
```

The dashboard will launch in your default web browser at `http://localhost:8501`.

---

## 📊 Synthetic Data Generation

The data is **synthetically generated** to mimic realistic patterns of GHG emissions:

* **Nigeria dataset**: sector-level trends with policy-related dips (e.g., 2012, 2020)
* **Global dataset**: regional and country-level splits with macroeconomic cycles
* Includes uncertainty estimates (%) and gas-specific emission factors

The dataset ensures **>100 data points** for meaningful analysis.

---

## 📈 Example Visuals

* Total Emissions over time (line chart)
* Stacked emissions by sector
* Gas distribution by sector in the latest year
* Sector vs Year heatmap
* Scatter of uncertainty vs emissions

---

## 📤 Data Export

Users can download filtered data as **CSV** directly from the dashboard. Additionally, a sample Excel dataset (`GHG_Emissions_Nigeria_Synthetic.xlsx`) is included in the repo for quick reference.

---

## ⚠️ Disclaimer

This project uses **synthetic (fake) data**. Values do **not represent actual emissions inventories**. It is meant for **demonstration, research prototyping, and educational purposes only**.

---

## 🚀 Future Improvements

* Add **real-world datasets** when available (e.g., UNFCCC, EDGAR)
* Integrate **forecasting models** for emissions trajectories
* Build **policy scenario simulators**
* Deploy online for public access

---

## 🤝 Contributing

Contributions are welcome! Please fork the repo, create a new branch, and submit a pull request.

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👤 Author

Developed by **\[Amos Meremu Dogiye]** — 2025

Github: [(https://github.com/Dogiye12/)]
