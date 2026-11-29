# WIFI_STA

![WIFI_STA](./WIFI_STA.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: Connect logiBUS as WiFi station to a network

Package: `logiBUS::wifi`

## Behavior

`CONNECT` and `DISCONNECT` with `SSID`, `Password` and `Save`. A `DISCONNECT` disconnects an IDE connection that runs over the same WiFi.

On boards without WiFi (P4) `QO` = FALSE and `STATUS` reads "no WiFi on this board". Minimum firmware: from b-254 (`g995b6b3d`). At most 8 `WIFI_*` blocks with `IND` together with `BLE_MODE`, beyond that `STATUS` reports "more than 8 WiFi/BLE FBs with IND".

Behavior of the WiFi firmware (built, not tested on hardware): The boot does not block if no access point is reachable in STA mode, forte starts immediately. The STA reconnects endlessly, with pauses growing from 5 s up to 60 s. SNTP starts only after the IP assignment. WiFi passwords do not appear in the log.

The statements come from the firmware development, the block is built and not tested on hardware.

## Interface structure

### **Event inputs**

-   **INIT** (Type: `EInit`): Service Initialization (with data: `QI`)
-   **CONNECT** (Type: `Event`): Connect to SSID (with data: `QI`, `SSID`, `Password`, `Save`)
-   **DISCONNECT** (Type: `Event`): Disconnect, no reconnect (with data: `QI`)

### **Event outputs**

-   **INITO** (Type: `EInit`): Initialization Confirm (with data: `QO`, `STATUS`, `Connected`, `IP`)
-   **CNF** (Type: `Event`): Confirmation of Requested Service (with data: `QO`, `STATUS`, `Connected`, `IP`)
-   **IND** (Type: `Event`): Station state changed (with data: `QO`, `STATUS`, `Connected`, `IP`)

### **Data inputs**

-   **QI** (Type: `BOOL`): Event Input Qualifier
-   **SSID** (Type: `STRING`): Network name
-   **Password** (Type: `STRING`): Network password
-   **Save** (Type: `BOOL`): TRUE: write SSID and Password to /data/wlan.ini

### **Data outputs**

-   **QO** (Type: `BOOL`): Service Qualifier
-   **STATUS** (Type: `STRING`): Service Status
-   **Connected** (Type: `BOOL`): TRUE: connected and IP received
-   **IP** (Type: `STRING`): IP address of the station

### **Adapters (sockets)**

None.

### **Adapters (plugs)**

None.

Note: This page was generated from the type definition (`WIFI_STA.fbt`) and only shows the interface. A detailed description of the behavior is still missing.
