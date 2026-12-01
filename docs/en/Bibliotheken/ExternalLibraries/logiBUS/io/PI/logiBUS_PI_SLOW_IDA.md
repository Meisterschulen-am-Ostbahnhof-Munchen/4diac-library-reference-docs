# logiBUS_PI_SLOW_IDA

* * * * * * * * * *

## Introduction

`logiBUS_PI_SLOW_IDA` is a block for a pulse input (composite with adapter `IN`). It has the same interface as [`logiBUS_PI_IDA`](logiBUS_PI_IDA.md). The difference: counting is done by a GPIO interrupt on the rising edge, without a PCNT unit. The block is meant for low frequencies, about 2 kHz, probably up to 5 kHz. This is estimated, not measured.

**Minimum firmware:** `v0.27-alpha-b-290-gb8d76719`. The matching `logiBUS_io` ELF only loads on this firmware.

![logiBUS_PI_SLOW_IDA](./logiBUS_PI_SLOW_IDA.svg)

![logiBUS_PI_SLOW_IDA_network](./logiBUS_PI_SLOW_IDA_network.svg)

## Which block when

- [`logiBUS_PI_IDA`](logiBUS_PI_IDA.md): the fast inputs, counted through a PCNT unit. On the ESP32-P4 and ESP32-S3 at most 4 of them work together with the encoders.
- `logiBUS_PI_SLOW_IDA`: for low frequencies, needs no PCNT unit. Recommendation for 8 inputs: `I1`–`I4` with `logiBUS_PI_IDA`, `I5`–`I8` with `logiBUS_PI_SLOW_IDA`.
- A 1 µs glitch filter runs on the ESP32-P4 and the ESP32-S31. The ESP32-S3 has none.

## Interface

- Events: `INIT`/`REQ` (inputs), `INITO` (output); `CNF` and `IND` go through the adapter `IN`
- Inputs: `QI` (BOOL), `PARAMS` (STRING), `Input` (`logiBUS_PI_S`, `I1`..`I8`), `ImpulseDelta` (DWORD), `TimeDelta` (DWORD, default 250), `TimeRateLimit` (DWORD, default 100)
- Outputs: `QO` (BOOL), `STATUS` (STRING)
- Plug adapter `IN` (`adapter::types::unidirectional::AD`): delivers `IND`/`CNF` and the value `D1`. `logiBUS_PI_SLOW_ID` is used internally.

Type comment: "Pulse input by GPIO interrupt (no PCNT). Low frequencies only". `ImpulseDelta`, `TimeDelta` and `TimeRateLimit` work as in [`logiBUS_PI_IDA`](logiBUS_PI_IDA.md): if `ImpulseDelta` = 0, `TimeDelta` must not be 0. `TimeDelta` = `16#FFFFFFFF` switches the cyclic report off, then only value changes are reported.

## Related exercise

- [Uebung_185](https://meisterschulen-am-ostbahnhof-munchen-docs.readthedocs.io/projects/4diac-exercises-docs/en/latest/Uebungen/test_B/Uebungen_doc/Uebung_185/): eight pulse counters, `I1`–`I4` with `logiBUS_PI_ID`, `I5`–`I8` with `logiBUS_PI_SLOW_ID`.
