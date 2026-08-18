# CognoDB Cloud Benchmarking — Wexa AI Assignment 1

This repository is a **reproducible benchmark harness** for comparing CognoDB Cloud with four other graph databases.

> Important: benchmark numbers are **not fabricated**. This repository contains the benchmark code, dataset preparation, methodology, and results schema. Real result values are produced only after the databases are provisioned and the benchmark is executed.

## Databases

The default comparison set is:

1. CognoDB Cloud
2. Neo4j AuraDB / Neo4j
3. Memgraph
4. FalkorDB
5. ArangoDB

The harness uses a database adapter per platform because query syntax and client protocols differ. The workloads are logically equivalent rather than copied strings.

## Dataset

The default source is the public SNAP Epinions social network. SNAP reports 75,879 nodes and 508,837 directed trust edges. The benchmark uses a deterministic sample of **100,000 relationships** so the dataset remains small enough for entry/free-tier evaluation. The source and statistics are documented by SNAP.

Source: https://snap.stanford.edu/data/soc-Epinions1.html

Run:

```bash
python -m scripts.download_dataset
python -m scripts.prepare_dataset --edges 100000
```

The generated files are intentionally not committed to Git because they are derived from a public source.

## Fairness methodology

The assignment requires:

- identical logical dataset on every platform
- same client machine and region
- equivalent resource limits
- warm-up before measurement
- >=100 iterations per read workload after warm-up
- p50 and p95, not only averages
- automated loading and workload execution
- honest reporting of throttling, network variance, query-language differences, timeouts and failed runs

For self-hosted databases, the supplied Docker Compose file applies the benchmark target of approximately **0.5 CPU / 256 MB RAM / 1 GB storage** where the database image can operate under those limits.

For managed services, the actual advertised tier limits are recorded in `config/platforms.yaml`; managed-service resource limits cannot be forcibly changed by this repository and therefore must be reported as a fairness caveat if they differ.

## Metrics

### Data loading
- nodes/second
- relationships/second
- total wall-clock load time

### Traversals
- 1-hop p50/p95
- 2-hop p50/p95
- 3-hop p50/p95

### Lookups
- point lookup p50/p95
- indexed/filtered lookup p50/p95
- indexed properties documented per platform

### Aggregation
- count/group-by style query p50/p95

### Mixed workload
- sustained queries/second
- stated client concurrency
- read/write mix

### Footprint
- stored data size / memory / instance specifications where observable
- otherwise `not observable`

## Repository structure

```text
.
├── benchmark/
│   ├── adapters.py
│   ├── config.py
│   ├── harness.py
│   ├── metrics.py
│   └── workloads.py
├── config/
│   └── platforms.yaml
├── data/
├── docs/
│   └── methodology.md
├── results/
│   └── results.csv
├── scripts/
│   ├── download_dataset.py
│   ├── prepare_dataset.py
│   └── run_benchmark.py
├── docker-compose.yml
├── requirements.txt
└── .env.example
```

## Setup

Python 3.11+ is recommended.

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
copy .env.example .env   # Windows
# cp .env.example .env   # macOS/Linux
```

Never commit `.env`.

## Environment variables

Set only the variables for databases you actually test.

```env
COGNODB_URI=bolt+s://YOUR-INSTANCE.databases.cognodb.cloud
COGNODB_USERNAME=cognodb
COGNODB_PASSWORD=YOUR_PASSWORD

NEO4J_URI=neo4j+s://YOUR-INSTANCE.databases.neo4j.io
NEO4J_USERNAME=neo4j
NEO4J_PASSWORD=YOUR_PASSWORD

MEMGRAPH_URI=bolt+s://YOUR-INSTANCE
MEMGRAPH_USERNAME=
MEMGRAPH_PASSWORD=

FALKORDB_HOST=YOUR-HOST
FALKORDB_PORT=6379
FALKORDB_USERNAME=default
FALKORDB_PASSWORD=

ARANGO_URL=http://localhost:8529
ARANGO_USERNAME=root
ARANGO_PASSWORD=change-me
ARANGO_DB=benchmark
```

## One-command benchmark

After the five systems are reachable:

```bash
python -m scripts.download_dataset
python -m scripts.prepare_dataset --edges 100000
python -m scripts.run_benchmark
```

The runner performs:

1. connectivity check
2. schema/index setup
3. dataset load
4. warm-up
5. 100 iterations per read workload
6. mixed workload at concurrency 1, 10 and 40
7. results export to `results/results.csv`
8. machine-readable JSON in `results/raw.json`

Use `--platforms` to run a subset:

```bash
python -m scripts.run_benchmark --platforms cognodb neo4j
```

## Results

`results/results.csv` starts with an explicit `NOT_RUN` status. Replace it with measured values by running the harness.

Do **not** enter estimated or invented numbers.

## Analysis template

The final README should contain:

- full results matrix for all five databases
- environment/instance specifications
- exact dataset size
- warm-up and iteration counts
- concurrency results
- charts
- variance / p50 / p95 discussion
- fairness analysis
- platform-specific caveats
- root-cause hypotheses only where supported by observations

## Submission

The assignment asks for a public GitHub repository URL and submission to `hr@wexa.ai` with subject:

`CognoDB Assignment 1 – <Your Name>`

The repository must not contain passwords or connection URIs. The assignment explicitly permits AI coding assistants, but the candidate must be able to explain and defend the implementation.

## Sources

- Wexa AI assignment: provided in the candidate materials.
- SNAP Epinions dataset: https://snap.stanford.edu/data/soc-Epinions1.html
- Neo4j Aura pricing/free-tier information: https://neo4j.com/pricing/
- FalkorDB Free Tier: https://docs.falkordb.com/cloud/free-tier/
- Memgraph Cloud information: https://memgraph.com/download


## Important before submission

The code can prepare and execute the benchmark, but the **final submission still requires real runs** against all five systems. The assignment evaluates methodology and honesty, so do not submit placeholder values as if they were measurements.

After the run:

```bash
python -m scripts.make_charts
```

Then fill `docs/final-report-template.md` with the generated measurements and observations.
