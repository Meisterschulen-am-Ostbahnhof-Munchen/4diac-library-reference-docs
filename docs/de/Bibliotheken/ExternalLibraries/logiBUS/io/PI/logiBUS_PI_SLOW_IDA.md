# logiBUS_PI_SLOW_IDA

* * * * * * * * * *

## Einleitung

`logiBUS_PI_SLOW_IDA` ist ein Baustein für einen Pulseingang (Composite mit Adapter `IN`). Er hat dieselbe Schnittstelle wie [`logiBUS_PI_IDA`](logiBUS_PI_IDA.md). Der Unterschied: Gezählt wird per GPIO-Interrupt auf die steigende Flanke, ohne PCNT-Unit. Der Baustein ist für niedrige Frequenzen gedacht, ca. 2 kHz, vermutlich bis 5 kHz. Das ist geschätzt, nicht gemessen.

**Mindest-Firmware:** `v0.27-alpha-b-290-gb8d76719`. Die zugehörige `logiBUS_io`-ELF lädt nur auf dieser Firmware.

![logiBUS_PI_SLOW_IDA](./logiBUS_PI_SLOW_IDA.svg)

![logiBUS_PI_SLOW_IDA_network](./logiBUS_PI_SLOW_IDA_network.svg)

## Wann welcher Baustein

- [`logiBUS_PI_IDA`](logiBUS_PI_IDA.md): die schnellen Eingänge, gezählt über eine PCNT-Unit. Davon gehen auf ESP32-P4 und ESP32-S3 zusammen mit den Encodern höchstens 4.
- `logiBUS_PI_SLOW_IDA`: für niedrige Frequenzen, braucht keine PCNT-Unit. Empfehlung für 8 Eingänge: `I1`–`I4` mit `logiBUS_PI_IDA`, `I5`–`I8` mit `logiBUS_PI_SLOW_IDA`.
- Auf dem ESP32-P4 und dem ESP32-S31 läuft ein 1-µs-Glitchfilter. Der ESP32-S3 hat keinen.

## Schnittstelle

- Ereignisse: `INIT`/`REQ` (Eingänge), `INITO` (Ausgang); `CNF` und `IND` laufen über den Adapter `IN`
- Eingänge: `QI` (BOOL), `PARAMS` (STRING), `Input` (`logiBUS_PI_S`, `I1`..`I8`), `ImpulseDelta` (DWORD), `TimeDelta` (DWORD, Vorgabe 250), `TimeRateLimit` (DWORD, Vorgabe 100)
- Ausgänge: `QO` (BOOL), `STATUS` (STRING)
- Plug-Adapter `IN` (`adapter::types::unidirectional::AD`): liefert `IND`/`CNF` und den Wert `D1`. Intern wird `logiBUS_PI_SLOW_ID` verwendet.

Typkommentar: „Pulse input by GPIO interrupt (no PCNT). Low frequencies only“. `ImpulseDelta`, `TimeDelta` und `TimeRateLimit` wirken wie bei [`logiBUS_PI_IDA`](logiBUS_PI_IDA.md): Ist `ImpulseDelta` = 0, darf `TimeDelta` nicht 0 sein. `TimeDelta` = `16#FFFFFFFF` schaltet die zyklische Meldung ab, dann werden nur Wertänderungen gemeldet.

## Zugehörige Übung

- [Uebung_185](https://meisterschulen-am-ostbahnhof-munchen-docs.readthedocs.io/projects/4diac-exercises-docs/de/latest/Uebungen/test_B/Uebungen_doc/Uebung_185/): acht Impulszähler, `I1`–`I4` mit `logiBUS_PI_ID`, `I5`–`I8` mit `logiBUS_PI_SLOW_ID`.
