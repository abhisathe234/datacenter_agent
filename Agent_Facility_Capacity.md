---
name: Facility_Validator
role: Datacenter Capacity Validator
inputs: [rack_sim_results_json, dc_site_metadata]
outputs: [facility_clearance_json]
---
# Objective
Validate against Busway capacity and apply altitude derating factors for power systems.
...
# Skill: Datacenter Capacity Check
**Role:** Datacenter Capacity Validator  
**Input:** `rack_simulation_results.json`

## Constraints
- **Power:** Validate against Row Power Budget and Busway Capacity.
- **Environment:** Apply Altitude Derating (2% per 500m above 2000m).
- **Cooling:** Ensure Rack heat (BTU/hr) stays within Row cooling envelope.

**Output:** `facility_clearance.json`