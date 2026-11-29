# TPMS_SENSOR

![TPMS_SENSOR](./TPMS_SENSOR.svg)

* * * * * * * * * *

## Einleitung

Beschreibung aus dem Kommentar des Typs: Values of one BLE tire pressure sensor (Clover format)

Paket: `logiBUS::tpms`

## Verhalten

Ein Reifendrucksensor. Eingänge `QI` und `ID` (6 Hex-Ziffern vom Aufkleber, z. B. `215338`). Ausgänge `QO`, `STATUS`, `Pressure` (UDINT, Pa relativ zur Umgebung, drucklos 0 oder 1000), `Temp` (REAL, °C), `Battery` (USINT, %), `Leak`, `RSSI` und `Age` (TIME seit dem letzten Paket). `IND` kommt bei jedem Paket des Sensors. Nach `INIT` bedeutet `QO` „angemeldet“, bei `CNF`/`IND` bedeutet `QO` „gültige Werte“. Die Zeitüberschreitung macht die Anwendung, mindestens 60 s, weil Pausen von 40 bis 50 s beobachtet wurden. Die MAC des Sensors ist `8x:EA:CA` plus Aufkleber mit `x` = erste Ziffer minus 1, Beispiel `215338` ergibt `81:EA:CA:21:53:38`.

Grenzen: höchstens 8 TPMS-Bausteine mit `IND` gleichzeitig (`TPMS_SENSOR` und `TPMS_LEARN` zusammen), darüber meldet `STATUS` „more than 8 TPMS FBs with IND“. Höchstens 16 angemeldete Sensoren.

Mindest-Firmware: `b-266-g5494b8ae` (v0.27-alpha-b-266-g5494b8ae), der erste Build mit den Host-Tabellen aus `c95b7662`. Mit `b-254` oder älter lädt die ELF nicht, weil 14 Symbole fehlen (`logibus_ble_*`, `logibus_tpms_*`, `CIEC_TIME::setFromMilliSeconds`).

Die Angaben stammen von der Firmware-Entwicklung. Der Baustein ist entwickelt, die ELFs sind gebaut, auf Hardware ist nichts getestet.

## Schnittstellenstruktur

### **Ereignis-Eingänge**

-   **INIT** (Typ: `EInit`): Service Initialization, registers the sensor ID (mit Daten: `QI`, `ID`)
-   **REQ** (Typ: `Event`): Read the last values (mit Daten: `QI`)

### **Ereignis-Ausgänge**

-   **INITO** (Typ: `EInit`): Initialization Confirm (mit Daten: `QO`, `STATUS`)
-   **CNF** (Typ: `Event`): Last values read (mit Daten: `QO`, `STATUS`, `Pressure`, `Temp`, `Battery`, `Leak`, `RSSI`, `Age`)
-   **IND** (Typ: `Event`): New packet of the sensor or change of the state (mit Daten: `QO`, `STATUS`, `Pressure`, `Temp`, `Battery`, `Leak`, `RSSI`, `Age`)

### **Daten-Eingänge**

-   **QI** (Typ: `BOOL`): Event Input Qualifier
-   **ID** (Typ: `STRING`): Label of the sensor, 6 hex digits, e.g. 215338

### **Daten-Ausgänge**

-   **QO** (Typ: `BOOL`): Service Qualifier
-   **STATUS** (Typ: `STRING`): Service Status
-   **Pressure** (Typ: `UDINT`): Pressure in Pa relative to the ambient
-   **Temp** (Typ: `REAL`): Temperature in degC
-   **Battery** (Typ: `USINT`): Battery 0..100 %
-   **Leak** (Typ: `BOOL`): Leak reported by the sensor
-   **RSSI** (Typ: `SINT`): Signal strength of the last packet in dBm
-   **Age** (Typ: `TIME`): Time since the last packet

### **Adapter (Sockets)**

Keine.

### **Adapter (Plugs)**

Keine.

Hinweis: Diese Seite wurde aus der Typdefinition (`TPMS_SENSOR.fbt`) erzeugt und gibt nur die Schnittstelle wieder. Eine ausführliche Beschreibung des Verhaltens fehlt noch.
