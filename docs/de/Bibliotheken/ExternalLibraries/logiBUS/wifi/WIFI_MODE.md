# WIFI_MODE

![WIFI_MODE](./WIFI_MODE.svg)

* * * * * * * * * *

## Einleitung

Beschreibung aus dem Kommentar des Typs: Switch the WiFi mode of logiBUS

Paket: `logiBUS::wifi`

## Verhalten

`Mode`: 0 = aus, 1 = STA, 2 = AP, 3 = APSTA. `Save` schreibt in die `wlan.ini`. Mode 2 und 3 werden mit „AP + BLE unstable (Espressif C1), switch BLE off first“ abgelehnt, solange BLE an ist. Ein Moduswechsel trennt eine IDE-Verbindung, die über dasselbe WLAN läuft.

Auf Boards ohne WLAN (P4) ist `QO` = FALSE und `STATUS` lautet „no WiFi on this board“. Mindest-Firmware: ab b-254 (`g995b6b3d`). Höchstens 8 Bausteine `WIFI_*` mit `IND` zusammen mit `BLE_MODE`, darüber meldet `STATUS` „more than 8 WiFi/BLE FBs with IND“.

Die Angaben stammen von der Firmware-Entwicklung, der Baustein ist gebaut und auf Hardware nicht getestet.

## Schnittstellenstruktur

### **Ereignis-Eingänge**

-   **INIT** (Typ: `EInit`): Service Initialization (switches nothing) (mit Daten: `QI`, `Mode`, `Save`)
-   **REQ** (Typ: `Event`): Switch to Mode (mit Daten: `QI`, `Mode`, `Save`)

### **Ereignis-Ausgänge**

-   **INITO** (Typ: `EInit`): Initialization Confirm (mit Daten: `QO`, `STATUS`)
-   **CNF** (Typ: `Event`): Confirmation of Requested Service (mit Daten: `QO`, `STATUS`)

### **Daten-Eingänge**

-   **QI** (Typ: `BOOL`): Event Input Qualifier
-   **Mode** (Typ: `USINT`): 0 = off, 1 = STA, 2 = AP, 3 = APSTA
-   **Save** (Typ: `BOOL`): TRUE: write the mode to /data/wlan.ini

### **Daten-Ausgänge**

-   **QO** (Typ: `BOOL`): Service Qualifier
-   **STATUS** (Typ: `STRING`): Service Status

### **Adapter (Sockets)**

Keine.

### **Adapter (Plugs)**

Keine.

Hinweis: Diese Seite wurde aus der Typdefinition (`WIFI_MODE.fbt`) erzeugt und gibt nur die Schnittstelle wieder. Eine ausführliche Beschreibung des Verhaltens fehlt noch.
