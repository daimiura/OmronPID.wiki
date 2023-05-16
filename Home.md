# Welcome to the OmronPID wiki!

## What's PV, MV and SV?
|Key|Full words|Mean in this application|
|---|---|---|
|PV|Process Value|current temperature|
|MV|Manipulated Variable|output power|
|SV|Set Value|set temperature|

In this code and GUI application use the keys.
The details or other words are shown in [Omron HP](https://www.fa.omron.co.jp/guide/glossary/control-components/temperature-controllers/).


## Setting E5CC
## Input type
This application is designed to use a K thermocouple as a thermometer probe (See that the [manual](manuals/e5cc_inst-5377443-6a.pdf) for thermocouple wiring and channels). <span style = "color:blue">Select the input type 6</span> (Default is 5. Reffer [manual for connection](manuals/e5cc_inst-5377443-6a.pdf) how to select input type).
## To communicate
The setting items required for communication are as follows:
- Protocol selection : Mod
- Unit No. : 1
- bit per sec : 9.6
- Parity : None
- Send waiting time : 20

See [communication manual](manuals/communicationmanual.pdf) that how to set the parameters for communication.

## Summary of setting items
The lists of setting items are summarized in the following table.
|Items|Sign|Default|to be set|
|---|---|---|---|
|Input Type|CN-t|5|6|
|Protocol selection|PSEL|CWF|Mod|
|Unit No.|U-No|1|1|
|bit per sec|bPS|9.6|9.6|
|Parity|PRty|EVEN|None|
|Send waiting time|SdWt|20|20|