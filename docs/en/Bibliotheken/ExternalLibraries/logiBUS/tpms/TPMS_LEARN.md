# TPMS_LEARN

![TPMS_LEARN](./TPMS_LEARN.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: Teach-in of BLE tire pressure sensors

Package: `logiBUS::tpms`

## Behavior

`REQ` starts learning for `Seconds` (default 60, at most 600, 0 = stop). During that time the scan runs without a filter, afterwards the filter is set again automatically. `IND` comes for every new unknown sensor and at the end of learning. `GET` with an index returns `Count`, `ID`, `Pressure`, `Battery` and `RSSI`. `Pressure` is the gauge pressure in Pa relative to ambient. For Clover `Battery` is 0..100 %. For Sysgration it is 255 (no battery level sent), on a battery fault of the sensor it is 0. The learning list holds at most 16 unknown sensors, when it is full the oldest one drops out.

Limits: together with `TPMS_SENSOR` at most 8 TPMS blocks with `IND`, beyond that `STATUS` reports "more than 8 TPMS FBs with IND".

Minimum firmware: `b-266-g5494b8ae` (v0.27-alpha-b-266-g5494b8ae), the first build with the host tables from `c95b7662`. With `b-254` or older the ELF does not load because 14 symbols are missing (`logibus_ble_*`, `logibus_tpms_*`, `CIEC_TIME::setFromMilliSeconds`). Runtime prerequisites: license `FEATURE_BLE_TPMS` and BLE switched on.

**Sysgration (BSE-09T):** These sensors need no teach-in, they are registered directly through `TPMS_SENSOR` with their label (5 hex digits).

The firmware recognizes Sysgration sensors (BSE-09T) from `v0.27-alpha-b-290-gb8d76719` on. An older firmware only knows Clover sensors. 

The statements come from the firmware development. The block is developed, the ELFs are built, nothing is tested on hardware.

## Interface structure

### **Event inputs**

-   **INIT** (Type: `EInit`): Service Initialization (with data: `QI`)
-   **REQ** (Type: `Event`): Start the teach-in for Seconds (0 = stop) (with data: `QI`, `Seconds`)
-   **GET** (Type: `Event`): Read sensor number Index (with data: `QI`, `Index`)

### **Event outputs**

-   **INITO** (Type: `EInit`): Initialization Confirm (with data: `QO`, `STATUS`)
-   **CNF** (Type: `Event`): Teach-in started/stopped or sensor read (with data: `QO`, `STATUS`, `Remaining`, `Count`, `ID`, `Pressure`, `Battery`, `RSSI`)
-   **IND** (Type: `Event`): New unknown sensor or teach-in ended (with data: `QO`, `STATUS`, `Remaining`, `Count`, `ID`, `Pressure`, `Battery`, `RSSI`)

### **Data inputs**

-   **QI** (Type: `BOOL`): Event Input Qualifier
-   **Seconds** (Type: `UINT`): Duration of the teach-in in s, 0 = stop (Default: `60`)
-   **Index** (Type: `USINT`): Sensor number, 0 = seen first

### **Data outputs**

-   **QO** (Type: `BOOL`): Service Qualifier
-   **STATUS** (Type: `STRING`): Service Status
-   **Remaining** (Type: `UINT`): Remaining seconds of the teach-in
-   **Count** (Type: `USINT`): Number of unknown sensors
-   **ID** (Type: `STRING`): Label of the sensor, 6 hex digits
-   **Pressure** (Type: `UDINT`): Pressure in Pa relative to the ambient
-   **Battery** (Type: `USINT`): Battery 0..100 %, 255 = not sent, 0 = failure
-   **RSSI** (Type: `SINT`): Signal strength in dBm

### **Adapters (sockets)**

None.

### **Adapters (plugs)**

None.

Note: This page was generated from the type definition (`TPMS_LEARN.fbt`) and only shows the interface. A detailed description of the behavior is still missing.
