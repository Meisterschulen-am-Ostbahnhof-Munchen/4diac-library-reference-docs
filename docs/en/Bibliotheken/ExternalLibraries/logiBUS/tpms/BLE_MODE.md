# BLE_MODE

![BLE_MODE](./BLE_MODE.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: Switch BLE of logiBUS on or off

Package: `logiBUS::tpms`

## Behavior

`Enable` (BOOL) switches BLE, `Save` writes `[general] ble` to `wlan.ini`. Outputs `Scanning` and `Packets` (advertising packets since boot). `IND` on every change of the BLE state. In AP mode `STATUS` reads "switch to WiFi mode 0 or 1 first". The input was first called `ON`, which is a reserved keyword, so it is now called `Enable`.

Limits: `WIFI_*` with `IND` and `BLE_MODE` share 8 slots together, beyond that `STATUS` reports "more than 8 WiFi/BLE FBs with IND".

Minimum firmware: `b-266-g5494b8ae` (v0.27-alpha-b-266-g5494b8ae), the first build with the host tables from `c95b7662`. With `b-254` or older the ELF does not load because 14 symbols are missing (`logibus_ble_*`, `logibus_tpms_*`, `CIEC_TIME::setFromMilliSeconds`). Runtime prerequisites: license `FEATURE_BLE_TPMS` and BLE switched on. 

The statements come from the firmware development. The block is developed, the ELFs are built, nothing is tested on hardware.

## Interface structure

### **Event inputs**

-   **INIT** (Type: `EInit`): Service Initialization (with data: `QI`)
-   **REQ** (Type: `Event`): Switch BLE (with data: `QI`, `Enable`, `Save`)

### **Event outputs**

-   **INITO** (Type: `EInit`): Initialization Confirm (with data: `QO`, `STATUS`, `Scanning`, `Packets`)
-   **CNF** (Type: `Event`): Switching requested (with data: `QO`, `STATUS`, `Scanning`, `Packets`)
-   **IND** (Type: `Event`): BLE state changed (with data: `QO`, `STATUS`, `Scanning`, `Packets`)

### **Data inputs**

-   **QI** (Type: `BOOL`): Event Input Qualifier
-   **Enable** (Type: `BOOL`): TRUE = BLE on, FALSE = off
-   **Save** (Type: `BOOL`): Also write to /data/wlan.ini

### **Data outputs**

-   **QO** (Type: `BOOL`): Service Qualifier
-   **STATUS** (Type: `STRING`): Service Status
-   **Scanning** (Type: `BOOL`): BLE scan runs
-   **Packets** (Type: `UDINT`): Advertising packets received since boot

### **Adapters (sockets)**

None.

### **Adapters (plugs)**

None.

Note: This page was generated from the type definition (`BLE_MODE.fbt`) and only shows the interface. A detailed description of the behavior is still missing.
