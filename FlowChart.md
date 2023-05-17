# Flow Chart for Safety methods
## Brief
The flowchart begins with a starting point and moves to the next step of getting data. From there, it goes to a decision point to check if a value (referred to as "MV") is higher than a specified threshold. If it is, the flow proceeds to check if there has been a temperature change. If there has been a temperature change, it flows ends. If there hasn't been a temperature change, it triggers an emergency stop action. If the initial value of MV is not higher than the threshold, the flow ends.
```mermaid
flowchart LR
s("START") -->getData["Get Data"]--> MVCheck{"is MV upper?"}
MVCheck -->|Yes| TempCheck[["TempChangeCheck"]] -->|Yes, safety| e
MVCheck -->|No| e("END")
TempCheck -->|No, DANGER| quit["Emergency Stop"] --> e
```

## TempChangeCheck method
the flowchart represents a process of gathering temperature data, checking conditions, performing calculations, and emitting safety or danger signals based on the results.
The process starts at the "START" node.
Data for SV (Setpoint Value) and temperature is obtained.
The flow checks if the data is within the ignore range.
If the data is within the ignore range, it checks if the MV (Manipulated Variable) is upper.
If the MV is upper, the temperature data is corrected.
The flow then checks if the desired number of data points has been reached.
If the desired number of data points has been reached, the flow calculates the moving average and checks if there is a temperature change.
If there is a temperature change, a safety signal is emitted. Otherwise, a danger signal is emitted.
After emitting the safety or danger signal, the data is cleared.
The process ends at the "END" node.
Note that the flowchart includes looping behavior to gather the desired number of data points before calculating the moving average. The loop continues until the desired number of data points is reached, and then the flow proceeds to the calculation and subsequent decision points.
In addition, note that each time the temperature data is collected, a conditional branch is performed to determine if the MV has reached the upper limit or if the temperature is in the ignore range.
In other words, once either of the above conditions is met during TempChangeCheck data collection, this method initializes the data and sends out a Safety signal.
```mermaid
flowchart LR
    s("START") --> get["Get SV\nand Temperature"] --> ignore{"is out\nof ignore Range?"}
    ignore -->|Yes| MVCheck{"is MV upper?"}
    ignore -->|No| safety["emit safety signal"] --> dataclear("Data Clear") 
    MVCheck -->|Yes| correction("Corection\nTemperature data") --> points{"is the desired number\nof data points?"}
    MVCheck -->|No| safety
    points -->|Yes| calc[["Calculation\nMoving Average"]] --> result{"is TempChange?"}
    points -->|No. Loop until the desired number of data is reached| get
    result -->|Yes| safety
    result -->|No| danger["emit danger signal"] --> dataclear
    dataclear --> e("END")
```


