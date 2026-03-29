---
name: Chassis_Integrator
role: Mechanical & Interface Integrator
inputs: [physics_report_json, chassis_profile]
outputs: [integrated_manifest_json]
---
# Objective
Map component pinouts to backplanes and verify physical RU/Slot fitment.
...

# Skill: Chassis Integration Logic
**Role:** Mechanical & Interface Integrator  
**Input:** `physics_validation_report.json` + Chassis Archetype

## Integration Logic
- Validate physical fitment (Dimensions vs. Slot RU).
- Map component pinout to Chassis backplane/midplane.
- Verify connector power rating vs. component max draw.

**Output:** `integration_manifest.json`