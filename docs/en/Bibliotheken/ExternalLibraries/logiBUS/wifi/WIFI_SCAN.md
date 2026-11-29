# WIFI_SCAN

![WIFI_SCAN](./WIFI_SCAN.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: Scan for WiFi networks

Package: `logiBUS::wifi`

## Behavior

`REQ` starts the scan, `IND` reports the end, `GET` reads the hit with the index. `Auth` corresponds to `wifi_auth_mode_t`.

On boards without WiFi (P4) `QO` = FALSE and `STATUS` reads "no WiFi on this board". Minimum firmware: from b-254 (`g995b6b3d`). At most 8 `WIFI_*` blocks with `IND` together with `BLE_MODE`, beyond that `STATUS` reports "more than 8 WiFi/BLE FBs with IND".

The statements come from the firmware development, the block is built and not tested on hardware.

## Interface structure

### **Event inputs**

-   **INIT** (Type: `EInit`): Service Initialization (with data: `QI`)
-   **REQ** (Type: `Event`): Start the scan (with data: `QI`)
-   **GET** (Type: `Event`): Read hit number Index (with data: `QI`, `Index`)

### **Event outputs**

-   **INITO** (Type: `EInit`): Initialization Confirm (with data: `QO`, `STATUS`)
-   **CNF** (Type: `Event`): Scan started or hit read (with data: `QO`, `STATUS`, `Count`, `SSID`, `RSSI`, `Channel`, `Auth`)
-   **IND** (Type: `Event`): Scan finished (with data: `QO`, `STATUS`, `Count`, `SSID`, `RSSI`, `Channel`, `Auth`)

### **Data inputs**

-   **QI** (Type: `BOOL`): Event Input Qualifier
-   **Index** (Type: `UINT`): Hit number, 0 = strongest network

### **Data outputs**

-   **QO** (Type: `BOOL`): Service Qualifier
-   **STATUS** (Type: `STRING`): Service Status
-   **Count** (Type: `UINT`): Number of networks found
-   **SSID** (Type: `STRING`): Network name
-   **RSSI** (Type: `SINT`): Signal strength in dBm
-   **Channel** (Type: `USINT`): WiFi channel
-   **Auth** (Type: `USINT`): Authentication (wifi_auth_mode_t, 0 = open)

### **Adapters (sockets)**

None.

### **Adapters (plugs)**

None.

Note: This page was generated from the type definition (`WIFI_SCAN.fbt`) and only shows the interface. A detailed description of the behavior is still missing.
