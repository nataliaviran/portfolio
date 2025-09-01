# Non‑Functional API Testing with JMeter (DummyJSON)

This repository contains a ready-to-run JMeter test plan for performance testing using the public DummyJSON API. It simulates baseline vs delayed responses and asserts an SLA.

## What’s inside
- **test-plan.jmx** – JMeter test plan:
  - Thread Group: 50 users, 30s ramp-up, 120s duration
  - Scenario A: `GET /products?limit=10&delay=0` (baseline)
  - Scenario B: `GET /products?limit=10&delay=1000` (artificial 1s latency) + **Duration Assertion 1000ms**
  - Summary Report writes CSV to `results/summary.csv`
- **results/** – directory for outputs (CSV, HTML report)

## How to run (GUI)
1. Open Apache JMeter (5.6+).
2. `File` → `Open…` → select **test-plan.jmx**.
3. Click the green ▶️ **Start** button.
4. After the run, open **Summary Report** to view metrics or check `results/summary.csv`.

## How to run (non-GUI / CI)
```bash
jmeter -n -t test-plan.jmx -l results/summary.csv -e -o results/report
```
- `-n` non-GUI
- `-t` test plan path
- `-l` results JTL/CSV
- `-e -o` generate HTML dashboard to `results/report`

## SLA
- Duration Assertion set to **1000 ms** on the delayed scenario.
- Failures indicate the response exceeded the SLA.

## Notes
- Endpoint: `https://dummyjson.com/products` supports `limit` and `delay` query params.
- Feel free to adjust threads, ramp-up, and duration for your target profile.
