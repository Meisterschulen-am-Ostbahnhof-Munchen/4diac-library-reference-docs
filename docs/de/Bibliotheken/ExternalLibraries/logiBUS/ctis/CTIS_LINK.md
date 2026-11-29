# CTIS_LINK

![CTIS_LINK](./CTIS_LINK.svg)

* * * * * * * * * *

## Einleitung

Beschreibung aus dem Kommentar des Typs: CTIS coupling on ISOBUS (PGN 0xFFEB), also with the compressor unit CompCon

Paket: `logiBUS::ctis`

## Verhalten

Service-Baustein mit `INIT`/`INITO` (`QI`, `QO`, `STATUS`) und dem Plug `CTIS` (Adapter `ACTIS`). `QO` = TRUE, wenn `[ctis_link] enabled = 1` in der `functionalities.ini` steht. `STATUS`: `OK`, `own control function not on the bus yet` oder `disabled ([ctis_link] enabled = 1 in functionalities.ini)`. Typische Verdrahtung: `CTIS_LINK.CTIS` mit `CTIS_LINK_SPLIT.CTIS`.

Mindest-Firmware: erster Build ab LOGIBUS `1d4e89a5`, dazu `make_elf_libs` (Host-Tabelle mit `ctis_link_*`). Den Build nennt die Firmware-Entwicklung, sobald er da ist. Stand laut Firmware-Entwicklung: entwickelt und committet (LOGIBUS `1d4e89a5`, forte `c8a3cf953`, training1 `98f0ac2da`), noch nicht gebaut und auf Hardware nicht getestet.

## Schnittstellenstruktur

### **Ereignis-Eingänge**

-   **INIT** (Typ: `EInit`): Service Initialization (mit Daten: `QI`)

### **Ereignis-Ausgänge**

-   **INITO** (Typ: `EInit`): Initialization Confirm (mit Daten: `QO`, `STATUS`)

### **Daten-Eingänge**

-   **QI** (Typ: `BOOL`): Event Input Qualifier

### **Daten-Ausgänge**

-   **QO** (Typ: `BOOL`): Service Qualifier
-   **STATUS** (Typ: `STRING`): Service Status

### **Adapter (Sockets)**

Keine.

### **Adapter (Plugs)**

-   **CTIS** (Typ: `logiBUS::ctis::ACTIS`): to the application (CTIS_LINK_SPLIT or own composite)

Hinweis: Diese Seite wurde aus der Typdefinition (`CTIS_LINK.fbt`) erzeugt und gibt nur die Schnittstelle wieder. Eine ausführliche Beschreibung des Verhaltens fehlt noch.
