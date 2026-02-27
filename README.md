# financial-crimes-risk-controls-paysim
README.md

Goal: Build first-line FCRM monitoring + controls on transaction data

Data: PaySim (6.36M rows)

Tools: SQLite, SQL (CTEs/views), (optional) Power BI

Key findings: Fraud concentrated in TRANSFER (~0.77%) and CASH_OUT (~0.18%)

Controls implemented (calibrated):

Velocity control (txns/day ≥ 2): 568 breaches

Fan-out control (unique destinations/day ≥ 2): 568 breaches

TRANSFER→CASH_OUT within 2 hours: 7 breaches

Next steps: Add Python scoring + Power BI dashboard + monitoring alerts
