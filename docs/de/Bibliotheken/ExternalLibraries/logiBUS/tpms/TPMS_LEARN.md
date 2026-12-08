# TPMS_LEARN

![TPMS_LEARN](./TPMS_LEARN.svg)

* * * * * * * * * *

## Einleitung

Beschreibung aus dem Kommentar des Typs: Teach-in of BLE tire pressure sensors

Paket: `logiBUS::tpms`

## Verhalten

`REQ` startet das Anlernen für `Seconds` (Vorgabe 60, höchstens 600, 0 = Stopp). Währenddessen läuft der Scan ohne Filter, danach setzt sich der Filter von selbst wieder. `IND` kommt bei jedem neuen unbekannten Sensor und am Ende des Anlernens. `GET` mit Index liefert `Count`, `ID`, `Pressure`, `Battery` und `RSSI`. `Pressure` ist der Überdruck in Pa gegenüber der Umgebung. `Battery` ist bei Clover 0..100 %. Bei Sysgration steht sie auf 255 (kein Batteriestand gesendet), bei einem Batteriefehler des Sensors auf 0. In der Anlernliste stehen höchstens 16 unbekannte Sensoren, ist sie voll, fällt der älteste heraus.

Grenzen: Zusammen mit `TPMS_SENSOR` höchstens 8 TPMS-Bausteine mit `IND`, darüber meldet `STATUS` „more than 8 TPMS FBs with IND“.

Mindest-Firmware: `b-266-g5494b8ae` (v0.27-alpha-b-266-g5494b8ae), der erste Build mit den Host-Tabellen aus `c95b7662`. Mit `b-254` oder älter lädt die ELF nicht, weil 14 Symbole fehlen (`logibus_ble_*`, `logibus_tpms_*`, `CIEC_TIME::setFromMilliSeconds`).

**Sysgration (BSE-09T):** Diese Sensoren brauchen kein Anlernen, sie werden direkt über `TPMS_SENSOR` mit ihrem Etikett (5 Hex-Ziffern) angemeldet.

Sysgration-Sensoren (BSE-09T) erkennt die Firmware ab `v0.27-alpha-b-290-gb8d76719`. Eine ältere Firmware kennt nur Clover-Sensoren.

Die Angaben stammen von der Firmware-Entwicklung. Der Baustein ist entwickelt, die ELFs sind gebaut, auf Hardware ist nichts getestet.

## Schnittstellenstruktur

### **Ereignis-Eingänge**

-   **INIT** (Typ: `EInit`): Service Initialization (mit Daten: `QI`)
-   **REQ** (Typ: `Event`): Start the teach-in for Seconds (0 = stop) (mit Daten: `QI`, `Seconds`)
-   **GET** (Typ: `Event`): Read sensor number Index (mit Daten: `QI`, `Index`)

### **Ereignis-Ausgänge**

-   **INITO** (Typ: `EInit`): Initialization Confirm (mit Daten: `QO`, `STATUS`)
-   **CNF** (Typ: `Event`): Teach-in started/stopped or sensor read (mit Daten: `QO`, `STATUS`, `Remaining`, `Count`, `ID`, `Pressure`, `Battery`, `RSSI`)
-   **IND** (Typ: `Event`): New unknown sensor or teach-in ended (mit Daten: `QO`, `STATUS`, `Remaining`, `Count`, `ID`, `Pressure`, `Battery`, `RSSI`)

### **Daten-Eingänge**

-   **QI** (Typ: `BOOL`): Event Input Qualifier
-   **Seconds** (Typ: `UINT`): Duration of the teach-in in s, 0 = stop (Vorgabewert: `60`)
-   **Index** (Typ: `USINT`): Sensor number, 0 = seen first

### **Daten-Ausgänge**

-   **QO** (Typ: `BOOL`): Service Qualifier
-   **STATUS** (Typ: `STRING`): Service Status
-   **Remaining** (Typ: `UINT`): Remaining seconds of the teach-in
-   **Count** (Typ: `USINT`): Number of unknown sensors
-   **ID** (Typ: `STRING`): Label of the sensor, 6 hex digits
-   **Pressure** (Typ: `UDINT`): Pressure in Pa relative to the ambient
-   **Battery** (Typ: `USINT`): Battery 0..100 %, 255 = not sent, 0 = failure
-   **RSSI** (Typ: `SINT`): Signal strength in dBm

### **Adapter (Sockets)**

Keine.

### **Adapter (Plugs)**

Keine.

Hinweis: Diese Seite wurde aus der Typdefinition (`TPMS_LEARN.fbt`) erzeugt und gibt nur die Schnittstelle wieder. Eine ausführliche Beschreibung des Verhaltens fehlt noch.
