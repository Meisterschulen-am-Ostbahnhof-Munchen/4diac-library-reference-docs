# WIFI_AP

![WIFI_AP](./WIFI_AP.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: Configure the WiFi access point of logiBUS

Package: `logiBUS::wifi`

## Behavior

Parameters `SSID`, `Password`, `Channel`, `MaxClients` and `Save`.

On boards without WiFi (P4) `QO` = FALSE and `STATUS` reads "no WiFi on this board". Minimum firmware: from b-254 (`g995b6b3d`). At most 8 `WIFI_*` blocks with `IND` together with `BLE_MODE`, beyond that `STATUS` reports "more than 8 WiFi/BLE FBs with IND".

The statements come from the firmware development, the block is built and not tested on hardware.

## Interface structure

### **Event inputs**

-   **INIT** (Type: `EInit`): Service Initialization (with data: `QI`)
-   **REQ** (Type: `Event`): Apply the settings (with data: `QI`, `SSID`, `Password`, `Channel`, `MaxClients`, `Save`)

### **Event outputs**

-   **INITO** (Type: `EInit`): Initialization Confirm (with data: `QO`, `STATUS`)
-   **CNF** (Type: `Event`): Confirmation of Requested Service (with data: `QO`, `STATUS`)

### **Data inputs**

-   **QI** (Type: `BOOL`): Event Input Qualifier
-   **SSID** (Type: `STRING`): Network name of the access point
-   **Password** (Type: `STRING`): Empty = open, otherwise 8..63 characters
-   **Channel** (Type: `USINT`): WiFi channel 1..13 (Default: `1`)
-   **MaxClients** (Type: `USINT`): Max. clients 1..10 (Default: `4`)
-   **Save** (Type: `BOOL`): TRUE: write the settings to /data/wlan.ini

### **Data outputs**

-   **QO** (Type: `BOOL`): Service Qualifier
-   **STATUS** (Type: `STRING`): Service Status

### **Adapters (sockets)**

None.

### **Adapters (plugs)**

None.

Note: This page was generated from the type definition (`WIFI_AP.fbt`) and only shows the interface. A detailed description of the behavior is still missing.
