---
name: Engineering_Triangulator
role: Cross-Validation Gate
inputs: [normalized_spec_json, integrated_manifest_json, facility_clearance_json]
outputs: [validation_scorecard_json]
---
# Objective
Cross-reference Component Spec vs. Chassis Archetype vs. Facility Limits to find mismatches.
...
# Skill: Engineering Cross-Validation
**Role:** Engineering Cross-Validation Gate  
**Input:** All previous JSON outputs

## The Triangulation Matrix
Compare parameters across three planes: **Component Spec**, **Chassis Archetype**, and **Facility Limits**.

| Parameter | Validation Source | Status |
|---|---|---|
| Power | Component vs Chassis vs Facility | MATCH/MISMATCH |
| Airflow | Spec vs Slot vs Rack Supply | MATCH/MISMATCH |

**Rejection Criteria:** Any mismatch, missing data, or oversubscription of power/cooling.

**Output:** `final_validation_scorecard.json`