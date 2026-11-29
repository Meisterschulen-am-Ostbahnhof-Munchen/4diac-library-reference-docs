# WIFI_MODE

![WIFI_MODE](./WIFI_MODE.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: Switch the WiFi mode of logiBUS

Package: `logiBUS::wifi`

## Behavior

`Mode`: 0 = off, 1 = STA, 2 = AP, 3 = APSTA. `Save` writes to `wlan.ini`. Modes 2 and 3 are rejected with "AP + BLE unstable (Espressif C1), switch BLE off first" while BLE is on. A mode change disconnects an IDE connection that runs over the same WiFi.

On boards without WiFi (P4) `QO` = FALSE and `STATUS` reads "no WiFi on this board". Minimum firmware: from b-254 (`g995b6b3d`). At most 8 `WIFI_*` blocks with `IND` together with `BLE_MODE`, beyond that `STATUS` reports "more than 8 WiFi/BLE FBs with IND".

The statements come from the firmware development, the block is built and not tested on hardware.

## Interface structure

### **Event inputs**

-   **INIT** (Type: `EInit`): Service Initialization (switches nothing) (with data: `QI`, `Mode`, `Save`)
-   **REQ** (Type: `Event`): Switch to Mode (with data: `QI`, `Mode`, `Save`)

### **Event outputs**

-   **INITO** (Type: `EInit`): Initialization Confirm (with data: `QO`, `STATUS`)
-   **CNF** (Type: `Event`): Confirmation of Requested Service (with data: `QO`, `STATUS`)

### **Data inputs**

-   **QI** (Type: `BOOL`): Event Input Qualifier
-   **Mode** (Type: `USINT`): 0 = off, 1 = STA, 2 = AP, 3 = APSTA
-   **Save** (Type: `BOOL`): TRUE: write the mode to /data/wlan.ini

### **Data outputs**

-   **QO** (Type: `BOOL`): Service Qualifier
-   **STATUS** (Type: `STRING`): Service Status

### **Adapters (sockets)**

None.

### **Adapters (plugs)**

None.

Note: This page was generated from the type definition (`WIFI_MODE.fbt`) and only shows the interface. A detailed description of the behavior is still missing.
