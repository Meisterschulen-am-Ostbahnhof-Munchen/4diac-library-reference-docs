# TPMS_SENSOR

![TPMS_SENSOR](./TPMS_SENSOR.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: Values of one BLE tire pressure sensor (Clover or Sysgration)

Package: `logiBUS::tpms`

## Behavior

One tire pressure sensor. Inputs `QI` and `ID` (the label of the sensor: Clover 6 hex digits, e.g. `215338`, the first digit is the wheel position; Sysgration 5 hex digits, e.g. `0378B`, without wheel position). Outputs `QO`, `STATUS`, `Pressure` (UDINT, gauge pressure in Pa relative to ambient, for Clover and Sysgration, unpressurized 0 or 1000), `Temp` (REAL, °C), `Battery` (USINT, for Clover 0..100 %, 255 = sensor sends no value, 0 = battery fault), `Leak`, `RSSI` and `Age` (TIME since the last packet). `IND` comes with every packet of the sensor. After `INIT`, `QO` means "registered", with `CNF`/`IND` it means "valid values". The timeout is up to the application, at least 60 s, because pauses of 40 to 50 s were observed. For Clover the MAC of the sensor is `8x:EA:CA` plus the sticker with `x` = first digit minus 1, example `215338` gives `81:EA:CA:21:53:38`.

**Sysgration (BSE-09T):** No teach-in is needed. The pressure comes in steps of 2500 Pa, for truck sensors the temperature in steps of 3 °C. Sysgration sends no battery level, so `Battery` is 255; on a battery fault of the sensor it is 0. On a battery fault `Temp` is invalid (a very large negative value), so check `Battery` first and use `Temp` only afterwards. There is no `Leak` flag. A burst comes about every 10 s. The bit layout of the packet is confidential and not described here. The statements come from the firmware development, not verified by me.

Limits: at most 8 TPMS blocks with `IND` at the same time (`TPMS_SENSOR` and `TPMS_LEARN` together), beyond that `STATUS` reports "more than 8 TPMS FBs with IND". At most 16 registered sensors.

Minimum firmware: `b-266-g5494b8ae` (v0.27-alpha-b-266-g5494b8ae), the first build with the host tables from `c95b7662`. With `b-254` or older the ELF does not load because 14 symbols are missing (`logibus_ble_*`, `logibus_tpms_*`, `CIEC_TIME::setFromMilliSeconds`). Runtime prerequisites: license `FEATURE_BLE_TPMS` and BLE switched on.

The firmware recognizes Sysgration sensors (BSE-09T) from `v0.27-alpha-b-290-gb8d76719` on. An older firmware only knows Clover sensors. 

The statements come from the firmware development. The block is developed, the ELFs are built, nothing is tested on hardware.

## Interface structure

### **Event inputs**

-   **INIT** (Type: `EInit`): Service Initialization, registers the sensor ID (with data: `QI`, `ID`)
-   **REQ** (Type: `Event`): Read the last values (with data: `QI`)

### **Event outputs**

-   **INITO** (Type: `EInit`): Initialization Confirm (with data: `QO`, `STATUS`)
-   **CNF** (Type: `Event`): Last values read (with data: `QO`, `STATUS`, `Pressure`, `Temp`, `Battery`, `Leak`, `RSSI`, `Age`)
-   **IND** (Type: `Event`): New packet of the sensor or change of the state (with data: `QO`, `STATUS`, `Pressure`, `Temp`, `Battery`, `Leak`, `RSSI`, `Age`)

### **Data inputs**

-   **QI** (Type: `BOOL`): Event Input Qualifier
-   **ID** (Type: `STRING`): Label of the sensor: Clover 6 hex digits (215338), Sysgration 5 (0378B)

### **Data outputs**

-   **QO** (Type: `BOOL`): Service Qualifier
-   **STATUS** (Type: `STRING`): Service Status
-   **Pressure** (Type: `UDINT`): Pressure in Pa relative to the ambient
-   **Temp** (Type: `REAL`): Temperature in degC, invalid on battery failure
-   **Battery** (Type: `USINT`): Battery 0..100 %, 255 = not sent, 0 = failure
-   **Leak** (Type: `BOOL`): Leak reported by the sensor
-   **RSSI** (Type: `SINT`): Signal strength of the last packet in dBm
-   **Age** (Type: `TIME`): Time since the last packet

### **Adapters (sockets)**

None.

### **Adapters (plugs)**

None.

Note: This page was generated from the type definition (`TPMS_SENSOR.fbt`) and only shows the interface. A detailed description of the behavior is still missing.
