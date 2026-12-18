# Neumann KH SSC Reference

This wiki describes the **Sennheiser Sound Control protocol (SSC)** and the behaviour of Neumann KH DSP loudspeakers as measured on real hardware. It applies to every SSC client, not only to this repository's app: [Neumann Control](https://github.com/Varitras/Neumann-Control) (Windows and Linux app) and [Neumann Connect](https://github.com/Varitras/neumann-connect) (Home Assistant integration) both build on it. How each client uses the protocol is described in its own README and, for the integration, in the [Neumann Connect wiki](https://github.com/Varitras/neumann-connect/wiki).

## Source legend

Every factual statement carries one of these source marks.

| Mark | Meaning |
|---|---|
| **[measured]** | Read-only probe or write test on the project's own hardware (see table below). This includes the devices' own self-description: every leaf their `osc/schema` lists was read, and its type and range taken from their `osc/limits` |
| **[in use]** | Written in normal operation by Neumann Control or Neumann Connect without a separate, recorded write test |
| **[khtool]** | khtool, an independent SSC tool, cited only where it is still the only source of a statement. Qualified as **[khtool] (schema dump)** = the schema khtool read from the two tested devices; **[khtool] (source code / issue tracker)** = khtool's repository |
| **[manual]** | Neumann documentation |
| **[Sennheiser]** | Sennheiser's SSC v1 developer guide (for the EW-DX product line), cited only for general protocol rules. Where it and the Neumann devices disagree, the measurement wins and both are named |

Anything without one of these marks is either left out or labelled *not tested on hardware*.

## Protocol at a glance

| Fact | Source |
|---|---|
| JSON messages over TCP, port 45, one object per line | [measured] |
| Devices are IPv6-only; link-local addresses (`fe80::/10`) need a scope ID | [measured] |
| Discovered via mDNS service `_ssc._tcp.local.` | [measured] |
| Every typed leaf the device's own schema lists answers a get: 52 on the KH 120 II, 131 on the KH 750 (plus 12 untyped `osc/*` protocol nodes) | [measured] |
| A container query (e.g. `{"device":null}`) is answered with 404, not dumped | [measured] |
| A bundled message (several leaves, gets and sets mixed) is answered partially: working leaves are answered or applied, the rest come back as errors in the same line | [measured] |
| A request of 29 JSON tokens (objects, arrays, keys, values, `null` and the `osc/xid` included) is taken; one of 31 or more is refused with 413 `request too long` (both models). 30 tokens were not tested | [measured] |
| Error codes sit nested inside the request's address tree under `osc/error`, not flat | [measured] |
| `osc/schema` and `osc/limits` (introspection) work on both tested firmware versions; the `writeable` flag in `osc/limits` is unreliable | [measured] |
| Address patterns (`*`, `?`), `osc/xid`, `osc/ping`, `osc/version` and subscriptions work | [measured] |
| No authentication: anyone on the network segment can read and change every setting | [measured] |

Details: [[SSC-Protocol]].

## Hardware and firmware measured

| Model | Reports itself as (`device/identity/product`) | Firmware measured | Status |
|---|---|---|---|
| KH 120 II | `KH 120 II` | `1_7_3` | Tested [measured] |
| KH 750 DSP | `KH 750` (without "DSP") | `2_1_2` | Tested [measured] |

Only these two models are tested, two units of each. KH 80 DSP, KH 150 and the AES67 variants (KH 120 II AES67, KH 150 AES67) are **not tested on hardware**.

Firmware versions are reported with underscores (`major_minor_patch`) [measured].

**KH 750 firmware 1.2.x:** khtool's source puts output level/mute under `audio/out5` instead of `audio/out` and names 1.2.4 explicitly [khtool] (source code); not tested on hardware. Firmware `2_1_2` uses `audio/out`; `audio/out5` answers 404 there [measured].

## Pages

| Page | Content |
|---|---|
| [[SSC-Protocol]] | Wire format, requests and replies, error format and codes, introspection, patterns and subscriptions, timing, connections |
| [[SSC-Paths]] | Path reference per model: type, range, unit, readable/writable |
| [[Identity-and-Discovery]] | Identity paths, mDNS records, IPv6 addressing |
| [[Device-Behaviour]] | Standby, KH 750 signal path, control mode, settings persistence, factory reset, timing |
| [[EQ]] | EQ containers and leaves, what gain and boost do, filter shapes, KH 750 outputs and crossover |
| [[Limits-and-Untested]] | Protocol limits, the unreliable `writeable` flag, everything not verified on hardware |

See also: [[SSC-Protocol]] · [[SSC-Paths]] · [[Limits-and-Untested]]
