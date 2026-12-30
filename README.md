# Digital Twin: Automated Bakery Line

Software-in-the-loop model of a complete sliced-bread production line: simulated process, Siemens PLC program, SCADA, MES and a 3D scene, all exchanging live data over OPC UA.

Bachelor's thesis project in Automation, Technical University of Cluj-Napoca. *Work in progress.* [Pe scurt, în română](#pe-scurt-în-română)

![3D scene of the bakery line](images/line-3d.jpg)

## At a glance

| | |
|---|---|
| **Process** | 21 units, from flour silo to packer, modelled in MATLAB/Simulink and compiled to C |
| **PLC** | Siemens S7-1500 program in TIA Portal V21 (GRAFCET, Ladder, SCL), running in PLCSIM Advanced |
| **Control** | 6 PID_Compact loops: three oven zones, oven steam, proofer temperature and humidity |
| **SCADA** | Ignition Perspective: 10 pages, 31 PLC alarms, trends, manual mode by zone |
| **MES** | Lots, versioned recipes, scheduling, OEE and lot reports (Python, FastAPI, PostgreSQL) |
| **Deployment** | Docker on a Debian server, updated automatically from git |

No physical hardware is connected: the PLC and the process are both simulated.

## Architecture

```mermaid
flowchart LR
    MES["MES<br/>FastAPI, PostgreSQL"] <-->|OPC UA| PLC["S7-1500 program<br/>PLCSIM Advanced"]
    SCADA["SCADA<br/>Ignition Perspective"] <-->|OPC UA| PLC
    SIM["Process simulation<br/>Simulink compiled to C"] <-->|OPC UA| PLC
    SIM -->|OPC UA| VIEW["3D scene"]
    SCADA <--> MES
```

The MES decides what to produce and when. The PLC decides how: sequences, interlocks and control loops stay in the controller.

## Process model

Heat and mass balances for the ovens and proofer, with burner, losses and the heat absorbed by the dough. Each loaf is tracked individually, with its own mass, water content and position. The equipment is inspired by real machines, using manufacturer data where it was available.

For PID tuning, a simpler model was identified for each oven zone and checked on data not used for the fit: **97–98 % match**.

![Validation of the identified oven models](images/model-validation.jpg)

## PLC program

The program is organised by zone. Each unit starts from a GRAFCET, implemented in Ladder, with SCL used for the repeated control logic. Below, a start transition of the blender, monitored online.

![Ladder monitored online in TIA Portal](images/plc-ladder-online.jpg)

The PID loops are called every 100 ms. During a full 100-loaf lot, the oven zones held 190, 210 and 230 °C **within 2.2 °C**.

![Oven temperatures and burner power during a lot](images/pid-batch.jpg)

## SCADA and MES

The process page shows all 21 units. Clicking one opens its values, setpoints and commands.

![Process page in Ignition](images/scada-process.jpg)

Recipes are downloaded by the MES and read back: every parameter is compared with the value in the PLC.

![Recipe comparison between MES and PLC](images/scada-recipes.jpg)

Before starting a lot, the MES checks the product, cleaning state and recipe. It then staggers the start, so the ovens heat up just in time for the first loaf.

## What changed since the first version

- Modbus TCP was replaced by OPC UA
- The scope grew from the proofer and oven to the whole line
- PID control moved from Simulink into the PLC
- SCADA, MES, the 3D scene and the server deployment were added

## Next steps

- Show the checkweigher reject pusher in the live 3D scene
- Test more products and variable production loads

## About this repository

This page presents the project; the source code is currently private. AI tools were used extensively for programming and documentation.

---

## Pe scurt, în română

Model software complet al unei linii de pâine feliată: procesul simulat în MATLAB/Simulink și compilat în C, program de PLC S7-1500 în TIA Portal, SCADA în Ignition, MES pentru loturi și rețete și o scenă 3D. Componentele comunică prin OPC UA. PLC-ul rulează în PLCSIM Advanced, fără echipamente fizice conectate.

Lucrare de licență în Automatică, Universitatea Tehnică din Cluj-Napoca, în lucru.

**Victor-Samuel Cîmpean**
