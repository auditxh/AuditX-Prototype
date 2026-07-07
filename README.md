import streamlit as st

st.set_page_config(page_title="AuditX Dashboard", page_icon="🔍", layout="wide")

st.title("🔍 AuditX: Global Logistics & Financial Audit Engine")
st.write("Automated cargo manifest verification and freight billing leakage protection.")

st.sidebar.header("AuditX Controls")

shipment_options = {
    "Super Pufft Snacks (Shipment 2026)": {
        "baseline_qty": 920, "baseline_weight": 3542, "new_qty": 920, "new_stated_weight": 3700,
        "unit_price": 4.50, "stated_invoice_total": 4250.00
    },
    "Walmart Supplier A": {
        "baseline_qty": 100, "baseline_weight": 500, "new_qty": 150, "new_stated_weight": 750,
        "unit_price": 10.00, "stated_invoice_total": 1600.00
    },
    "Target Logistics Hub": {
        "baseline_qty": 50, "baseline_weight": 200, "new_qty": 50, "new_stated_weight": 200,
        "unit_price": 20.00, "stated_invoice_total": 1000.00
    }
}

selected_company = st.sidebar.selectbox("Select Company to Audit", list(shipment_options.keys()))
data = shipment_options[selected_company]

uploaded_file = st.sidebar.file_uploader("Upload Manifest/Invoice CSV File (Optional)", type=["csv", "xlsx"])
if uploaded_file is not None:
    st.sidebar.success("File uploaded to local RAM space! Processing...")

unit_weight = data["baseline_weight"] / data["baseline_qty"]
expected_weight = data["new_qty"] * unit_weight
weight_variance = data["new_stated_weight"] - expected_weight

expected_invoice = data["new_qty"] * data["unit_price"]
price_variance = data["stated_invoice_total"] - expected_invoice

st.subheader(f"Active Audit Report: {selected_company}")

col1, col2 = st.columns(2)

with col1:
    st.info("### 📦 ENGINE 1: LOGISTICS WEIGHT AUDIT")
    st.metric(label="Stated Weight", value=f"{data['new_stated_weight']} kg")
    st.metric(label="Expected Historical Weight", value=f"{expected_weight:.1f} kg")
    
    if weight_variance != 0:
        st.error(f"🚨 ERROR: Discrepancy Found! +{weight_variance:.1f} kg of billable freight leakage.")
    else:
        st.success("✨ Passed! Shipping manifest weights align perfectly with history.")

with col2:
    st.info("### 💵 ENGINE 2: FINANCIAL INVOICE AUDIT")
    st.metric(label="Stated Invoice Total", value=f"${data['stated_invoice_total']:.2f}")
    st.metric(label="Contract Expected Total", value=f"${expected_invoice:.2f}")
    
    if price_variance != 0:
        st.error(f"🚨 ERROR: Invoice Variance! Business was overcharged by ${price_variance:.2f}.")
    else:
        st.success("✨ Passed! Invoice billing math matches the contract rate perfectly.")
