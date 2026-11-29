# WIFI_AP

![WIFI_AP](./WIFI_AP.svg)

* * * * * * * * * *

## Einleitung

Beschreibung aus dem Kommentar des Typs: Configure the WiFi access point of logiBUS

Paket: `logiBUS::wifi`

## Verhalten

Parameter `SSID`, `Password`, `Channel`, `MaxClients` und `Save`.

Auf Boards ohne WLAN (P4) ist `QO` = FALSE und `STATUS` lautet „no WiFi on this board“. Mindest-Firmware: ab b-254 (`g995b6b3d`). Höchstens 8 Bausteine `WIFI_*` mit `IND` zusammen mit `BLE_MODE`, darüber meldet `STATUS` „more than 8 WiFi/BLE FBs with IND“.

Die Angaben stammen von der Firmware-Entwicklung, der Baustein ist gebaut und auf Hardware nicht getestet.

## Schnittstellenstruktur

### **Ereignis-Eingänge**

-   **INIT** (Typ: `EInit`): Service Initialization (mit Daten: `QI`)
-   **REQ** (Typ: `Event`): Apply the settings (mit Daten: `QI`, `SSID`, `Password`, `Channel`, `MaxClients`, `Save`)

### **Ereignis-Ausgänge**

-   **INITO** (Typ: `EInit`): Initialization Confirm (mit Daten: `QO`, `STATUS`)
-   **CNF** (Typ: `Event`): Confirmation of Requested Service (mit Daten: `QO`, `STATUS`)

### **Daten-Eingänge**

-   **QI** (Typ: `BOOL`): Event Input Qualifier
-   **SSID** (Typ: `STRING`): Network name of the access point
-   **Password** (Typ: `STRING`): Empty = open, otherwise 8..63 characters
-   **Channel** (Typ: `USINT`): WiFi channel 1..13 (Vorgabewert: `1`)
-   **MaxClients** (Typ: `USINT`): Max. clients 1..10 (Vorgabewert: `4`)
-   **Save** (Typ: `BOOL`): TRUE: write the settings to /data/wlan.ini

### **Daten-Ausgänge**

-   **QO** (Typ: `BOOL`): Service Qualifier
-   **STATUS** (Typ: `STRING`): Service Status

### **Adapter (Sockets)**

Keine.

### **Adapter (Plugs)**

Keine.

Hinweis: Diese Seite wurde aus der Typdefinition (`WIFI_AP.fbt`) erzeugt und gibt nur die Schnittstelle wieder. Eine ausführliche Beschreibung des Verhaltens fehlt noch.
