# Isan Labor Search-Intent Index — Research Dashboard

**Nitisart Srijunpho** · Economic research and AI-assisted dashboard prototyping

**CV reference:** Experience → Bank of Thailand, Northeastern Region Office → Cooperative Education Student, Economic Research (Apr–Jul 2026)

[Comparison dashboard](https://reload0981-ops.github.io/isan-labor-interactive/) · [Long-horizon dashboard](https://reload0981-ops.github.io/isan-labor-interactive/long_horizon.html) · [Collection toolkit](https://github.com/reload0981-ops/google-trends-toolkit) · [Portfolio / CV guide](https://github.com/reload0981-ops)

## Purpose and my contribution

This dashboard supports exploration of the Isan labour search-intent research developed during my Bank of Thailand co-op. It lets readers compare research cases and national/regional views.

My contribution combines economic research, data validation, interpretation and interactive presentation, with AI coding assistance for implementation. This repository contains published research snapshots; the companion collection toolkit is part of the same research work.

## What to explore

| Page | Published snapshot | Use |
|---|---|---|
| [index.html](index.html) | 30 cases; January 2022–April 2026 common comparison window | Compare cases and national/regional scopes |
| [long_horizon.html](long_horizon.html) | Full horizon January 2004–May 2026, subject to scope coverage | Explore longer histories across TH and the Isan five-province regional scope |

The broader CV research covered 20 provinces. These public comparison views use a selected five-province regional scope.

## Data flow and repository boundary

```mermaid
flowchart LR
    A["Research data and analytical methods"] --> B["Published HTML snapshot"]
    B --> C["Plotly charts"]
    C --> D["Case and scope comparison"]
```

Data is embedded inside each HTML file. Plotly is loaded from a CDN. This repository serves the exported snapshots; it does not contain the complete upstream research collector or a command that regenerates every historical export.

The related [Google Trends Toolkit](https://github.com/reload0981-ops/google-trends-toolkit) documents collection and newer analytical processing. Its current outputs should not be assumed to be identical to these older snapshots.

## Data contract and quality

- Values represent search-interest indices, with the transformations stated by each view.
- Preserve the exported case IDs, date windows, scope labels and transformation metadata.
- Provincial history and composite support constrain geographic interpretation.
- A refresh must come from the upstream research export. Do not edit numerical observations directly in the HTML.
- When replacing an export, record its source period and method version together, then check the initial charts, case/scope controls and comparison statistics.
- Commit both the reviewed snapshot and its updated description so the published version is traceable.

## Run and publish

Open either HTML file in a browser with internet access for Plotly. No installation or build step is required.

GitHub Pages publishes the root of `main`. Before publishing, run `git diff --check` and check both pages. After publication, confirm both URLs load and that the comparison controls update their chart labels and statistics.

## Attribution

Research and dashboard contributor: **Nitisart Srijunpho**, Bank of Thailand, Northeastern Region Office co-op project (2026), with AI-assisted software development. Google Trends is the underlying source of search-interest observations.
