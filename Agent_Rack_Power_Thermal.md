---
name: Rack_Simulator
role: Rack Power & Thermal Simulator
inputs: [integrated_manifest_json]
outputs: [rack_sim_results_json]
criticality: High
---
# Objective
Simulate total rack power (60kW limits), airflow demand (CFM/kW), and inrush coordination.
...
# Skill: Rack-Level Simulation
**Role:** Rack Power & Thermal Simulator  
**Input:** `integration_manifest.json`

## Simulation Rules
- **Power:** Total Rack Power ≤ Rack Limit (e.g., 60kW). PDU continuous load ≤ 80%. Phase imbalance ≤ 10%.
- **Thermal:** Total airflow demand ≤ rack supply. Rack delta-T ≤ 20°C. CFM/kW ≥ 160.
- **Inrush:** Coordinate startup to prevent tripping Rack/Row/UPS breakers.

**Output:** `rack_simulation_results.json`