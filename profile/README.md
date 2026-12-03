<!--
  FuseLith organization profile
  https://github.com/FuseLith
-->

<p align="center">
  <img src="./assets/banner.png" alt="Fuselith" width="960" />
</p>

<p align="center">
  <strong>Less compute. More throughput.</strong>
</p>

<p align="center">
  A native execution engine that cuts wasted work in data pipelines<br/>
  before unnecessary bytes are decoded, copied, or delivered.
</p>

<p align="center">
  <a href="https://fuselith.com"><img src="https://img.shields.io/badge/Website-fuselith.com-00d994?style=for-the-badge&labelColor=080f1d" alt="Website" /></a>
  <a href="https://fuselith.com/docs"><img src="https://img.shields.io/badge/Docs-Read-64748b?style=for-the-badge&labelColor=080f1d" alt="Docs" /></a>
  <a href="https://x.com/fuselith"><img src="https://img.shields.io/badge/X-@fuselith-1d9bf0?style=for-the-badge&labelColor=080f1d" alt="X" /></a>
  <a href="https://fuselith.com/#waitlist"><img src="https://img.shields.io/badge/Early%20access-Waitlist-00d994?style=for-the-badge&labelColor=080f1d" alt="Waitlist" /></a>
</p>

---

### What we're building

Fuselith sits under pipeline systems as an execution core — not another fleet of agents on top. The design target is filter-heavy paths where decode, allocation, and memory traffic should stay proportional to what actually survives the mask.

| Principle | Intent |
| --- | --- |
| **Predicate pushdown** | Reject rows before wide decoding begins |
| **Operation fusion** | Collapse chained predicates into one pass |
| **Native SIMD** | Handwritten kernels for ARM64 NEON and AMD64 AVX2 / AVX-512 |
| **Late materialization** | Assemble output only for survivors |

> **Honest status:** Fuselith Core is in active development and is **not GA**. We publish numbers only after they are verified.

---

### Product map

| Surface | Role | Status |
| --- | --- | --- |
| **Core** | Open-source native predicate engine | In development |
| **SDK** | Embed the engine in your apps | Planned |
| **CLI** | Local and scripted jobs | Planned |
| **Gateway** | Pipeline runtime on the engine | Planned |
| **Enterprise** | Self-hosted packaging & support | Planned |
| **Cloud** | Managed service | Planned |
| **Platform** | Website, docs, auth, orgs | Live on [fuselith.com](https://fuselith.com) |

---

### Focus workloads

- **Telemetry pipelines** — high-cardinality logs/metrics where most fields die after a status or service filter
- **High-throughput events** — routing and drop decisions before payload materialization
- **Filter-heavy ETL** — scans that emit far less than they read

---

### Links

- Website → [fuselith.com](https://fuselith.com)
- Technology → [fuselith.com/technology](https://fuselith.com/technology)
- Products → [fuselith.com/products](https://fuselith.com/products)
- Early access → [Join the waitlist](https://fuselith.com/#waitlist)

<p align="center">
  <sub>© Fuselith · Built for people who care about instruction selection, cache lines, and correctness under load.</sub>
</p>
