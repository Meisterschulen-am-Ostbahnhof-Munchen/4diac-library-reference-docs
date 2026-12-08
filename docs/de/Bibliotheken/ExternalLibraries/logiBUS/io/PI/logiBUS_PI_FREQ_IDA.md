# logiBUS_PI_FREQ_IDA

* * * * * * * * * *

## Einleitung

`logiBUS_PI_FREQ_IDA` ist ein Baustein, der die Frequenz eines Pulseingangs in Hz misst (Composite mit Adapter `IN`). Gemessen wird wie bei [`logiBUS_PI_SLOW_ID`](logiBUS_PI_SLOW_ID.md) per GPIO-Interrupt, ohne PCNT-Unit. Der IO-Layer misst die Zeit zwischen den Flanken auf die Mikrosekunde genau. Die Event-Queue von FORTE verfälscht den Wert deshalb nicht.

**Mindest-Firmware:** Die neue `logiBUS_io`-ELF braucht die Firmware-Symbole `elf_isr_gpio_period`, `elf_isr_gpio_period_init` und `elf_isr_gpio_period_read`. Mit `v0.27-alpha-b-290-gb8d76719` lädt sie deshalb nicht mehr. Die passende Firmware ist `v0.27-alpha-b-294-gd40aa7d6` oder neuer. Die Bibliothek bleibt bei Version 3.3.0, ab dem nächsten Release braucht also auch `logiBUS_io` 3.3.0 die neue Firmware. Dieser Stand ist auf Hardware nicht getestet. Die ELFs sind laut Firmware-Entwicklung gebaut, von mir nicht geprüft.

**Hinweis (kommt mit der nächsten `logiBUS_io`-ELF, laut Firmware-Entwicklung, von mir nicht geprüft):** Bei `logiBUS_PI_FREQ_IDA` schaltet die Firmware die Pad-Hysterese (Schmitt-Trigger) des Eingangspins ein. Das geht auf Chips, die sie haben: ESP32-P4 und ESP32-S31. Der ESP32-S3 hat keine, dort ändert sich nichts. Gedacht ist das für langsame Flanken, etwa durch einen Kondensator am Eingang. `logiBUS_PI_SLOW_ID` bleibt bewusst ohne Hysterese.

![logiBUS_PI_FREQ_IDA](./logiBUS_PI_FREQ_IDA.svg)

![logiBUS_PI_FREQ_IDA_network](./logiBUS_PI_FREQ_IDA_network.svg)

## Messprinzip

- Gezählt wird die steigende Flanke.
- Die Frequenz ergibt sich aus: Flanken geteilt durch die Zeit von der letzten Flanke der vorigen Messung bis zur letzten Flanke der aktuellen Messung. Dadurch gibt es keinen Fehler von ±1 Impuls.
- Kommen keine Flanken mehr, sinkt der Wert höchstens auf 1/(Zeit seit der letzten Flanke). Bei Stillstand fällt er also schnell und ohne Sprung.
- Nach dem Start legt die erste Flanke nur den Bezug fest. Einen Wert gibt es ab der zweiten Flanke.
- Nach `Timeout` Millisekunden ohne Flanke meldet der Baustein 0 Hz.
- **Neu mit der nächsten ELF (laut Firmware-Entwicklung, von mir nicht geprüft):** Nach dem Timeout bleibt der Bezug erhalten. Die nächste Flanke liefert sofort wieder einen Wert, wenn sie weniger als 2 × `Timeout` nach der vorigen gemessenen Flanke kommt. Kommt sie später, gilt das als Stillstand, und die erste Flanke startet nur eine neue Messung. Bisher legte die erste Flanke nach jedem Timeout nur den Bezug fest.
- Empfehlung: `Timeout` mindestens 2 × die längste erwartete Periode. Die tiefste messbare Frequenz ist etwa 1/`Timeout`.

Der Baustein ergänzt die Zähler: [`logiBUS_PI_ID`](logiBUS_PI_ID.md) und [`logiBUS_PI_SLOW_ID`](logiBUS_PI_SLOW_ID.md) liefern einen Zählerstand, `logiBUS_PI_FREQ_IDA` liefert eine Frequenz.

## Schnittstelle

- Ereignisse: `INIT`/`REQ` (Eingänge), `INITO` (Ausgang); `CNF` und `IND` laufen über den Adapter `IN`
- Eingänge: `QI` (BOOL), `PARAMS` (STRING), `Input` (`logiBUS_PI_S`, `I1`..`I8`), `ImpulseDelta` (DWORD), `TimeDelta` (DWORD), `TimeRateLimit` (DWORD), `Timeout` (DWORD)
- Ausgänge: `QO` (BOOL), `STATUS` (STRING)
- Plug-Adapter `IN` (`adapter::types::unidirectional::AR`): liefert `IND`/`CNF` und die Frequenz `D1` (REAL). Intern wird `logiBUS_PI_FREQ_ID` verwendet.

Typkommentar: „Frequency of a pulse input in Hz, GPIO interrupt (no PCNT)“.

| Eingang | Bedeutung |
| --- | --- |
| `ImpulseDelta` (Vorgabe 0) | Mindestzahl Flanken pro Messung. 0 heißt: Es wird jedes Mal gemessen. |
| `TimeDelta` (Vorgabe 250 ms) | Spätestens nach dieser Zeit kommt ein `IND`. `16#FFFFFFFF` schaltet die zyklische Meldung ab, dann werden nur Wertänderungen gemeldet. |
| `TimeRateLimit` (Vorgabe 100 ms) | Mindestabstand zwischen zwei `IND`. |
| `Timeout` (Vorgabe 0) | So viele ms ohne Flanke, dann wird 0 Hz gemeldet. 0 heißt automatisch 2 × `TimeDelta`, bei `TimeDelta` = `16#FFFFFFFF` sind es 2000 ms. |

## Frequenzgrenze und Glitchfilter

Die Frequenzgrenze liegt wie bei `logiBUS_PI_SLOW_ID` bei einigen kHz (geschätzt, nicht gemessen). Auf dem ESP32-P4 läuft ein 1-µs-Glitchfilter. Die Angaben stammen von der Firmware-Entwicklung, von mir nicht geprüft.

## Zugehörige Übung

- [Uebung_186_AX](https://meisterschulen-am-ostbahnhof-munchen-docs.readthedocs.io/projects/4diac-exercises-docs/de/latest/Uebungen/test_AX/Uebungen_doc/Uebung_186_AX/): Frequenz in Hz an `I5`–`I8`, `Qn` leuchtet, solange die Frequenz größer 0 ist.
