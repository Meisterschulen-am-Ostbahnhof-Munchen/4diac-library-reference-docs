# WIFI_STA

![WIFI_STA](./WIFI_STA.svg)

* * * * * * * * * *

## Einleitung

Beschreibung aus dem Kommentar des Typs: Connect logiBUS as WiFi station to a network

Paket: `logiBUS::wifi`

## Verhalten

`CONNECT` und `DISCONNECT` mit `SSID`, `Password` und `Save`. Ein `DISCONNECT` trennt eine IDE-Verbindung, die über dasselbe WLAN läuft.

Auf Boards ohne WLAN (P4) ist `QO` = FALSE und `STATUS` lautet „no WiFi on this board“. Die Angaben stammen von der Firmware-Entwicklung, der Baustein ist gebaut und auf Hardware nicht getestet.

## Schnittstellenstruktur

### **Ereignis-Eingänge**

-   **INIT** (Typ: `EInit`): Service Initialization (mit Daten: `QI`)
-   **CONNECT** (Typ: `Event`): Connect to SSID (mit Daten: `QI`, `SSID`, `Password`, `Save`)
-   **DISCONNECT** (Typ: `Event`): Disconnect, no reconnect (mit Daten: `QI`)

### **Ereignis-Ausgänge**

-   **INITO** (Typ: `EInit`): Initialization Confirm (mit Daten: `QO`, `STATUS`, `Connected`, `IP`)
-   **CNF** (Typ: `Event`): Confirmation of Requested Service (mit Daten: `QO`, `STATUS`, `Connected`, `IP`)
-   **IND** (Typ: `Event`): Station state changed (mit Daten: `QO`, `STATUS`, `Connected`, `IP`)

### **Daten-Eingänge**

-   **QI** (Typ: `BOOL`): Event Input Qualifier
-   **SSID** (Typ: `STRING`): Network name
-   **Password** (Typ: `STRING`): Network password
-   **Save** (Typ: `BOOL`): TRUE: write SSID and Password to /data/wlan.ini

### **Daten-Ausgänge**

-   **QO** (Typ: `BOOL`): Service Qualifier
-   **STATUS** (Typ: `STRING`): Service Status
-   **Connected** (Typ: `BOOL`): TRUE: connected and IP received
-   **IP** (Typ: `STRING`): IP address of the station

### **Adapter (Sockets)**

Keine.

### **Adapter (Plugs)**

Keine.

Hinweis: Diese Seite wurde aus der Typdefinition (`WIFI_STA.fbt`) erzeugt und gibt nur die Schnittstelle wieder. Eine ausführliche Beschreibung des Verhaltens fehlt noch.
