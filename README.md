> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

# Multisource HL Copy

**A multi-source copy-trading execution engine for Hyperliquid**

Event-driven · Rust real-time execution · Multi-target following · Risk and runtime observability

[![公开文件检查状态](https://img.shields.io/github/actions/workflow/status/yutianjiang39/Multisource_HL_Copy/public-check.yml?style=flat-square&label=checks&labelColor=161B22)](https://github.com/yutianjiang39/Multisource_HL_Copy/actions/workflows/public-check.yml)
[![Star 数](https://img.shields.io/github/stars/yutianjiang39/Multisource_HL_Copy?style=flat-square&color=3FB8AF&labelColor=161B22)](https://github.com/yutianjiang39/Multisource_HL_Copy/stargazers)
[![最新展示版本](https://img.shields.io/github/v/tag/yutianjiang39/Multisource_HL_Copy?style=flat-square&label=showcase&color=3FB8AF&labelColor=161B22)](RELEASES.md)
![Rust](https://img.shields.io/badge/Rust-161B22?style=flat-square&logo=rust&logoColor=DEA584)
![Python](https://img.shields.io/badge/Python-161B22?style=flat-square&logo=python&logoColor=3776AB)

One execution account follows multiple sources, covering order following, position changes, risk intervention, and runtime reporting. The project organizes execution capabilities around low local processing overhead, burst-signal handling, and multi-source operation.

![Performance summary: 23 ms local submission p99, 150 signals per second pulse test, 8 configurable targets. Evidence scope is labeled separately for each figure.](assets/performance.svg)

## Performance Snapshot

| Advantage | Recorded result | Scope |
| --- | --- | --- |
| **Low local submission latency** | **p99 23 ms · p50 14 ms** | 1,765 mainnet order samples, from signal receipt to recorded submission time |
| **Burst-signal handling** | **150 signals/sec combined across two sources** | 3 segments × 5 seconds per round; all 10 rounds of simulated acceptance passed |
| **Multi-target configuration** | **Up to 8 targets** | Total after deduplication in configuration, including the primary target; not a claim of full-load capacity |
| **Multi-source validation** | **3-target live · 5-target drill** | Approximately 144h mainnet operation and approximately 144h real-data drill, respectively |
| **End-to-end mainnet observations** | **Order 0.51 sec · Cancel 0.47 sec** | Median for small scripted-source tests; 73 / 69 samples respectively |


| Scenario |  p50 / p90 |
| --- | ---: |
| Single order placement  | **429 / 552 ms** |
| 50-order batch placement  | **469 / 588 ms** |
| Fastest order  | **355 ms** |

These are sanitized summaries of project records from November 2026, not fabricated showcase numbers. Different tests correspond to different versions, loads, and time boundaries; 23 ms does not include exchange confirmation, and 150/s is a short-pulse input rate. For full conditions, statistical scope, and untested items, see [Performance and Scale](docs/performance.md).

## System Capabilities

| Capability | Value to users |
| --- | --- |
| **Multi-source following** | Organize multiple sources within the same execution account while preserving source context and result explanations |
| **Order lifecycle** | Cover order mirroring, order changes, cancellation, and corresponding execution states |
| **Fills and position changes** | Taker opening, follow-on reductions, and remaining-position handling form a complete following chain |
| **Runtime control** | Organize the operating experience around startup, shutdown, configuration changes, and source adjustments |
| **Risk intervention** | Provide risk assessment, pause or stop, cancellation, and close-position capabilities, while retaining outcomes and pending states |
| **Reporting and tracking** | Use event alerts, periodic reports, and runtime records to help users understand execution results |

For functional details, see [Features](docs/features.md). Capability descriptions do not constitute a guarantee of fills, recovery, or loss control in all scenarios.

## Engineering Strengths

**Rust handles real-time execution, while Python handles control and reporting.** The execution path is event-driven; the low-latency path is separated from operations and reporting logic, with clear boundaries.

**Performance is expressed using percentiles and load conditions.** Local submission, simulated pulses, and mainnet end-to-end metrics are presented separately, and each figure is labeled with its scope rather than summarized by a single peak.

**Multi-source capability is supported by layered evidence.** Configuration limits, real-data drills, mainnet operation, and simulated stress tests each define their applicable scope, so scaling capability is documented rather than asserted broadly.

**The full operational loop is covered.** The system goes beyond sending order requests to include state observation, risk intervention, runtime control, and report tracking.


> This is a public showcase repository. The production trading implementation remains private; the package contains no account access, signing, or trading runtime.

## Reading Guide

| What you want to know | Start here |
| --- | --- |
| Actual recorded latency, load, and target scale | [Performance and Scale](docs/performance.md)|
| What capabilities the system provides | [Features](docs/features.md)|
| More questions | [FAQ](docs/faq.md), [Release Notes](RELEASES.md) |



The tooling only handles public files and does not connect to trading accounts. For maintenance rules, see [Maintaining the Public Edition

---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
