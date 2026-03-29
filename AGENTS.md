# Agent Cookbook

This project contains seven specialized agents. Refer to the specific instructions in each file below, based on the user's task.

## Available Agent Skills

1. **Hyperscale Hardware Spec Ingestor:**  
   Extracts all electrical, thermal, signal integrity, physical, and reliability engineering parameters into normalized JSON.  
   → [Agent_Ingestor.md](Agent_Ingestor.md)

2. **Hardware Physics Validator:**  
   Confirms power integrity, thermal headroom, and signal integrity limits, separating physics validation from infrastructure.  
   → [Agent_Component_Physics_Validator.md](Agent_Component_Physics_Validator.md)

3. **Chassis Integrator:**  
   Integrates validated component data to define chassis-level assembly rules and constraints (sequence implied).  
   → [Agent_Chassis_Integrator.md](Agent_Chassis_Integrator.md)

4. **Rack Power & Thermal Simulator:**  
   Simulates power, thermal rules, airflow direction, and inrush coordination at the rack level.  
   → [Agent_Rack_Power_Thermal.md](Agent_Rack_Power_Thermal.md)

5. **Datacenter Capacity Validator:**  
   Validates SKUs against facility constraints, including rack power budget, busway capacity, and cooling capacity.  
   → [Agent_Facility_Capacity.md](Agent_Facility_Capacity.md)

6. **Engineering Cross-Validation Gate:**  
   Triangulates and validates all parameters across component spec, chassis archetype, and facility limits.  
   → [Agent_Triangulator.md](Agent_Triangulator.md)

7. **Hyperscale SKU Architect:**  
   Generates SKU definitions, calculates rack impact (e.g., power density, BTU/hr), and defines fleet operations profiles.  
   → [Agent_SKU_Architect.md](Agent_SKU_Architect.md)

## Usage Instructions

When a task matches one of the descriptions above, read the corresponding `.md` file to follow its specific logic and constraints. Use code with caution.

---
