# Flow Chart for Safety functions
## Brief
The flowchart begins with a starting point and moves to the next step of getting data. From there, it goes to a decision point to check if a value (referred to as "MV") is higher than a specified threshold. If it is, the flow proceeds to check if there has been a temperature change. If there has been a temperature change, it flows ends. If there hasn't been a temperature change, it triggers an emergency stop action. If the initial value of MV is not higher than the threshold, the flow ends.
```mermaid
flowchart LR
s["START"] -->getData["Get Data"]--> MVCheck{"is MV upper?"}
MVCheck -->|Yes| TempCheck["TempChangeCheck"] --> result{"Temperature change?"}
MVCheck -->|No| e["END"]
result -->|Yes, safety| e
result -->|No, DANGER| quit["Emergency Stop"] --> e
```