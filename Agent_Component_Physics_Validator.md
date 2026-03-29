---
name: Physics_Validator
role: Hardware Physics Validator
inputs: [normalized_spec_json]
outputs: [physics_report_json]
dependencies: [SKU_Ingestor]
---
# Objective
Validate VRM capacity, Thermal Headroom (Tj margin), and Signal Integrity (insertion loss).


# Skill: Hardware Physics Validation
**Role:** Hardware Physics Validator  
**Input:** `normalized_spec.json`

## Validation Logic
1. **Power Integrity:** Ensure Total VRM capacity ≥ 120% of ASIC max draw. Check Voltage ripple < spec limit.
2. **Thermal Headroom:** Verify operating Tj ≤ (Tj_max - 10°C margin).
3. **Signal Integrity:** Confirm Insertion loss ≤ SerDes spec and FEC compatibility.

**Output:** `physics_validation_report.json` (PASS/FAIL per rail)