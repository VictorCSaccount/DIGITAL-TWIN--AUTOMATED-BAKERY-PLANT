# Digital Twin: Automated Bakery Line

Software-in-the-loop model of a complete sliced-bread production line: simulated process, Siemens PLC program, SCADA, MES and a 3D scene, all exchanging live data over OPC UA.

Bachelor's thesis project in Automation, Technical University of Cluj-Napoca. *Work in progress.* [Pe scurt, în română](#pe-scurt-în-română)

![3D scene of the bakery line](images/line-3d.jpg)

![Ignition Perspective process page](images/ignition-process.jpg)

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

## Tools

| Area | Tools |
|---|---|
| SCADA | **Ignition 8.3**, Perspective |
| PLC | TIA Portal V21, S7-1500, PLCSIM Advanced, PID_Compact |
| Modelling | MATLAB, Simulink, Simulink Coder |
| Communication | OPC UA |
| MES | Python, FastAPI, PostgreSQL |
| Deployment and teamwork | Docker, Portainer, Forgejo (git, automatic deployment), project wiki, web portal with single sign-on |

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

The process is built in Simulink from first-principles balances, zone by zone. The equipment is inspired by real machines, using manufacturer data where it was available.

### Oven zone

Each of the three oven zones has its own actuators, losses, thermodynamics and sensors.

![Structure of one oven zone in Simulink](images/simulink-oven-zone.png)

**Heat balance.** The air temperature comes from integrating the net heat flow, with the air and the steel structure as thermal mass:

$$(m_{air} c_{air} + m_{steel} c_{steel}) \frac{dT}{dt} = Q_{burner} - Q_{dough} - Q_{steam} - Q_{fan} + Q_{dist} - U A (T - T_{amb})$$

![Heat balance with discrete integrator](images/simulink-heat-balance.png)

**Water balance.** Steam and evaporated dough water enter the air; the exhaust fan and leakage remove it:

$$\frac{dm_w}{dt} = \dot m_{steam} + \dot m_{dough} - \dot m_{fan} - k \, (m_w - m_{w,0})$$

![Water mass balance with discrete integrator](images/simulink-water-mass.png)

### Individual loaves, in C

Continuous balances describe the air; the loaves are discrete. C S-functions track each one from the divider to the packer. Simplified from the oven block:

```c
for (int i = 0; i < count; i++) {
    Loaf *loaf = &loaves[i];
    int z = zone_of(loaf->x_pos_m);

    /* water evaporates in proportion to air temperature above 100 C */
    double dw = K_EVAP[z] * fmax(T_air[z] - 100.0, 0.0) * loaf->water_kg * dt;
    loaf->water_kg -= dw;
    loaf->mass_kg  -= dw;
    water_zone[z]  += dw / dt;              /* fed back to the water balance */

    loaf->bake_degree += K_BAKE[z] * (T_air[z] / 200.0) * dt;
    loaf->x_pos_m     += v_belt * dt;
}
```

The heat absorbed by the loaves is fed back to the heat balance, so a full oven behaves differently from an empty one.

### From Simulink to the server

1. Simulink Coder generates C code from the model.
2. The code is compiled for Linux together with the C S-functions and an OPC UA client wrapper based on open62541.
3. The program runs in a Docker container, without MATLAB.

The wrapper groups the signals of all zones into one OPC UA write and one read per cycle, instead of a separate pair for each zone. It also reconnects automatically if the PLC restarts.

### Identification for control

For PID tuning, a simpler model was identified for each oven zone and checked on data not used for the fit: **97–98 % match**.

![Validation of the identified oven models](images/model-validation.jpg)

## PLC program

The program is organised by zone. Each unit starts from a GRAFCET, implemented in Ladder, with SCL used for the repeated control logic. Below, a start transition of the blender, monitored online.

![Ladder monitored online in TIA Portal](images/plc-ladder-online.jpg)

The PID loops are called every 100 ms. During a full 100-loaf lot, the oven zones held 190, 210 and 230 °C **within 2.2 °C**.

![Oven temperatures and burner power during a lot](images/pid-batch.jpg)

## SCADA and MES

The SCADA is built in Ignition Perspective. The process page, shown at the top, covers all 21 units. Clicking one opens its values, setpoints and commands. The overview shows the active lot, the critical variables and the lot history.

![Overview page in Ignition Perspective](images/ignition-overview.jpg)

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
