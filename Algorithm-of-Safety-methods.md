# Algorithm of OmronPID
Here we introduce the OmronPID algorithm: the OmronPID program has Communication, DataSummary and Safety classes for each function. There is also a QCustuomPlot class for plotting graphs and classes for dialogs, and a class for notify. Since these classes are related to the provided and GUI, so they are not described here.
- **Communication class**
The Communication class is a data access object with methods to ModBus connection to E5CC and member variables such as temperature, MV, and SV. It has an internal timer and automatically accesses E5CC every 3 seconds to obtain temperature and other information.
- **DataSummary class**
The DataSummary class is also an object with member variables such as temperature, MV, and SV. This class does not communicate with the E5CC. This is a data transfer object that references member variables of the Communication class. In addition to variables, this class has a method to save data as a log. GUI refers to the values of member variables of this class.
- **Safety class**
The Safety class has a method to get information such as temperature from the DataSummary class at specified intervals and check whether the equipment is working correctly.

First, the relationship between the Communication and DataSummary classes is introduced. Then, the algorithm for the Safety class is presented.



## Communication and DataSummary class
### Seaquence Diagram for Communication and DataSummary
The sequence diagram illustrates the recurring update process performed by an instance of the "Communication" class every 3 seconds. It shows the interaction between the "Communication" and "DataSummary" classes, where the "DataSummary" object requests and receives the updated member variables from the "Communication" object, enabling it to update its own internal state accordingly.

An instance of the "Communication" class updates its member variables in a systematic process that occurs every 3 seconds. This update ensures that the member variables reflect the object's current state.
Once the member variables are updated, the "Communication" object notifies an instance of the "DataSummary" class about the update. This notification informs the "DataSummary" object that there has been a change in the member variables of the "Communication" object.
Following the notification, the "DataSummary" object requests the member variables from the "Communication" object by calling the "Get variables" method. This method allows the "DataSummary" object to retrieve the updated member variables from the "Communication" object.
In response to the request, the "Communication" object returns the member variables to the "DataSummary" object. 
Once the "DataSummary" object receives the member variables, it sets the received data to its member variables. This step allows the "DataSummary" object to update its internal state with the updated information.

```mermaid
sequenceDiagram
    participant Communication
    participant DataSummary

    loop every 3 seconds
        Communication->>Communication: "Update member variables"
        Communication->>DataSummary: "Notify update"
    end
        DataSummary->>Communication: "Get variables"
        Communication-->>DataSummary: "Return member variables"
        DataSummary->> DataSummary: "Set received data to member variables"
```

### Data logging
The "DataSummary" logs data at the defined interval and notifies the "MainWindow" about the updates. The "MainWindow" then updates the displayed values and plots based on the new data. The "MainWindow" initiates the process by sending a message to the "DataSummary" to set the interval for data logging. /This message indicates that the "MainWindow" wants to define the time interval for saving data. Upon receiving the message, the "DataSummary" updates the interval and starts the timer. The diagram then enters a loop that repeats every interval. The "DataSummary" saves the data to a DAT file within this loop. This action represents the process of storing data at regular intervals. After saving the data, the "DataSummary" notifies the "MainWindow" about the data update. This notification informs the "MainWindow" that new data has been saved. In response to the notification, the "MainWindow" updates the values to display and plot. The loop repeats, allowing the "DataSummary" to save data at regular intervals and the "MainWindow" to update the display and plots accordingly.

```mermaid
sequenceDiagram
    participant MainWindow
    participant DataSummary
    participant Communication
    
    MainWindow ->> DataSummary: "set interval for data log"
    DataSummary ->> DataSummary: "update interval and timer start"
    loop every interval 
        Note over DataSummary, Communication: "The member variables are updated<br>every 3 seconds<br>by refering Communication class"
        DataSummary->>DataSummary: "save data to DAT file"
        DataSummary->>MainWindow: "data updated"
        MainWindow->> MainWindow: "update values to display and plot"
   end
```

## Safety
The Safety class has two main methods, Temperatrure Check and Temperature change check, each of which is designed to call an emergency stop signal when it is determined to be dangerous.

### Temperature check

#### Brief 
The Safety class periodically checks the temperature and monitors whether the maximum permissible temperature is exceeded or a temperature drop has occurred. An emergency stop order is issued if the current temperature is above the maximum permitted temperature or if a temperature drop has occurred above a threshold value. Two types of emergency stop orders are issued when the temperature drops: when the difference from the previous temperature measurement exceeds the threshold value and when the temperature drops continuously for a certain number of times (time). An emergency stop is issued when at least one of these conditions is met. The flowchart is shown below.
```mermaid
flowchart TD
s("START") --> CountIni["Drop count = 0"] --> get["Get Temperature"] --> UpperCheck{"is over upper limmit?"}
UpperCheck -->|Yes| quit["Emergency Stop"] --> e("END")
UpperCheck -->|No| DropCheck{"is temperature droped?"}
DropCheck -->|No|e
DropCheck -->|Yes| Threshold{"Over threshold?"} -->|Yes| quit
Threshold{"Over threshold?"} -->|No| Count["Drop count += 1"] --> countCheck{"certain number of times
< Drop count"}
countCheck-->|Yes| quit
countCheck-->|No| get

```

#### Temperature checks for permitted temperature
The following diagram showcases the flow of actions involved in the temperature monitoring process and the corresponding responses when a dangerous situation is detected. Note that the member variables of DataSumamry (i.e., temperature in this case) are updated every 3 seconds independently of the Safety interval.
```mermaid
sequenceDiagram
    participant MainWindow
    participant Safety
    participant DataSummary
    participant Communication

    MainWindow->>Safety: "Set interval  for SafetyCheck"
    Safety->>Safety: "Update interval and timer start"
    loop every interval
        Safety->>DataSummary: "Get Temperature"
        DataSummary-->> Safety: "Return tempereature"
        alt temperature >= threshold
            Safety->>MainWindow:"Danger"
            MainWindow ->> Communication: "Emergency Stop"
            Communication ->> Communication: "Stop execute"
            MainWindow ->> Safety: "Timer stop"
            MainWindow ->> Communication: "Timer stop"
        end
    end
```

#### Temperature checks for droping temperature
The following is shown sequence diagram of monitoring temperature drop.
The diagram showcases the steps involved in monitoring the temperature, detecting potential dangers based on threshold and drop count conditions, and taking appropriate actions to respond to those conditions.

```mermaid
sequenceDiagram
    participant MainWindow
    participant Safety
    participant DataSummary
    participant Communication

    MainWindow->>Safety: "Set interval  for SafetyCheck"
    Safety->>Safety: "Update interval and timer start"
    loop every interval
        Safety->>DataSummary: "Get Temperature"
        DataSummary-->> Safety: "Return tempereature"
        alt temperature is dropped
           alt Over threshold
              Safety->> MainWindow:"Danger"
              MainWindow ->> Communication: "Emergency Stop"
              Communication ->> Communication: "Stop execute"
              MainWindow ->> Safety: "Timer stop"
              MainWindow ->> Communication: "Timer stop"
           else Drop counnt >= a certain number
              Safety->> MainWindow:"Danger"
              MainWindow ->> Communication: "Emergency Stop"
              Communication ->> Communication: "Stop execute"
              MainWindow ->> Safety: "Timer stop"
              MainWindow ->> Communication: "Timer stop"
           else
              Safety ->> Safety: {Drop count ++}
           end
        end
    end
```

### Temperature change check

#### Brief
The flowchart begins with a starting point and moves to the next step of getting data. From there, it goes to a decision point to check if a value (referred to as "MV") is higher than a specified threshold. If it is, the flow proceeds to check if there has been a temperature change. If there has been a temperature change, it flows ends. If there hasn't been a temperature change, it triggers an emergency stop action. If the initial value of MV is not higher than the threshold, the flow ends.
```mermaid
flowchart LR
s("START") -->getData["Get Data"]--> MVCheck{"is MV upper?"}
MVCheck -->|Yes| TempCheck[["TempChangeCheck"]] -->|Yes, safety| e
MVCheck -->|No| e("END")
TempCheck -->|No, DANGER| quit["Emergency Stop"] --> e
```

#### Details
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
flowchart TD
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

The sequence diagram is shown in the following. 
```mermaid
sequenceDiagram
    participant MainWindow
    participant Safety
    participant DataSummary
    participant Communication

    MainWindow->>Safety: "Set parameters<br>(interval,<br>ignore range,<br> threshold etc.)<br>for ttempChangeCheck"
    Safety->>Safety: "Update the parameters and timer start"
    Safety->>Safety: "count = 0"
    loop every interval
        Safety->>DataSummary:"Get MV and Temperature"
        DataSummary-->>Safety:"Return MV and Temperature"
        alt Temperature is out of ignore range
            alt Current MV is MV upper
                Safety->>Safety:"Correction Temperature data"
                Safety->>Safety:"count ++"
                alt  count is desired data points
                     Safety->>Safety:"ave = Calcularion Moving average"
                     alt ave is less than threshold
                         Safety->>MainWindow:"Danger"
                         MainWindow->>Communication:"Emegency Stop."
                         MainWindow->>Safety:"Timer stop"
                         MainWindow->>Communication:"Timer stop"
                     end
                end
            end 
        end
    end
```

