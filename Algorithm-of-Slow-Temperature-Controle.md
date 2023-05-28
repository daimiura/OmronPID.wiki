```mermaid
flowchart TD
start("start") --> get["get temperature"] --> jdir{"temperature<br> >targetValue2"} -->setSV["set SV to targetValue2"]
--> wait["wait 'targetValue_2_waitTime' min" ] --> get2["get temperature"] --> jtemp{"temperature < targetValue2"}
jtemp-->|Yes| 

```



# Summary
***

### explain variables
#### tempTorr
> temperature tolerance; the acceptable temperature difference
#### target Value
> the desired temperature to be achieved
#### nextSV
> the next set value for temperature control adjustments
#### tempStepSize
> the temperature step size or the incremental/decremental value used to adjust the temperature during the stabilization process

***

Slow Temperature Controller (STC) has four modes for the temperature to reach the SetValue (SV) gradually.
|mode id|mode|trigger to change next SV|how to define nextSV|
|---|---|---|---|
|1|Stable|Current temperature is within target temperature tolerance|temperature + tempStepSize|
|2|Fixed Time|After specified time|nextSV + tempStepSize|
|3|Fixed Rate|After 1 minute|nextSV + tempStepSize|
|4|Normal + Fixed Rate|later mention|later mention|



## Stable mode
In this mode, after setting the set temperature to nextSV, the unit waits for the specified time. After waiting, the temperature is acquired and checked to see if it is within the allowable range of the set temperature. If it is within the permissible range, the next set temperature is set to the value shifted by tempStepSize from the current temperature. If not, it repeats the wait for the specified time until the temperature is within the allowable range.
Note that the temperature is within the specified range only after the wait time has elapsed. Note that if the difference between the current temperature and targetValue is smaller than tempStepSize, targetValue is adopted as nextSV.
```mermaid
flowchart TD
start("start") --> get["get temperature"] --> jdir{"temperature<br> >targetValue"}
jdir-->|Yes| mdir["direction = -1"] --> jnextSV{"(targetValue - temperature)<br> >= tempStepSize"}
jdir-->|No| pdir["direction = -1"]--> jnextSV
jnextSV-->|Yes| nextSV1["nextSV =<br>temperature + direction * tempStepSize"]
jnextSV-->|No| nextSV2["nextSV = targetValue"]
nextSV1-->wait["Wait specified time"] --> get2["get temperature"]--> jlast{"|temperature - targetValue|<br> < tempTorr"}
nextSV2-->wait["Wait specified time"]
jlast-->|Yes| finish("end")
jlast-->|No| get
```


## Fixed Time mode
Im this mode, after the specified time has elapsed, nextSV is set to the value shifted by tmpStepSize from the current set temperature. Therefore, nextSV changes linearly.
Note that if the difference between the current temperature and targetValue is smaller than tempStepSize, targetValue is adopted as nextSV.
```mermaid
flowchart TD
start("start") --> get["get temperature"] --> jdir{"temperature<br> >targetValue"}
jdir-->|Yes| mdir["direction = -1"] --> jnextSV{"(targetValue - temperature)<br> >= tempStepSize"}
jdir-->|No| pdir["direction = -1"]--> jnextSV
jnextSV-->|Yes| nextSV1["nextSV +=<br> direction * tempStepSize"]
jnextSV-->|No| nextSV2["nextSV = targetValue"]
nextSV1-->wait["Wait specified time"] --> get2["get temperature"]--> jlast{"|temperature - targetValue|<br> < tempTorr"}
nextSV2-->wait["Wait specified time"]
jlast-->|Yes| finish("end")
jlast-->|No| get
```

## Fixed Rate mode
This mode changes nextSV at a specified rate (C/min).
Note that if the difference between the current temperature and targetValue is smaller than tempStepSize, targetValue is adopted as nextSV.
```mermaid
flowchart TD
start("start") --> get["get temperature"] --> jdir{"temperature<br> >targetValue"}
jdir-->|Yes| mdir["direction = -1"] --> jnextSV{"(targetValue - temperature)<br> >= tempStepSize"}
jdir-->|No| pdir["direction = -1"]--> jnextSV
jnextSV-->|Yes| nextSV1["nextSV +=<br> direction * tempStepSize"]
jnextSV-->|No| nextSV2["nextSV = targetValue"]
nextSV1-->wait["Wait 1 min"] --> get2["get temperature"]--> jlast{"|temperature - targetValue|<br> < tempTorr"}
nextSV2-->wait
jlast-->|Yes| finish("end")
jlast-->|No| get
```

## Normal + Fixed Rate mode
In this mode, targetValue_2 is first set for the set temperature of the first stage. targetValue_2_waitTime is used to retrieve the temperature every specified time to determine if targetValue_2 has been reached. If the temperature is lower than targetValue_2, it will shift to Fixed Rate mode.

