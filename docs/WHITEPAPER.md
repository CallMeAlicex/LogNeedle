# LogNeedle: Architectural White Paper

**From Inception to Present — How LogNeedle Turns Chaotic Log Bundles into Evidence-Backed Timelines**

---

## Executive Summary

**LogNeedle** is a local-first Windows desktop application (Python 3.11+, PySide6, DuckDB) built to solve a common, high-stakes engineering problem: *reconstructing what actually happened before a crash, reboot, or outage from a messy bundle of heterogeneous logs.*

Instead of manually `grep`-ing across dozens of `.evtx` event logs, plain-text `.log` files, `.csv`, `.jsonl`, and `.out` dumps, LogNeedle ingests an entire folder or `.zip` archive into an embedded **DuckDB** event store, normalizes all timestamps to UTC, collapses noisy error storms, surfaces boot/shutdown markers and causal errors, and exports shareable, secret-redacted reports with exact file/line or EVTX record citations.

---

## 1. The Problem: Why LogNeedle Exists

Investigating a production incident or endpoint crash by hand fails for five predictable reasons:

1. **Format Fragmentation:** Windows Event Logs (`.evtx` binary XML), application `.log`/`.txt` files, structured `.jsonl`, and `.csv` exports all live in different tools with incompatible schemas.
2. **Timezone Drift:** Some logs emit UTC (`Z`), some emit offsets, and plain-text logs often omit timezones altogether—silently shifting events by hours when an engineer tries to correlate them by eye.
3. **Error Storms:** A single failing dependency can emit 10,000 identical stack traces in 60 seconds, burying the one root-cause error that triggered the cascade.
4. **Reboot Blindness:** Unexpected power loss or kernel panics (`Kernel-Power 41`, `BugCheck`, `EventLog 6008`) split context across reboots.
5. **Secret Leakage:** Sharing raw log snippets in tickets or post-mortems risks exposing JWTs, AWS keys, bearer tokens, private keys, or local usernames.

---

## 2. How We Got Here: Evolution from Inception to Present

LogNeedle's architecture evolved through targeted iterations driven by real-world failure modes, tracked in [`CHANGELOG.md`](../CHANGELOG.md) and the repository's commit history:

| Release | Date | Milestone | What Changed & Why |
| :--- | :--- | :--- | :--- |
| **Patch 1.0** *"Needle, Meet Haystack"* | Sep 22, 2026 | **Core Modular Launch** | Built the end-to-end pipeline (`ingest`, `parsers`, `store`, `analysis`, `export`, `ui`, `utils`). Chose **DuckDB** with 5,000-row batched inserts for fast analytical queries over large bundles, plus storm detection, boot/shutdown markers, and GitHub Actions CI. |
| **Patch 1.2** *"Nothing to See Here"* | Sep 25, 2026 | **Security & Cross-Platform CI** | Expanded `redact_secrets()` to mask JWTs, AWS access keys (`AKIA`/`ASIA`), PEM private keys, and Windows profile usernames (`C:\Users\<USER>\...`) while keeping file/line citations intact. Added Windows + Linux CI across Python 3.11 & 3.12. |
| **Patch 1.2.1** *"Housekeeping"* | Oct 3, 2026 | **Developer Ergonomics** | Added `.editorconfig`, standardized test execution via `pytest`, and documented the core problem statement in `README.md`. |
| **Patch 1.3** *"Outside UTC"* | Oct 5, 2026 | **Timezone Correctness & Multi-TZ CI** | Fixed a critical bug where zone-less timestamps were stored as UTC instead of local time—which misaligned mixed-format timelines on non-UTC machines. Hardened CI to run the full `pytest` suite in **UTC, New York (-4), Kolkata (+5:30), and Auckland (+13)**, catching a midnight-boundary date bug on its first run. |

---

## 3. How LogNeedle Works: Architectural Flows

### Flow 1: End-to-End Ingestion & Storage Pipeline

LogNeedle decouples file parsing from UI responsiveness and query execution. Files are streamed in batches so memory stays bounded even on large log bundles.

```mermaid
flowchart LR
    subgraph Input["1. Bundle Input"]
        A["Drag & Drop (.zip or Folder)"] --> B["IngestPipeline (src/ingest/loader.py)"]
    end

    subgraph Parse["2. Format-Aware Parsing"]
        B -->|".evtx"| C["EvtxParser (python-evtx XML)"]
        B -->|".log .txt .csv .jsonl .out"| D["TextLogParser (chardet + timestamp.py)"]
        D -->|"No leading timestamp"| E["Multi-line Stack Trace Merge"]
    end

    subgraph Store["3. Embedded Analytical Store"]
        C --> F["UTC Normalization"]
        E --> F
        F -->|"5,000-row batched insert (RLock)"| G["DuckDB EventStore (src/store/db.py)"]
    end
```

**Key Design Choices:**
* **Streaming & Resilience:** `TextLogParser` probes encoding with `chardet` and replaces unreadable bytes rather than crashing on corrupt logs. Lines without a leading timestamp are merged into the preceding event so multi-line stack traces stay intact.
* **Thread-Safe Batching:** `EventStore` buffers rows in memory and flushes every 5,000 events under a `threading.RLock`, allowing the background worker thread and PySide6 UI thread to coexist safely.

---

### Flow 2: Non-Blocking UI & Background Worker Execution

To keep the desktop interface responsive during multi-megabyte `.zip` extractions and DuckDB inserts, ingestion runs on a dedicated `QThread` worker with progress callbacks and cancellation support.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as MainWindow (PySide6)
    participant Worker as QThread Worker
    participant Ingest as IngestPipeline
    participant DB as DuckDB EventStore

    User->>UI: Drop log bundle (.zip / folder)
    UI->>Worker: Start background ingest
    Worker->>Ingest: ingest(path)
    loop For each discovered log file
        Ingest->>UI: progress_cb(file, done, total)
        Ingest->>DB: insert_event(...) [batched 5,000 rows]
        Note over Ingest,UI: Checks cancel_flag() between files
    end
    Ingest->>DB: flush()
    Worker-->>UI: Ingest complete
    UI->>DB: Query timeline & run Analyzer
    UI-->>User: Render findings, filters, and export options
```

---

### Flow 3: Analysis ("Needle") & Redacted Export Engine

Once events are normalized in DuckDB, the **Analyzer** (`src/analysis/analyzer.py`) works backwards from `end_of_logs()` across user-selected windows (`1m` to `1w`) to surface high-signal findings with verifiable citations.

```mermaid
flowchart TD
    DB["DuckDB events Table (UTC-normalized)"] --> Win["Time-Window Slice (1m / 5m / 10m / 15m / 1h / 1d / 1w)"]

    Win --> Storm["Storm Detection (>= 50 identical messages in window)"]
    Win --> LastErr["Last Unique Error Signatures"]
    Win --> Boot["Boot / Shutdown Markers (Kernel-Power 41, 6005/6006/6008, BugCheck)"]

    Storm --> Report["Report + Citations (file:line or EVTX Record# & EventID)"]
    LastErr --> Report
    Boot --> Report

    Report --> Export["ReportExporter (src/export/exporter.py)"]
    Export -->|"Optional Toggle"| Redact["redact_secrets() (JWT, AWS, PEM, Bearer, GUID, Email, User)"]
    Redact --> Out["Markdown / Dark HTML / Plain Text"]
    Export -->|"Unredacted"| Out
```

**Why Evidence Citations Matter:**
Every bullet in a LogNeedle report is backed by a `Citation` dataclass pointing to the exact `source_file` and line range (`L120–L134`) or EVTX `Record#` and `EventID`. Even when `redact_secrets()` masks sensitive tokens and usernames, file paths and line numbers are preserved so engineers can verify findings directly.

---

## 4. Engineering Highlights

* **Local-First, Zero-Infrastructure:** Runs as a standalone Windows `.exe` (packaged via PyInstaller using `logneedle.spec`) with no external database or cloud dependency—critical for air-gapped or sensitive incident-response environments.
* **DST-Aware Timezone Normalization:** Zone-less timestamps are interpreted in the local timezone (DST-aware) and converted to UTC, verified by CI across four global timezones (`UTC`, `America/New_York`, `Asia/Kolkata`, `Pacific/Auckland`).
* **Evidence-Preserving Redaction:** Regex battery in `src/utils/redact.py` strips credentials (PEM keys, JWTs, AWS keys, Bearer tokens, API keys, GUIDs, emails, and Windows profile usernames) before reports leave the machine.
* **Modular, Testable Codebase:** Clean separation between `ingest`, `parsers`, `store`, `analysis`, `export`, `utils`, and `ui`, backed by `pytest` unit and regression suites.
