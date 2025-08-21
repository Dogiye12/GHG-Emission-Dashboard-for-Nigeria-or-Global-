# app.py
# GHG-Emission-Dashboard-for-Nigeria-or-Global (Synthetic Data)
# -------------------------------------------------------------
# Run with:  streamlit run app.py
# Python 3.9+ recommended. Requires: streamlit, pandas, numpy, plotly

import math
import io
import numpy as np
import pandas as pd
import plotly.express as px
import streamlit as st

# ----------------------------
# Page & global configuration
# ----------------------------
st.set_page_config(
    page_title="GHG Emission Dashboard — Nigeria or Global (Synthetic)",
    page_icon="🌍",
    layout="wide",
)

st.markdown("""
# 🌍 GHG Emission Dashboard — Nigeria or Global (Synthetic)
This dashboard uses **synthetic** (fake but realistic-looking) data for exploration, demos, and prototyping.
You can switch between **Nigeria** and **Global** modes and filter by years, sectors, and gases.
""")

# ----------------------------
# Synthetic data generation
# ----------------------------
SECTORS = [
    "Energy",
    "Industry",
    "Agriculture",
    "Waste",
    "LULUCF",
    "Transport",
]
GASES = ["CO2", "CH4", "N2O", "F-gases"]
REGIONS = ["Africa", "Asia", "Europe", "North America", "South America", "Oceania"]
COUNTRIES_SAMPLE = {
    "Africa": ["Nigeria", "Egypt", "South Africa", "Kenya", "Ethiopia"],
    "Asia": ["China", "India", "Japan", "Indonesia", "Saudi Arabia"],
    "Europe": ["Germany", "France", "United Kingdom", "Italy", "Spain"],
    "North America": ["United States", "Canada", "Mexico"],
    "South America": ["Brazil", "Argentina", "Chile", "Colombia"],
    "Oceania": ["Australia", "New Zealand"],
}

@st.cache_data(show_spinner=False)
def generate_nigeria_data(start_year: int = 2000, end_year: int = 2024, seed: int = 42) -> pd.DataFrame:
    rng = np.random.default_rng(seed)
    years = np.arange(start_year, end_year + 1)

    records = []

    # Baseline emission factors (arbitrary for synthetic data)
    sector_base = {
        "Energy": 180.0,
        "Industry": 60.0,
        "Agriculture": 90.0,
        "Waste": 15.0,
        "LULUCF": 10.0,
        "Transport": 50.0,
    }
    gas_intensity = {"CO2": 1.0, "CH4": 0.18, "N2O": 0.05, "F-gases": 0.02}

    for y in years:
        # Macro trend: slow growth with noise, plus policy dips around 2012 and 2020
        trend = 1.0 + 0.012 * (y - years[0])
        policy_dip = 1.0 - (0.03 if y in (2012, 2020) else 0.0)
        macro = trend * policy_dip

        for s in SECTORS:
            for g in GASES:
                base = sector_base[s] * gas_intensity[g]
                seasonal = 1 + 0.05 * math.sin(2 * math.pi * (y - years[0]) / 7)
                noise = rng.normal(loc=1.0, scale=0.06)
                emissions = max(0.0, base * macro * seasonal * noise)
                uncertainty = np.clip(rng.normal(6, 2), 2, 15)  # percent
                records.append(
                    {
                        "Scope": "Nigeria",
                        "Year": int(y),
                        "Sector": s,
                        "Gas": g,
                        "Emissions_MtCO2e": emissions,
                        "Uncertainty_%": float(uncertainty),
                    }
                )

    df = pd.DataFrame.from_records(records)
    return df

@st.cache_data(show_spinner=False)
def generate_global_data(start_year: int = 2000, end_year: int = 2024, seed: int = 7) -> pd.DataFrame:
    rng = np.random.default_rng(seed)
    years = np.arange(start_year, end_year + 1)

    records = []
    # Region multipliers to simulate different scales
    region_scale = {
        "Africa": 3.2,
        "Asia": 15.0,
        "Europe": 6.0,
        "North America": 7.0,
        "South America": 2.8,
        "Oceania": 1.2,
    }
    sector_base = {s: np.clip(rng.normal(100, 25), 40, 200) for s in SECTORS}
    gas_intensity = {"CO2": 1.0, "CH4": 0.2, "N2O": 0.06, "F-gases": 0.03}

    for y in years:
        # Global macro trend + 2009 & 2020 dips
        trend = 1.0 + 0.015 * (y - years[0])
        macro = trend * (0.95 if y in (2009, 2020) else 1.0)
        for r in REGIONS:
            r_scale = region_scale[r]
            for s in SECTORS:
                for g in GASES:
                    base = sector_base[s] * gas_intensity[g] * r_scale
                    variability = rng.normal(1.0, 0.08)
                    cyc = 1 + 0.04 * math.sin(2 * math.pi * (y - years[0]) / 5)
                    emissions = max(0.0, base * macro * variability * cyc)
                    uncertainty = np.clip(rng.normal(5, 1.5), 2, 12)
                    for country in rng.choice(COUNTRIES_SAMPLE[r], size=rng.integers(1, 3)):
                        # Split regional value to 1–2 sampled countries for variety
                        share = rng.uniform(0.35, 0.65)
                        records.append(
                            {
                                "Scope": "Global",
                                "Region": r,
                                "Country": country,
                                "Year": int(y),
                                "Sector": s,
                                "Gas": g,
                                "Emissions_MtCO2e": emissions * share,
                                "Uncertainty_%": float(uncertainty),
                            }
                        )

    df = pd.DataFrame.from_records(records)
    return df

# ----------------------------
# Sidebar controls
# ----------------------------
with st.sidebar:
    st.header("Controls")
    scope = st.radio("Data scope", ["Nigeria", "Global"], horizontal=True)

    year_min, year_max = 2000, 2024
    years = st.slider("Years", min_value=year_min, max_value=year_max, value=(2010, 2024))

    sectors_sel = st.multiselect("Sectors", SECTORS, default=SECTORS)
    gases_sel = st.multiselect("Gases", GASES, default=GASES)

    st.divider()
    st.caption("Data options")
    seed = st.number_input("Random seed", min_value=0, value=42, step=1)
    add_noise = st.checkbox("Add extra noise (what-if)", value=False)

# ----------------------------
# Load data based on scope
# ----------------------------
if scope == "Nigeria":
    df = generate_nigeria_data(seed=seed)
else:
    df = generate_global_data(seed=seed)

# Filter by years, sectors, gases
mask = (
    df["Year"].between(years[0], years[1])
    & df["Sector"].isin(sectors_sel)
    & df["Gas"].isin(gases_sel)
)
filtered = df.loc[mask].copy()

if add_noise:
    rng = np.random.default_rng(seed + 123)
    jitter = rng.normal(1.0, 0.03, size=len(filtered))
    filtered["Emissions_MtCO2e"] *= jitter

# Guarantee >100 data points for the dashboard
assert len(filtered) >= 100, "Filter too strict — please broaden filters to ensure >100 data points."

# ----------------------------
# KPI Cards
# ----------------------------
col1, col2, col3, col4 = st.columns(4)

# Total emissions in selected period
total = filtered["Emissions_MtCO2e"].sum()

# YoY change based on last two available years
years_available = sorted(filtered["Year"].unique())
last_year = years_available[-1]
prev_year = years_available[-2] if len(years_available) > 1 else None

def year_total(df_, y):
    return df_.loc[df_["Year"] == y, "Emissions_MtCO2e"].sum()

yoy = None
if prev_year is not None:
    y_last = year_total(filtered, last_year)
    y_prev = year_total(filtered, prev_year)
    yoy = ((y_last - y_prev) / y_prev * 100) if y_prev != 0 else np.nan

# CAGR over the selected window
first_year = years_available[0]
first_total = year_total(filtered, first_year)
last_total = year_total(filtered, last_year)
period_years = max(1, last_year - first_year)
try:
    cagr = (last_total / first_total) ** (1 / period_years) - 1 if first_total > 0 else np.nan
except Exception:
    cagr = np.nan

# Top sector in the period
sector_totals = filtered.groupby("Sector")["Emissions_MtCO2e"].sum().sort_values(ascending=False)
leader_sector = sector_totals.index[0] if len(sector_totals) else "—"

col1.metric("Total emissions (MtCO2e)", f"{total:,.1f}")
col2.metric(
    f"YoY change ({prev_year}→{last_year})",
    f"{yoy:.1f}%" if yoy is not None and np.isfinite(yoy) else "—",
)
col3.metric("CAGR over period", f"{cagr*100:.2f}%" if np.isfinite(cagr) else "—")
col4.metric("Top sector (by total)", leader_sector)

st.divider()

# ----------------------------
# Charts
# ----------------------------
# 1) Time series — total emissions per year
annual = filtered.groupby("Year", as_index=False)["Emissions_MtCO2e"].sum()
fig_ts = px.line(
    annual,
    x="Year",
    y="Emissions_MtCO2e",
    markers=True,
    title="Total Emissions over Time",
    labels={"Emissions_MtCO2e": "MtCO2e"},
)
st.plotly_chart(fig_ts, use_container_width=True)

# 2) Stacked area by Sector over time
by_sector = filtered.groupby(["Year", "Sector"], as_index=False)["Emissions_MtCO2e"].sum()
fig_area = px.area(
    by_sector,
    x="Year",
    y="Emissions_MtCO2e",
    color="Sector",
    title="Emissions by Sector (Stacked)",
    labels={"Emissions_MtCO2e": "MtCO2e"},
)
st.plotly_chart(fig_area, use_container_width=True)

# 3) Bar chart by Sector for the latest year
latest_year_data = filtered.loc[filtered["Year"] == last_year]
bar_latest = latest_year_data.groupby(["Sector", "Gas"], as_index=False)["Emissions_MtCO2e"].sum()
fig_bar = px.bar(
    bar_latest,
    x="Sector",
    y="Emissions_MtCO2e",
    color="Gas",
    barmode="group",
    title=f"Sector–Gas Breakdown in {last_year}",
    labels={"Emissions_MtCO2e": "MtCO2e"},
)
st.plotly_chart(fig_bar, use_container_width=True)

# 4) Heatmap — Sector vs Year
heat = filtered.groupby(["Year", "Sector"], as_index=False)["Emissions_MtCO2e"].sum()
fig_heat = px.imshow(
    heat.pivot(index="Sector", columns="Year", values="Emissions_MtCO2e"),
    aspect="auto",
    title="Heatmap: Sector × Year (MtCO2e)",
)
st.plotly_chart(fig_heat, use_container_width=True)

# 5) Scatter — Emissions vs Uncertainty
sample_scatter = filtered.sample(min(800, len(filtered)), random_state=seed)
fig_scatter = px.scatter(
    sample_scatter,
    x="Uncertainty_%",
    y="Emissions_MtCO2e",
    color="Sector",
    hover_data=["Gas", "Year"],
    title="Uncertainty vs Emissions",
    labels={"Emissions_MtCO2e": "MtCO2e", "Uncertainty_%": "Uncertainty (%)"},
)
st.plotly_chart(fig_scatter, use_container_width=True)

st.divider()

# ----------------------------
# Data table & downloads
# ----------------------------
st.subheader("Data Table (Filtered)")
st.dataframe(
    filtered.sort_values(["Year", "Sector", "Gas"]).reset_index(drop=True),
    use_container_width=True,
    hide_index=True,
)

csv_buf = io.StringIO()
filtered.to_csv(csv_buf, index=False)
st.download_button(
    label="⬇️ Download filtered data (CSV)",
    data=csv_buf.getvalue(),
    file_name=f"GHG_{scope}_synthetic_{years[0]}_{years[1]}.csv",
    mime="text/csv",
)

st.caption(
    """
**Notes**
- All values are synthetic and do not represent real emission inventories.
- Units are **MtCO2e** after simple gas-intensity scaling for demonstration.
- Adjust the *Random seed* and *Add extra noise* to explore different what‑if scenarios.
"""
)
