# WIFI_SCAN

![WIFI_SCAN](./WIFI_SCAN.svg)

* * * * * * * * * *

## Einleitung

Beschreibung aus dem Kommentar des Typs: Scan for WiFi networks

Paket: `logiBUS::wifi`

## Verhalten

`REQ` startet den Scan, `IND` meldet das Ende, `GET` liest den Treffer mit dem Index. `Auth` entspricht `wifi_auth_mode_t`.

Auf Boards ohne WLAN (P4) ist `QO` = FALSE und `STATUS` lautet „no WiFi on this board“. Mindest-Firmware: ab b-254 (`g995b6b3d`). Höchstens 8 Bausteine `WIFI_*` mit `IND` zusammen mit `BLE_MODE`, darüber meldet `STATUS` „more than 8 WiFi/BLE FBs with IND“.

Die Angaben stammen von der Firmware-Entwicklung, der Baustein ist gebaut und auf Hardware nicht getestet.

## Schnittstellenstruktur

### **Ereignis-Eingänge**

-   **INIT** (Typ: `EInit`): Service Initialization (mit Daten: `QI`)
-   **REQ** (Typ: `Event`): Start the scan (mit Daten: `QI`)
-   **GET** (Typ: `Event`): Read hit number Index (mit Daten: `QI`, `Index`)

### **Ereignis-Ausgänge**

-   **INITO** (Typ: `EInit`): Initialization Confirm (mit Daten: `QO`, `STATUS`)
-   **CNF** (Typ: `Event`): Scan started or hit read (mit Daten: `QO`, `STATUS`, `Count`, `SSID`, `RSSI`, `Channel`, `Auth`)
-   **IND** (Typ: `Event`): Scan finished (mit Daten: `QO`, `STATUS`, `Count`, `SSID`, `RSSI`, `Channel`, `Auth`)

### **Daten-Eingänge**

-   **QI** (Typ: `BOOL`): Event Input Qualifier
-   **Index** (Typ: `UINT`): Hit number, 0 = strongest network

### **Daten-Ausgänge**

-   **QO** (Typ: `BOOL`): Service Qualifier
-   **STATUS** (Typ: `STRING`): Service Status
-   **Count** (Typ: `UINT`): Number of networks found
-   **SSID** (Typ: `STRING`): Network name
-   **RSSI** (Typ: `SINT`): Signal strength in dBm
-   **Channel** (Typ: `USINT`): WiFi channel
-   **Auth** (Typ: `USINT`): Authentication (wifi_auth_mode_t, 0 = open)

### **Adapter (Sockets)**

Keine.

### **Adapter (Plugs)**

Keine.

Hinweis: Diese Seite wurde aus der Typdefinition (`WIFI_SCAN.fbt`) erzeugt und gibt nur die Schnittstelle wieder. Eine ausführliche Beschreibung des Verhaltens fehlt noch.
