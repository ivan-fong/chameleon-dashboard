# Chameleon Telemetry & Diagnostics Dashboard

A local-first, low-overhead edge observability stack engineered to parse, centralize, and visualize real-time diagnostic logs from a Chameleon cryo-electron microscopy (cryoEM) sample preparation instrument.

This repository demonstrates how to capture unstructured physical hardware logs at the edge, map them alongside structured runtime database to create a dashboard provides critical instrument telemetry and operational information at a glance.

![Chameleon Dashboard Preview](assets/User_Interface.jpg)

## 🚀 Key Features

* Local-First & Air-Gapped Architecture: Built to run entirely on local networks. Guarantees absolute data privacy, preventing proprietary instrument metadata or structural biology protocols from leaking to public cloud APIs.

* Modern Telemetry Stack: Leverages Vector for efficient log routing and VictoriaLogs for resource-conscious, high-performance log storage, replacing heavy and resource-intensive ELK stacks.

* Multi-Model Data Correlation: Integrates unstructured application log data streams with localized relational databases (SQLite) to map physical hardware variables alongside operational metrics.

* Proactive Structural Diagnostics: Features automated dashboards targeting physical hardware performance indicators, including vacuum stability, physical plunger mechanics, and electronic bus communication tracking.

## 🛠️ System Architecture

* The pipeline ingests raw telemetry files exposed by the instrument filesystem and normalizes them into structured dashboards.

```
[Chameleon Instrument Logs] 
         │
         ▼ (Local Bind Mount / NAS Storage)
   [Vector Agent] ──(Transforms & Filters)──► [VictoriaLogs Engine]
                                                     │
                                                     ▼
                                              [Grafana UI Panels]
                                                     ▲
                                                     │ (Correlates Assets)
                                              [SQLite Database]
```

## 📥 Ingested Data Streams

Unstructured Log Text: Monitored continuously by Vector to trap hardware execution events, timeouts, and low-level physical errors.

Relational Run Logs (chameleon.db): An isolated SQLite instance containing structural metadata regarding grid preparation sequences.

## 📤 Output Analytics & Monitoring

The centralized Grafana dashboard provide operational KPIs critical for both lab managers and service engineers:

* Physical Diagnostics: Quantifies system utilization via Total Glow Discharge Time, Glow Discharge Cycles, total Grids Plunged.

* Batch Analytics: Tracks instrument usage trends, parsing sample runs into Accept vs. Reject thresholds.

* Real-Time Fault Isolation: Isolates critical component drops, specifically surface-mounting hardware errors, dropouts in the I/O circuit board registers, or physical strike failures.

## 🔌 Core Services Configuration

The system is containerized into a single, cohesive topology utilizing explicit UID/GID boundary isolation (1000:1000) to guarantee directory permission compliance across shared storage boundaries:

* Vector (timberio/vector): Configured with dedicated, read-only volumes targeting raw instrument logs to act as a non-intrusive edge harvester.

* VictoriaLogs (victoria-logs): Configured with a default 1y data retention window to support long-term instrument longitudinal analysis.

* Grafana (grafana/grafana): Pre-loaded with dedicated plugins (victoriametrics-logs-datasource, infinity-datasource, and sqlite-datasource) to natively blend multi-model data streams without external processing layers.

## 🏃 Deployment & Running the Stack
Prerequisites

* Docker and the Docker Compose plugin installed on the host machine or home lab environment.

* Access to the raw instrumentation log output folder (network mount or local directory).

### 📋 Step 1: Clone and Configure Environment

Ensure your configurations point to the correct file paths. Review the directory mount blocks in your docker-compose.yml to match your local host paths:

```
volumes:
  - /your/local/path/to/raw_logs:/chameleon_logs:ro
  - /your/local/path/to/victorialogs_data:/victoria-logs-data
  - /your/local/path/to/chameleon.db:/chameleon_db/chameleon_PP4.db
```

### 🏃 Step 2: Spin Up the Stack

Execute the standard compose command from the root folder containing your configuration assets:

```
docker compose up -d
```

### 📊 Step 3: Accessing the Dashboards

Once the health checks pass, open your web browser to interact with the endpoints:

    Grafana Unified Dashboard: http://localhost:3000 (Anonymous Admin access enabled)

    VictoriaLogs Web Query UI (VMUI): http://localhost:9428/select/vmui/