# EQ

The speakers have parametric EQs organised in **containers**. Each container holds a fixed number of **bands**, and each parameter is stored as one array with one entry per band.

Source mark **[measured]**: see the legend on [[Home]]. Tested hardware: KH 120 II firmware `1_7_3`, KH 750 DSP firmware `2_1_2`, two units of each. Ranges, units and filter types on this page are what the speakers report about themselves via `osc/limits`; value types and array lengths come from reading every leaf.

## Structure

A container lives under an output path, e.g. `audio/out/eq2`. Below it there are six leaves. Each leaf is an array with one entry per band.

| Leaf | Value type | Range / options | Source |
|---|---|---|---|
| `enabled` | Boolean | – | [measured] |
| `gain` | float, dB | -99 … 24 | [measured] |
| `boost` | float, dB | -99 … 24 | [measured] |
| `frequency` | float, Hz | 10 … 24000 | [measured] |
| `q` | float | 0.1 … 16 | [measured] |
| `type` | string | `PARAMETRIC`, `LOSHELF`, `HISHELF`, `LOWPASS`, `HIGHPASS`, `BANDPASS`, `NOTCH`, `ALLPASS`, `HI6DB`, `LO6DB`, `INVERSION` | [measured] |

- All six leaves exist as per-band arrays in every EQ container of both models, with the types above [measured].
- Both models report the same ranges and filter types for every EQ container, including the KH 750 crossover. Each limit carries `count` (the number of bands) and `subscr: true`, but no `writeable` key [measured].
- Every value read was inside the reported range [measured].
- `bypass` and `order` do not exist: `audio/out/eq2/bypass` and `audio/out/eq2/order` answer 404 `address not found` on both models [measured].
- All six leaves of `audio/out/eq2` accept a set on both models: the test wrote back each leaf's current value, and the device echoed it [measured].

## Writing one band

An array of the container's full length with `null` in every place but one changes **only that band**; the other bands keep their values. A shorter array answers 406 `not acceptable` and changes nothing [measured]. Tested on 2026-10-19 with `gain` on one band of every container of both models (KH 120 II `eq2`, `eq3`; KH 750 `eq2`, `eq3`, `eq1/in1`, `eq1/in2` on `out`, `out1` and `out2`): written, read back, other bands untouched, restored [measured].

```text
-> {"audio":{"out":{"eq2":{"gain":[null,null,null,null,null,null,null,null,null,3.0]}}}}
<- {"audio":{"out":{"eq2":{"gain":[0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,0.0,3.0]}}}}
```

Writing one band this way cannot overwrite a change another client made to a different band in the meantime. Asking for a container instead of a leaf does not return its leaves: `{"audio":{"out":{"eq2":null}}}` answers 404 at the container, on both models [measured]. Error format: [[SSC-Protocol]].

## What gain and boost do

Measured on a KH 750 with a 50 Hz sine at input B and the Sub output meter, which sits after the EQ [measured]:

| Band on `audio/out/eq2` | gain +6 | boost +6 | both +6 |
|---|---|---|---|
| PARAMETRIC 50 Hz, Q 1 (on the tone) | +6.0 dB | +6.0 dB | +12.1 dB |
| PARAMETRIC 500 Hz, Q 4 (far from the tone) | +6.1 dB | 0.0 dB | – |

- `gain` lifts or lowers **every frequency** while the band is on, also for the pass types: a low pass at 200 Hz with gain +6 raised the 50 Hz tone in its pass band by 5.4 dB [measured].
- `boost` is the **height of the filter** (peak or shelf) around the band frequency [measured].
- At the band frequency both add up. Setting `gain` and `boost` to 0 makes a band flat [measured].

## Filter shapes

Of 21 cases on the KH 750 (same setup), 20 were within about 0.8 dB of the analog RBJ cookbook prototypes with `gain` flat and `boost` as the height: `PARAMETRIC`, `LOSHELF`, `HISHELF`, `LOWPASS` and `HIGHPASS` (2nd order with Q), `NOTCH` beside the tone, `HI6DB` and `LO6DB` (1st order); `ALLPASS` and `INVERSION` changed the level by at most 0.5 dB. The notch on the tone reached the floor of the measurement (see below) [measured].

- `BANDPASS` is the constant-skirt form `s / (s² + s/Q + 1)`: its centre is +20·log10(Q) dB (Q 2: +6.0 dB measured) [measured].
- A peak beside the tone read 0.7–0.8 dB below the prototype, so the device's Q may be defined slightly narrower [measured].
- A notch on the tone read −68 dB, the floor of the measurement [measured].

## Clicks

By ear on the KH 750 (50 Hz sine, low level) [measured]:

- No click when switching a band on or off, for `gain` or `boost` steps of 0.5 and 3 dB, a frequency step 50 → 60 Hz or Q 1 → 2.
- A slight click for a type change `PARAMETRIC` → `LOSHELF`.
- `audio/out/mute` on clicked slightly to clearly, mute off clearly to loudly: muting around EQ changes would add clicks, not remove them.
- Writing several leaves one after another can pass through large level jumps (for example a high pass still at its old frequency) and click loudly.

## Layout per model

### KH 120 II

| Container | Bands | Source |
|---|---|---|
| `audio/out/eq2` | 10 | [measured] |
| `audio/out/eq3` | 20 | [measured] |

The KH 120 II has no `eq1`: `audio/out/eq1/enabled` is rejected, and the device's schema lists only `eq2` and `eq3` [measured].

### KH 750 DSP (reports itself as `KH 750`), firmware `2_1_2`

| Output | Drives | Container | Bands | Source |
|---|---|---|---|---|
| `out` | the KH 750's own woofer | `audio/out/eq1/in1`, `audio/out/eq1/in2` (crossover) | 2 each | [measured] |
| `out` | the KH 750's own woofer | `audio/out/eq2`, `audio/out/eq3` | 10 each | [measured] |
| `out1` | output socket A | `audio/out1/eq1/in1`, `audio/out1/eq1/in2` (crossover) | 2 each | [measured] |
| `out1` | output socket A | `audio/out1/eq2`, `audio/out1/eq3` | 10 each | [measured] |
| `out2` | output socket B | `audio/out2/eq1/in1`, `audio/out2/eq1/in2` (crossover) | 2 each | [measured] |
| `out2` | output socket B | `audio/out2/eq2`, `audio/out2/eq3` | 10 each | [measured] |

- Both KH 750 units gave the same results [measured].
- **What the outputs drive** [measured]: `audio/out` is the KH 750's own woofer, not the sum of all outputs: a flat +6 dB (`gain`) on a band of `out/eq2` moved the Sub output meter by +6.1 dB and the meters A and B by 0.2–0.3 dB. `out1` is output socket A and `out2` socket B: +3 dB on `out1/eq2` moved meter A by +3.1 dB, on `out2/eq2` meter B by +3.1 dB, the other meters by at most 0.1 dB.
- **`eq1` is the crossover, one level deeper.** `eq1` has no leaves of its own: `audio/out/eq1/enabled` answers 404 [measured]. Its leaves sit under `eq1/in1` and `eq1/in2`, 2 bands each, all six leaves [measured].
- `eq1/in1` acts on **input A**, `eq1/in2` on **input B**: +6 dB gain on an `in2` band moved a tone on input B by +5.7 dB, on `in1` by +0.5 dB [measured].
- Crossover settings read on both units (every band of `in1` and `in2` identical):

  | Output | `type` | `frequency` | `q` | `enabled` | `gain`, `boost` | Source |
  |---|---|---|---|---|---|---|
  | `out` | `LOWPASS` | 80 Hz | 0.7 | true | 0 | [measured] |
  | `out1`, `out2` | `HIGHPASS` | 80 Hz | 0.7 | true | 0 | [measured] |

  Derived from these settings, not measured as a curve: two second-order bands with Q 0.7 in a row make a 4th-order (24 dB per octave) crossover at 80 Hz, −6 dB at the crossover frequency. When a receiver's bass management already filters the subwoofer feed, the KH 750's low pass comes on top of it.
- The crossover is write-tested (one band, restored; see [Writing one band](#writing-one-band)) [measured].
- KH 80 DSP, KH 150 and other KH 750 firmware versions: not tested on hardware.

See also: [[SSC-Paths]] · [[Device-Behaviour]] · [[Limits-and-Untested]]
