# logiBUS_PI_FREQ_IDA

* * * * * * * * * *

## Introduction

`logiBUS_PI_FREQ_IDA` is a block that measures the frequency of a pulse input in Hz (composite with adapter `IN`). As with [`logiBUS_PI_SLOW_ID`](logiBUS_PI_SLOW_ID.md), it measures by GPIO interrupt, without a PCNT unit. The IO layer measures the time between the edges to the microsecond. The FORTE event queue therefore does not distort the value.

**Minimum firmware:** The new `logiBUS_io` ELF needs the firmware symbols `elf_isr_gpio_period`, `elf_isr_gpio_period_init` and `elf_isr_gpio_period_read`. It therefore no longer loads on `v0.27-alpha-b-290-gb8d76719`. The matching firmware is `v0.27-alpha-b-294-gd40aa7d6` or newer. The library stays at version 3.3.0, so from the next release `logiBUS_io` 3.3.0 also needs the new firmware. This state is not tested on hardware. According to the firmware development the ELFs are built, not verified by me.

**Note (APIXON Node-ISO 20, ESP32-P4):** for now use `logiBUS_PI_FREQ_IDA` only on `I1`/`I2`. Observations of the firmware development, not verified by me: on `I1`/`I2` the values are accurate, on `I3`-`I8` (with 100 nF at the input) they are not. The investigation is still going on.

![logiBUS_PI_FREQ_IDA](./logiBUS_PI_FREQ_IDA.svg)

![logiBUS_PI_FREQ_IDA_network](./logiBUS_PI_FREQ_IDA_network.svg)

## Measuring principle

- The rising edge is counted.
- The frequency is: edges divided by the time from the last edge of the previous measurement to the last edge of the current measurement. This avoids a ±1 pulse error.
- When no more edges arrive, the value falls at most to 1/(time since the last edge). At standstill it therefore falls quickly and without a jump.
- After the start or after a timeout, the first edge only sets the reference. A value comes from the second edge on.
- After `Timeout` milliseconds without an edge, the block reports 0 Hz.

The block complements the counters: [`logiBUS_PI_ID`](logiBUS_PI_ID.md) and [`logiBUS_PI_SLOW_ID`](logiBUS_PI_SLOW_ID.md) deliver a counter value, `logiBUS_PI_FREQ_IDA` delivers a frequency.

## Interface

- Events: `INIT`/`REQ` (inputs), `INITO` (output); `CNF` and `IND` go through the adapter `IN`
- Inputs: `QI` (BOOL), `PARAMS` (STRING), `Input` (`logiBUS_PI_S`, `I1`..`I8`), `ImpulseDelta` (DWORD), `TimeDelta` (DWORD), `TimeRateLimit` (DWORD), `Timeout` (DWORD)
- Outputs: `QO` (BOOL), `STATUS` (STRING)
- Plug adapter `IN` (`adapter::types::unidirectional::AR`): delivers `IND`/`CNF` and the frequency `D1` (REAL). `logiBUS_PI_FREQ_ID` is used internally.

Type comment: "Frequency of a pulse input in Hz, GPIO interrupt (no PCNT)".

| Input | Meaning |
| --- | --- |
| `ImpulseDelta` (default 0) | Minimum number of edges per measurement. 0 means: it is measured every time. |
| `TimeDelta` (default 250 ms) | An `IND` comes at the latest after this time. `16#FFFFFFFF` switches the cyclic report off, then only value changes are reported. |
| `TimeRateLimit` (default 100 ms) | Minimum interval between two `IND`. |
| `Timeout` (default 0) | This many ms without an edge, then 0 Hz is reported. 0 means automatically 2 × `TimeDelta`, with `TimeDelta` = `16#FFFFFFFF` it is 2000 ms. |

## Frequency limit and glitch filter

As with `logiBUS_PI_SLOW_ID`, the frequency limit is some kHz (estimated, not measured). A 1 µs glitch filter runs on the ESP32-P4. The statements come from the firmware development, not verified by me.

## Related exercise

- [Uebung_186_AX](https://meisterschulen-am-ostbahnhof-munchen-docs.readthedocs.io/projects/4diac-exercises-docs/en/latest/Uebungen/test_AX/Uebungen_doc/Uebung_186_AX/): frequency in Hz on `I5`–`I8`, `Qn` lights while the frequency is greater than 0.
