# WIFI_STATUS

![WIFI_STATUS](./WIFI_STATUS.svg)

* * * * * * * * * *

## Einleitung

Beschreibung aus dem Kommentar des Typs: State of the WiFi of logiBUS (mode, station, access point)

Paket: `logiBUS::wifi`

## Verhalten

`INIT`/`REQ` löst `INITO`/`CNF`/`IND` aus. Ausgänge: `Mode`, `StaConnected`, `SSID`, `IP`, `RSSI`, `ApClients`. `IND` kommt bei jeder Änderung.

Auf Boards ohne WLAN (P4) ist `QO` = FALSE und `STATUS` lautet „no WiFi on this board“. Mindest-Firmware: ab b-254 (`g995b6b3d`). Höchstens 8 Bausteine `WIFI_*` mit `IND` zusammen mit `BLE_MODE`, darüber meldet `STATUS` „more than 8 WiFi/BLE FBs with IND“.

Die Angaben stammen von der Firmware-Entwicklung, der Baustein ist gebaut und auf Hardware nicht getestet.

## Schnittstellenstruktur

### **Ereignis-Eingänge**

-   **INIT** (Typ: `EInit`): Service Initialization (mit Daten: `QI`)
-   **REQ** (Typ: `Event`): Read the current state (mit Daten: `QI`)

### **Ereignis-Ausgänge**

-   **INITO** (Typ: `EInit`): Initialization Confirm (mit Daten: `QO`, `STATUS`, `Mode`, `StaConnected`, `SSID`, `IP`, `RSSI`, `ApClients`, `ApIP`)
-   **CNF** (Typ: `Event`): Confirmation of Requested Service (mit Daten: `QO`, `STATUS`, `Mode`, `StaConnected`, `SSID`, `IP`, `RSSI`, `ApClients`, `ApIP`)
-   **IND** (Typ: `Event`): WiFi state changed (mit Daten: `QO`, `STATUS`, `Mode`, `StaConnected`, `SSID`, `IP`, `RSSI`, `ApClients`, `ApIP`)

### **Daten-Eingänge**

-   **QI** (Typ: `BOOL`): Event Input Qualifier

### **Daten-Ausgänge**

-   **QO** (Typ: `BOOL`): Service Qualifier
-   **STATUS** (Typ: `STRING`): Service Status
-   **Mode** (Typ: `USINT`): 0 = off, 1 = STA, 2 = AP, 3 = APSTA
-   **StaConnected** (Typ: `BOOL`): TRUE: station connected to a network
-   **SSID** (Typ: `STRING`): Network of the station
-   **IP** (Typ: `STRING`): IP address of the station
-   **RSSI** (Typ: `SINT`): Signal strength of the station in dBm
-   **ApClients** (Typ: `USINT`): Clients connected to the access point
-   **ApIP** (Typ: `STRING`): IP address of the access point

### **Adapter (Sockets)**

Keine.

### **Adapter (Plugs)**

Keine.

Hinweis: Diese Seite wurde aus der Typdefinition (`WIFI_STATUS.fbt`) erzeugt und gibt nur die Schnittstelle wieder. Eine ausführliche Beschreibung des Verhaltens fehlt noch.
