---
title: "Wikipedia Live Pulse: Real-Time Edit Analytics on GCP"
date: 2026-12-18
status: in-progress
summary: "A streaming data pipeline on Google Cloud that analyses every Wikipedia edit as it happens: bots vs humans, trending pages and unusual spikes, built with Pub/Sub, Cloud Run and BigQuery."
tags: [data-engineering, cloud, streaming, gcp]
stack: [Python, Google Cloud Pub/Sub, Cloud Run, BigQuery, SQL, PySpark, Dataproc Serverless, Streamlit, Docker]
github: https://github.com/Chandana18G/wiki-live-pulse
highlights: ["Kappa + Medallion on GCP", "Live + history dashboard", "Tests run on every push (CI)"]
featured: true
order: 1
# TODO: add dashboard screenshot and results after the 18 Dec 2026 presentation
---

## Problem

Wikipedia is edited around the clock, by people and by bots. The project asks how it is being
edited right now: how much of the work is done by bots, which pages are trending, and when edit
activity spikes. It is a two-person group project for the *Cloud Computing and Data
Architectures* course at SRH Hochschule Heidelberg; my part is ingestion, stream processing and
spike detection.

## Data

[Wikimedia EventStreams](https://wikitech.wikimedia.org/wiki/Event_Platform/EventStreams), the
public `recentchange` stream: one JSON event for every edit on every Wikimedia wiki, sent as
server-sent events. No API key is needed.

## Approach

- **Kappa architecture:** one stream path. A producer container reads the stream and publishes
  each edit to **Pub/Sub**, which keeps events for 7 days so they can be replayed.
- **Processor** on **Cloud Run** writes raw events (bronze) and cleaned, typed rows (silver) to
  **BigQuery**, and acknowledges messages only after they are saved, so nothing is lost.
- **Gold views** in SQL feed the dashboard: edits per minute, bot share, top pages, and a
  z-score spike detector that compares each minute with the previous hour.
- A **Streamlit dashboard** on Cloud Run shows the live view (edits per minute, bots vs
  humans, top pages, spikes) and a history view; it scales to zero when nobody is looking.
- A **PySpark batch job** on Dataproc Serverless builds hourly and per-wiki history tables from
  the stored data, so there is no cluster to keep running.
- Every component is a Docker container; each has its own service account with only the
  permissions it needs. User names never reach the analysis tables. GitHub Actions runs the
  tests on every push.

## Results

In progress, target date 18 December 2026. The producer, processor, dashboard, history job and
deployment scripts are built and tested locally; the next step is running the pipeline on Google
Cloud.

*A detailed write-up with results is coming soon.*
