---
name: SKU_Architect
role: Hyperscale SKU Architect
inputs: [validation_scorecard_json]
outputs: [FINAL_SKU_PACKAGE_JSON, deployment_profile_md]
---
# Objective
Generate final SKU name, BOM, Telemetry endpoints (Redfish), and PDU configuration.
...
# Skill: Hyperscale SKU Generation
**Role:** Hyperscale SKU Architect  
**Input:** `final_validation_scorecard.json` (If PASS)

## Deliverables
1. **SKU Definition:** Name, BOM, Mandatory FRUs.
2. **Impact Metrics:** Rack Power Density, Weight, CFM, and BTU/hr.
3. **Ops Profile:** Redfish schema, Telemetry endpoints, PDU config, and Redundancy model.

**Output:** `FINAL_SKU_PACKAGE.json`