# CTIS_LINK_SPLIT

![CTIS_LINK_SPLIT](./CTIS_LINK_SPLIT.svg)

* * * * * * * * * *

## Einleitung

Beschreibung aus dem Kommentar des Typs: Splits the adapter CTIS_LINK into plain events and data

Paket: `logiBUS::ctis`

## Verhalten

Composite mit dem Socket `CTIS`. Es führt alle Adapter-Ereignisse und -Daten als normale Pins heraus. Typische Verdrahtung: `CTIS_LINK.CTIS` mit `CTIS_LINK_SPLIT.CTIS`.

Mindest-Firmware: erster Build ab LOGIBUS `1d4e89a5`, dazu `make_elf_libs` (Host-Tabelle mit `ctis_link_*`). Den Build nennt die Firmware-Entwicklung, sobald er da ist. Stand laut Firmware-Entwicklung: entwickelt und committet (LOGIBUS `1d4e89a5`, forte `c8a3cf953`, training1 `ac8dc8da4`), noch nicht gebaut und auf Hardware nicht getestet.

## Schnittstellenstruktur

### **Ereignis-Eingänge**

-   **SET** (Typ: `Event`): own state, sent every 200 ms (mit Daten: `Compressor`, `PumpUp`, `PumpDown`, `DiagPage`, `VtActivated`)
-   **CMD** (Typ: `Event`): command to the partners, sent once (mit Daten: `Command`)

### **Ereignis-Ausgänge**

-   **PEER** (Typ: `Event`): state of the two partners changed (mit Daten: `Online1`, `SA1`, `DevClass1`, `Compressor1`, `PumpUp1`, `PumpDown1`, `DiagPage1`, `VtActivated1`, `Online2`, `SA2`, `DevClass2`, `Compressor2`, `PumpUp2`, `PumpDown2`, `DiagPage2`, `VtActivated2`)
-   **RCMD** (Typ: `Event`): a partner sent a command that passed the checks (edge, both VT activated, TAN) (mit Daten: `RCommand`, `RSlot`)

### **Daten-Eingänge**

-   **Compressor** (Typ: `BOOL`): I need the compressor
-   **PumpUp** (Typ: `BOOL`): own valve UP (street) active
-   **PumpDown** (Typ: `BOOL`): own valve DOWN (field) active
-   **DiagPage** (Typ: `BOOL`): on the configuration page, the partner follows
-   **VtActivated** (Typ: `BOOL`): own VT client active; commands only pass when both sides have it
-   **Command** (Typ: `USINT`): command to the partners: 1 = street, 2 = field, 3 = stop

### **Daten-Ausgänge**

-   **Online1** (Typ: `BOOL`): partner 1 sends (timeout 600 ms)
-   **SA1** (Typ: `USINT`): source address of partner 1, 255 = never seen
-   **DevClass1** (Typ: `USINT`): Device Class of partner 1: 1 tractor, 11 trailer, 13 CompCon (compressor unit), 255 = never seen
-   **Compressor1** (Typ: `BOOL`): partner 1 needs the compressor
-   **PumpUp1** (Typ: `BOOL`): partner 1: valve UP active
-   **PumpDown1** (Typ: `BOOL`): partner 1: valve DOWN active
-   **DiagPage1** (Typ: `BOOL`): partner 1 is on the configuration page
-   **VtActivated1** (Typ: `BOOL`): partner 1: VT client active
-   **Online2** (Typ: `BOOL`): partner 2 sends (timeout 600 ms)
-   **SA2** (Typ: `USINT`): source address of partner 2, 255 = never seen
-   **DevClass2** (Typ: `USINT`): Device Class of partner 2: 1 tractor, 11 trailer, 13 CompCon (compressor unit), 255 = never seen
-   **Compressor2** (Typ: `BOOL`): partner 2 needs the compressor
-   **PumpUp2** (Typ: `BOOL`): partner 2: valve UP active
-   **PumpDown2** (Typ: `BOOL`): partner 2: valve DOWN active
-   **DiagPage2** (Typ: `BOOL`): partner 2 is on the configuration page
-   **VtActivated2** (Typ: `BOOL`): partner 2: VT client active
-   **RCommand** (Typ: `USINT`): accepted command of a partner: 1 = street, 2 = field, 3 = stop
-   **RSlot** (Typ: `USINT`): partner that sent it: 1 or 2

### **Adapter (Sockets)**

-   **CTIS** (Typ: `logiBUS::ctis::ACTIS`): plug of CTIS_LINK

### **Adapter (Plugs)**

Keine.

Hinweis: Diese Seite wurde aus der Typdefinition (`CTIS_LINK_SPLIT.fbt`) erzeugt und gibt nur die Schnittstelle wieder. Eine ausführliche Beschreibung des Verhaltens fehlt noch.
