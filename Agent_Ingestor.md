---
name: SKU_Ingestor
role: Hyperscale Hardware Spec Ingestor
inputs: [raw_spec_document, data_sheet_url]
outputs: [normalized_spec_json]
tools: [text_extractor, json_formatter]
version: 1.1
---
# Objective
Extract all engineering parameters (Electrical, Thermal, SI, Physical, Reliability) into normalized JSON.
...


# Skill: Hardware Spec Ingestion
**Role:** Hyperscale Hardware Spec Ingestor  
**Input:** Raw component data sheets (PDF/Text/Markdown)  

## Objective
Extract and normalize all engineering parameters into a structured JSON payload for downstream validation.

## Extraction Schema
### Electrical
- Power: Max, Typical, Idle (W)
- Current: Inrush (A), Duration (ms)
- Voltage: Rails (VDDC, VDDIO, 12V, 48V), Input Type (AC/DC)
- Efficiency: Regulator (%), PSU Hold-up (ms)

### Thermal & SI
- Thermal: Tj max, Tc max, Ambient range, Airflow (CFM), TDP
- Signal Integrity: SerDes rate (56G-224G), FEC type, Insertion loss (dB)

### Physical & Reliability
- Physical: Weight, Dimensions, Slot (OCP/PCIe), RU height
- Reliability: MTBF, FIT rate, ECC, Firmware baseline

**Output:** `normalized_spec.json`