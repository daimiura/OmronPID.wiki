# Welcome to the OmronPID wiki!

## Code Reference
The code reference is generated using Doxygen.
You can see this reference from [here](https://daimiura.github.io/OmronPID-pages/)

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

## Generate new LINE group
**You must use Qt Creator to add it.**
Please install Qt Creator or contact someone at RIKEN.
Or contact Miura at da826134@gmail.com.
1. Generate LINE group
2. Sign up for [LINE Notify](https://notify-bot.line.me/ja/)
3. Click on your name in the upper right corner, then click on My Page
   <img width="789" alt="image" src="https://github.com/daimiura/OmronPID/assets/124240842/fea382c2-ef4f-4e03-94fc-fc2fbeb2bd57">
4. Enter a token name, select the group you wish to send notifications to, and click Publish..　
　　<img width="789" alt="スクリーンショット 2023-05-28 172713" src="https://github.com/daimiura/OmronPID/assets/124240842/86232470-9c68-45c9-86d0-b0ef842bee20">
5. Copy the token as it appears. **Note that if you delete this dialog, you will never see the token again.**
6. Set to _LINEToken_ in mainwindow.cpp. Paste the copied token into the "paste token" section below. Leave the double quotation marks as they are.

```mainwindow.cpp
#include "communication.h"
#include "mainwindow.h"
#include "ui_mainwindow.h"
#include "safety.h"
#include "datasummary.h"

MainWindow::MainWindow(QWidget *parent) :
  QMainWindow(parent),
  ui(new Ui::MainWindow),
  plot(new QCustomPlot),
  clock(new QTimer),
  waitTimer(new QTimer),
  LINEToken_("paste token")
```

