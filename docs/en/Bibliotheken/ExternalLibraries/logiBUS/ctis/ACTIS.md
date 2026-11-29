# ACTIS

![ACTIS](./ACTIS.svg)

* * * * * * * * * *

## Introduction

Description from the comment of the type: CTIS coupling between the firmware FB CTIS_LINK (plug) and the application (socket, e.g. CTIS_LINK_SPLIT)

Package: `logiBUS::ctis`

## Behavior

Adapter between firmware and application. From the firmware to the application: `PEER` (`Online1/2`, `SA1/2`, `DevClass1/2`, `Compressor1/2`, `PumpUp1/2`, `PumpDown1/2`, `DiagPage1/2`, `VtActivated1/2`) and `RCMD` (`RCommand` 1..3, `RSlot` 1/2). From the application to the firmware: `SET` (`Compressor`, `PumpUp`, `PumpDown`, `DiagPage`, `VtActivated`, sent every 200 ms) and `CMD` (`Command` 1..3, sent once).

Minimum firmware: first build from LOGIBUS `1d4e89a5`, plus `make_elf_libs` (host table with `ctis_link_*`). The firmware development names the build as soon as it exists. State according to the firmware development: developed and committed (LOGIBUS `1d4e89a5`, forte `c8a3cf953`, training1 `ac8dc8da4`), not built yet and not tested on hardware. See [CTIS coupling](https://ms-muc-docs.de).

## Interface structure

### **Event inputs**

-   **SET** (Type: `Event`): own state, sent every 200 ms (with data: `Compressor`, `PumpUp`, `PumpDown`, `DiagPage`, `VtActivated`)
-   **CMD** (Type: `Event`): command to the partners, sent once (with data: `Command`)

### **Event outputs**

-   **PEER** (Type: `Event`): state of the two partners changed (with data: `Online1`, `SA1`, `DevClass1`, `Compressor1`, `PumpUp1`, `PumpDown1`, `DiagPage1`, `VtActivated1`, `Online2`, `SA2`, `DevClass2`, `Compressor2`, `PumpUp2`, `PumpDown2`, `DiagPage2`, `VtActivated2`)
-   **RCMD** (Type: `Event`): a partner sent a command that passed the checks (edge, both VT activated, TAN) (with data: `RCommand`, `RSlot`)

### **Data inputs**

-   **Compressor** (Type: `BOOL`): I need the compressor
-   **PumpUp** (Type: `BOOL`): own valve UP (street) active
-   **PumpDown** (Type: `BOOL`): own valve DOWN (field) active
-   **DiagPage** (Type: `BOOL`): on the configuration page, the partner follows
-   **VtActivated** (Type: `BOOL`): own VT client active; commands only pass when both sides have it
-   **Command** (Type: `USINT`): command to the partners: 1 = street, 2 = field, 3 = stop

### **Data outputs**

-   **Online1** (Type: `BOOL`): partner 1 sends (timeout 600 ms)
-   **SA1** (Type: `USINT`): source address of partner 1, 255 = never seen
-   **DevClass1** (Type: `USINT`): Device Class of partner 1: 1 tractor, 11 trailer, 13 CompCon (compressor unit), 255 = never seen
-   **Compressor1** (Type: `BOOL`): partner 1 needs the compressor
-   **PumpUp1** (Type: `BOOL`): partner 1: valve UP active
-   **PumpDown1** (Type: `BOOL`): partner 1: valve DOWN active
-   **DiagPage1** (Type: `BOOL`): partner 1 is on the configuration page
-   **VtActivated1** (Type: `BOOL`): partner 1: VT client active
-   **Online2** (Type: `BOOL`): partner 2 sends (timeout 600 ms)
-   **SA2** (Type: `USINT`): source address of partner 2, 255 = never seen
-   **DevClass2** (Type: `USINT`): Device Class of partner 2: 1 tractor, 11 trailer, 13 CompCon (compressor unit), 255 = never seen
-   **Compressor2** (Type: `BOOL`): partner 2 needs the compressor
-   **PumpUp2** (Type: `BOOL`): partner 2: valve UP active
-   **PumpDown2** (Type: `BOOL`): partner 2: valve DOWN active
-   **DiagPage2** (Type: `BOOL`): partner 2 is on the configuration page
-   **VtActivated2** (Type: `BOOL`): partner 2: VT client active
-   **RCommand** (Type: `USINT`): accepted command of a partner: 1 = street, 2 = field, 3 = stop
-   **RSlot** (Type: `USINT`): partner that sent it: 1 or 2

Note: This page was generated from the type definition (`ACTIS.adp`) and only shows the interface. A detailed description of the behavior is still missing.
