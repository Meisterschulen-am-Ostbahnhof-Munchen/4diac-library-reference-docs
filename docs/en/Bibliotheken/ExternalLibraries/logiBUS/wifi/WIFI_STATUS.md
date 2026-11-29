# WIFI_STATUS

![WIFI_STATUS](./WIFI_STATUS.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: State of the WiFi of logiBUS (mode, station, access point)

Package: `logiBUS::wifi`

## Behavior

`INIT`/`REQ` triggers `INITO`/`CNF`/`IND`. Outputs: `Mode`, `StaConnected`, `SSID`, `IP`, `RSSI`, `ApClients`. `IND` comes on every change.

On boards without WiFi (P4) `QO` = FALSE and `STATUS` reads "no WiFi on this board". Minimum firmware: from b-254 (`g995b6b3d`). At most 8 `WIFI_*` blocks with `IND` together with `BLE_MODE`, beyond that `STATUS` reports "more than 8 WiFi/BLE FBs with IND".

The statements come from the firmware development, the block is built and not tested on hardware.

## Interface structure

### **Event inputs**

-   **INIT** (Type: `EInit`): Service Initialization (with data: `QI`)
-   **REQ** (Type: `Event`): Read the current state (with data: `QI`)

### **Event outputs**

-   **INITO** (Type: `EInit`): Initialization Confirm (with data: `QO`, `STATUS`, `Mode`, `StaConnected`, `SSID`, `IP`, `RSSI`, `ApClients`, `ApIP`)
-   **CNF** (Type: `Event`): Confirmation of Requested Service (with data: `QO`, `STATUS`, `Mode`, `StaConnected`, `SSID`, `IP`, `RSSI`, `ApClients`, `ApIP`)
-   **IND** (Type: `Event`): WiFi state changed (with data: `QO`, `STATUS`, `Mode`, `StaConnected`, `SSID`, `IP`, `RSSI`, `ApClients`, `ApIP`)

### **Data inputs**

-   **QI** (Type: `BOOL`): Event Input Qualifier

### **Data outputs**

-   **QO** (Type: `BOOL`): Service Qualifier
-   **STATUS** (Type: `STRING`): Service Status
-   **Mode** (Type: `USINT`): 0 = off, 1 = STA, 2 = AP, 3 = APSTA
-   **StaConnected** (Type: `BOOL`): TRUE: station connected to a network
-   **SSID** (Type: `STRING`): Network of the station
-   **IP** (Type: `STRING`): IP address of the station
-   **RSSI** (Type: `SINT`): Signal strength of the station in dBm
-   **ApClients** (Type: `USINT`): Clients connected to the access point
-   **ApIP** (Type: `STRING`): IP address of the access point

### **Adapters (sockets)**

None.

### **Adapters (plugs)**

None.

Note: This page was generated from the type definition (`WIFI_STATUS.fbt`) and only shows the interface. A detailed description of the behavior is still missing.
