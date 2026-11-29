# BLE_MODE

![BLE_MODE](./BLE_MODE.svg)

* * * * * * * * * *

## Einleitung

Beschreibung aus dem Kommentar des Typs: Switch BLE of logiBUS on or off

Paket: `logiBUS::tpms`

## Verhalten

`Enable` (BOOL) schaltet BLE, `Save` schreibt `[general] ble` in die `wlan.ini`. Ausgänge `Scanning` und `Packets` (Werbepakete seit dem Boot). `IND` bei jeder Änderung des BLE-Zustands. Im AP-Modus lautet `STATUS` „switch to WiFi mode 0 or 1 first“. Der Eingang hieß zuerst `ON`, das ist ein reserviertes Schlüsselwort, deshalb heißt er jetzt `Enable`.

Grenzen: `WIFI_*` mit `IND` und `BLE_MODE` teilen sich zusammen 8 Plätze, darüber meldet `STATUS` „more than 8 WiFi/BLE FBs with IND“.

Mindest-Firmware: `b-266-g5494b8ae` (v0.27-alpha-b-266-g5494b8ae), der erste Build mit den Host-Tabellen aus `c95b7662`. Mit `b-254` oder älter lädt die ELF nicht, weil 14 Symbole fehlen (`logibus_ble_*`, `logibus_tpms_*`, `CIEC_TIME::setFromMilliSeconds`).

Die Angaben stammen von der Firmware-Entwicklung. Der Baustein ist entwickelt, die ELFs sind gebaut, auf Hardware ist nichts getestet.

## Schnittstellenstruktur

### **Ereignis-Eingänge**

-   **INIT** (Typ: `EInit`): Service Initialization (mit Daten: `QI`)
-   **REQ** (Typ: `Event`): Switch BLE (mit Daten: `QI`, `Enable`, `Save`)

### **Ereignis-Ausgänge**

-   **INITO** (Typ: `EInit`): Initialization Confirm (mit Daten: `QO`, `STATUS`, `Scanning`, `Packets`)
-   **CNF** (Typ: `Event`): Switching requested (mit Daten: `QO`, `STATUS`, `Scanning`, `Packets`)
-   **IND** (Typ: `Event`): BLE state changed (mit Daten: `QO`, `STATUS`, `Scanning`, `Packets`)

### **Daten-Eingänge**

-   **QI** (Typ: `BOOL`): Event Input Qualifier
-   **Enable** (Typ: `BOOL`): TRUE = BLE on, FALSE = off
-   **Save** (Typ: `BOOL`): Also write to /data/wlan.ini

### **Daten-Ausgänge**

-   **QO** (Typ: `BOOL`): Service Qualifier
-   **STATUS** (Typ: `STRING`): Service Status
-   **Scanning** (Typ: `BOOL`): BLE scan runs
-   **Packets** (Typ: `UDINT`): Advertising packets received since boot

### **Adapter (Sockets)**

Keine.

### **Adapter (Plugs)**

Keine.

Hinweis: Diese Seite wurde aus der Typdefinition (`BLE_MODE.fbt`) erzeugt und gibt nur die Schnittstelle wieder. Eine ausführliche Beschreibung des Verhaltens fehlt noch.
