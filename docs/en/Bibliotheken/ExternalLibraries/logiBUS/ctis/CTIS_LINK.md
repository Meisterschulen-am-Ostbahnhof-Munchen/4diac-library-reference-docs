# CTIS_LINK

![CTIS_LINK](./CTIS_LINK.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: CTIS coupling on ISOBUS (PGN 0xFFEB), also with the compressor unit CompCon

Package: `logiBUS::ctis`

## Behavior

Service block with `INIT`/`INITO` (`QI`, `QO`, `STATUS`) and the plug `CTIS` (adapter `ACTIS`). `QO` = TRUE when `[ctis_link] enabled = 1` is set in `functionalities.ini`. `STATUS`: `OK`, `own control function not on the bus yet` or `disabled ([ctis_link] enabled = 1 in functionalities.ini)`. Typical wiring: `CTIS_LINK.CTIS` to `CTIS_LINK_SPLIT.CTIS`.

Minimum firmware: first build from LOGIBUS `1d4e89a5`, plus `make_elf_libs` (host table with `ctis_link_*`). The firmware development names the build as soon as it exists. State according to the firmware development: developed and committed (LOGIBUS `1d4e89a5`, forte `c8a3cf953`, training1 `98f0ac2da`), not built yet and not tested on hardware. See [CTIS coupling](https://ms-muc-docs.de).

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
