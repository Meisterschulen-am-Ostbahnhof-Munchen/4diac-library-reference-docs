# CTIS_LINK

![CTIS_LINK](./CTIS_LINK.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: CTIS coupling on ISOBUS (PGN 0xFFEB), also with the compressor unit CompCon

Package: `logiBUS::ctis`

## Behavior

Service block with `INIT`/`INITO` (`QI`, `QO`, `STATUS`) and the plug `CTIS` (adapter `ACTIS`). `QO` = TRUE when `[ctis_link] enabled = 1` is set in `functionalities.ini`. `STATUS`: `OK`, `own control function not on the bus yet` or `disabled ([ctis_link] enabled = 1 in functionalities.ini)`. Typical wiring: `CTIS_LINK.CTIS` to `CTIS_LINK_SPLIT.CTIS`.

Minimum firmware: `b-276-ga607c6f4` (v0.27-alpha-b-276-ga607c6f4). With older firmware the ELF does not load because the symbols `ctis_link_*` are missing. State according to the firmware development: developed and committed (LOGIBUS `1d4e89a5`, forte `c8a3cf953`, training1 `ac8dc8da4`), firmware built, not tested on hardware.

## Interface structure

### **Event inputs**

-   **INIT** (Type: `EInit`): Service Initialization (with data: `QI`)

### **Event outputs**

-   **INITO** (Type: `EInit`): Initialization Confirm (with data: `QO`, `STATUS`)

### **Data inputs**

-   **QI** (Type: `BOOL`): Event Input Qualifier

### **Data outputs**

-   **QO** (Type: `BOOL`): Service Qualifier
-   **STATUS** (Type: `STRING`): Service Status

### **Adapters (sockets)**

None.

### **Adapters (plugs)**

-   **CTIS** (Type: `logiBUS::ctis::ACTIS`): to the application (CTIS_LINK_SPLIT or own composite)

Note: This page was generated from the type definition (`CTIS_LINK.fbt`) and only shows the interface. A detailed description of the behavior is still missing.
