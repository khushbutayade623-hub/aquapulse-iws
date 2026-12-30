import streamlit as st
import pandas as pd
import numpy as np
from sklearn.ensemble import IsolationForest
import plotly.graph_objects as go
import time

# --- PAGE CONFIG ---
st.set_page_config(
    page_title="AquaPulse IWS | Municipal Command Center",
    page_icon="20261224_161615_0000.png",
    layout="wide",
    initial_sidebar_state="expanded"
)

# --- NATIVE APP & DARK SCADA THEME STYLING ---
st.markdown("""
<style>
    #MainMenu {visibility: hidden;}
    footer {visibility: hidden;}
    header {visibility: hidden;}
    .block-container {padding-top: 1.5rem; padding-bottom: 1rem;}

    .stApp {
        background: radial-gradient(circle at top right, #0f2942 0%, #060b14 60%);
        color: #f8fafc;
        font-family: 'Inter', sans-serif;
    }

    div[data-testid="stMetric"] {
        background: rgba(15, 35, 60, 0.75);
        backdrop-filter: blur(12px);
        border: 1px solid rgba(0, 229, 255, 0.3);
        border-radius: 16px;
        padding: 18px 22px;
        box-shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
    }
    div[data-testid="stMetricLabel"] {
        color: #38bdf8 !important;
        font-weight: 600;
        letter-spacing: 0.5px;
    }
    div[data-testid="stMetricValue"] {
        color: #ffffff !important;
        font-size: 1.9rem !important;
        font-weight: 700;
    }

    .stTabs [data-baseweb="tab-list"] {
        gap: 12px;
        background-color: rgba(15, 35, 60, 0.5);
        padding: 8px;
        border-radius: 14px;
        border: 1px solid rgba(56, 189, 248, 0.2);
    }
    .stTabs [data-baseweb="tab"] {
        border-radius: 10px;
        padding: 10px 20px;
        color: #94a3b8;
        font-weight: 600;
    }
    .stTabs [aria-selected="true"] {
        background-color: #0284c7 !important;
        color: #ffffff !important;
    }

    section[data-testid="stSidebar"] {
        background-color: #070e1a;
        border-right: 1px solid rgba(0, 229, 255, 0.2);
    }

    .whatsapp-card {
        background-color: #0b141a;
        border-left: 5px solid #25D366;
        border-radius: 12px;
        padding: 16px;
        color: #e9edef;
        font-family: sans-serif;
        box-shadow: 0 4px 15px rgba(0,0,0,0.5);
        margin-top: 10px;
    }
</style>
""", unsafe_allow_html=True)

# --- MULTI-CITY MUNICIPAL DATABASE ---
CITIES = {
    "Jalgaon (Ward 12 - Sector 4)": {
        "ward": "Jalgaon Ward 12 • Sector 4 DMA",
        "coords": [[21.0077, 75.5626], [21.0120, 75.5680], [21.0045, 75.5590]],
        "base_flow": 502.0,
        "dept": "Jalgaon City Municipal Corporation (JCMC)"
    },
    "Pune (Kothrud - DMA Zone 3)": {
        "ward": "Pune Kothrud • DMA Zone 3",
        "coords": [[18.5074, 73.8077], [18.5110, 73.8120], [18.5030, 73.8040]],
        "base_flow": 840.0,
        "dept": "Pune Municipal Corporation (PMC)"
    },
    "Mumbai (Andheri West - Zone K)": {
        "ward": "Mumbai Andheri West • Zone K",
        "coords": [[19.1364, 72.8296], [19.1400, 72.8340], [19.1320, 72.8250]],
        "base_flow": 1250.0,
        "dept": "Brihanmumbai Municipal Corporation (BMC)"
    },
    "Nashik (Panchavati - Sector 2)": {
        "ward": "Nashik Panchavati • Sector 2",
        "coords": [[20.0080, 73.7920], [20.0120, 73.7960], [20.0040, 73.7880]],
        "base_flow": 620.0,
        "dept": "Nashik Municipal Corporation (NMC)"
    },
    "Nagpur (Dharampeth - Zone 4)": {
        "ward": "Nagpur Dharampeth • Zone 4",
        "coords": [[21.1396, 79.0604], [21.1430, 79.0650], [21.1350, 79.0560]],
        "base_flow": 710.0,
        "dept": "Nagpur Municipal Corporation (NMC)"
    }
}

# --- SIDEBAR SIMULATOR CONTROLS ---
st.sidebar.markdown("## 🏙️ Municipal Zone")
selected_city = st.sidebar.selectbox("Select City / Municipality:", list(CITIES.keys()), index=0)
city_info = CITIES[selected_city]

st.sidebar.markdown("## 🎛️ Pipeline Control Deck")
live_pulse = st.sidebar.toggle("🟢 Auto-Stream Live Telemetry", value=False)

supply_state = st.sidebar.radio(
    "Select IWS Supply Phase:",
    [
        "Phase 1: Dry Mode (Depressurized)",
        "Phase 2: Surge Masking (First 15m)",
        "Phase 3: Steady Flow (Active)"
    ],
    index=2
)

st.sidebar.markdown("---")
st.sidebar.markdown("### ⚠️ Fault Injection (Demo)")
inject_leak = st.sidebar.toggle("🚨 Trigger Underground Pipe Burst", value=False)
inject_suction = st.sidebar.toggle("☣️ Trigger Sewage Vacuum Suction", value=False)

# --- TOP APP HEADER ---
col_logo, col_title, col_badge = st.columns([1, 6, 2])
with col_logo:
    try:
        st.image("20261224_161615_0000.png", width=85)
    except Exception:
        st.markdown("## 💧")
with col_title:
    st.markdown("<h1 style='margin:0; color:#00e5ff; font-size:2.1rem;'>AquaPulse IWS</h1>", unsafe_allow_html=True)
    st.markdown(f"<p style='margin:0; color:#94a3b8;'><b>Team STORMBREAKER</b> • {city_info['dept']}</p>", unsafe_allow_html=True)
with col_badge:
    st.markdown(f"""
    <div style='background:rgba(16,185,129,0.15); border:1px solid #10b981; border-radius:20px; padding:8px 14px; text-align:center; margin-top:12px;'>
        <span style='color:#10b981; font-weight:700;'>● AMRUT 2.0 LIVE</span><br>
        <span style='color:#cbd5e1; font-size:0.8rem;'>{city_info['ward']}</span>
    </div>
    """, unsafe_allow_html=True)

st.markdown("<br>", unsafe_allow_html=True)

# --- REAL-TIME TELEMETRY ENGINE ---
seed_val = int(time.time()) if live_pulse else 42
np.random.seed(seed_val % 10000)

base_q = city_info["base_flow"]
time_steps = pd.date_range("2026-12-30 06:00", periods=60, freq="1min")
q_in = np.random.normal(base_q, 4.0, 60)
q_out = q_in - np.random.normal(4.2, 1.3, 60)
pressure = np.random.normal(0.46, 0.01, 60)

if "Phase 1" in supply_state:
    q_in = np.zeros(60)
    q_out = np.zeros(60)
    pressure = np.random.normal(0.01, 0.004, 60)
    if inject_suction:
        pressure[-15:] = np.random.normal(-0.08, 0.01, 15)

elif "Phase 2" in supply_state:
    q_in = np.random.uniform(base_q * 1.35, base_q * 1.85, 60)
    q_out = np.random.uniform(base_q * 0.5, base_q * 1.5, 60)
    pressure = np.random.uniform(0.82, 1.16, 60)

elif "Phase 3" in supply_state:
    if inject_leak:
        q_out[40:] = q_out[40:] - np.random.normal(base_q * 0.30, 8, 20)
        pressure[40:] = pressure[40:] - 0.19

df = pd.DataFrame({
    "Time": time_steps,
    "Inlet_Flow_LPM": np.round(q_in, 1),
    "Outlet_Flow_LPM": np.round(q_out, 1),
    "Pressure_MPa": np.round(pressure, 3)
})
df["Mass_Balance_Loss"] = np.round(df["Inlet_Flow_LPM"] - df["Outlet_Flow_LPM"], 1)

# --- ISOLATION FOREST ANOMALY MODEL ---
iso_forest = IsolationForest(contamination=0.05, random_state=42)
iso_forest.fit(np.random.normal(4.2, 2, (200, 1)))
df["ML_Anomaly"] = iso_forest.predict(df[["Mass_Balance_Loss"]])
latest = df.iloc[-1]

# --- TOP KPI ROW ---
k1, k2, k3, k4 = st.columns(4)
k1.metric("DMA Inlet (Q_in)", f"{latest['Inlet_Flow_LPM']} L/m", "LoRaWAN 865 MHz")
k2.metric("DMA Outlet (Q_out)", f"{latest['Outlet_Flow_LPM']} L/m", f"ΔQ: {latest['Mass_Balance_Loss']} L/m")
k3.metric("Water Loss Rate", f"{latest['Mass_Balance_Loss']} L/m", "Isolation Forest AI")
k4.metric("Pipeline Pressure", f"{latest['Pressure_MPa']} MPa", "0–1.2 MPa Transducer")

st.markdown("<br>", unsafe_allow_html=True)

# --- APP NAVIGATION TABS ---
tab1, tab2, tab3 = st.tabs(["📡 Live Command Center", "🧠 AI Hydraulic Analytics", "📲 Automated Field Alerts"])

with tab1:
    if "Phase 1" in supply_state:
        if latest["Pressure_MPa"] < 0:
            st.error(f"☣️ **CRITICAL SEWAGE SUCTION ALERT:** Negative vacuum pressure (-0.08 MPa) in **{city_info['ward']}**! High contamination risk.")
        else:
            st.info("💤 **DRY MODE (IDLE):** Supply off. ESP32 nodes in Ultra-Low Power Sleep; vacuum watch active.")
    elif "Phase 2" in supply_state:
        st.warning("🛡️ **SURGE MASKING ACTIVE:** Morning valve-opening pressure spikes (1.10+ MPa) suppressed. **0 False Alarms.**")
    elif "Phase 3" in supply_state:
        if latest["ML_Anomaly"] == -1 and latest["Mass_Balance_Loss"] > 25:
            st.error(f"🚨 **UNDERGROUND PIPE BURST CONFIRMED:** AI flagged **{latest['Mass_Balance_Loss']} L/min** water loss in **{city_info['ward']}**!")
        else:
            st.success(f"✅ **SYSTEM OPTIMAL ({city_info['ward']}):** Inlet and outlet volumes balanced. Zero leaks detected.")

    col_chart, col_map = st.columns([3, 2])
    with col_chart:
        st.markdown("#### 📈 Real-Time Flow Signature")
        fig = go.Figure()
        fig.add_trace(go.Scatter(x=df["Time"], y=df["Inlet_Flow_LPM"], name="Inlet (Q_in)", line=dict(color="#00e5ff", width=3)))
        fig.add_trace(go.Scatter(x=df["Time"], y=df["Outlet_Flow_LPM"], name="Outlet (Q_out)", line=dict(color="#10b981", width=3)))
        fig.update_layout(
            paper_bgcolor="rgba(15, 35, 60, 0.5)",
            plot_bgcolor="rgba(6, 11, 20, 0.8)",
            font=dict(color="#e2e8f0"),
            height=330,
            margin=dict(l=10, r=10, t=20, b=10),
            yaxis_title="Flow (L/min)",
            legend=dict(orientation="h", yanchor="bottom", y=1.02, xanchor="right", x=1)
        )
        st.plotly_chart(fig, use_container_width=True, config={"displayModeBar": False})

    with col_map:
        st.markdown(f"#### 🗺️ {selected_city.split(' ')[0]} GIS Zone Map")
        map_data = pd.DataFrame(city_info["coords"], columns=["lat", "lon"])
        st.map(map_data, zoom=13)
        st.caption(f"📍 Active DMA: {city_info['ward']} | Node Cost: ₹3,500")

with tab2:
    st.markdown(f"#### 🔬 Pressure & Mass-Balance Logs — {city_info['ward']}")
    fig_p = go.Figure()
    fig_p.add_trace(go.Scatter(x=df["Time"], y=df["Pressure_MPa"], name="Pressure (MPa)", fill='tozeroy', line=dict(color="#f59e0b", width=3)))
    fig_p.update_layout(
        paper_bgcolor="rgba(15, 35, 60, 0.5)",
        plot_bgcolor="rgba(6, 11, 20, 0.8)",
        font=dict(color="#e2e8f0"),
        height=260,
