---
title: "Wikipedia Live Pulse: Real-Time Edit Analytics on GCP"
date: 2026-12-23
status: completed
summary: "A streaming data pipeline on Google Cloud that analyses every Wikipedia edit as it happens: bots vs humans, trending pages and unusual spikes, built with Pub/Sub, Cloud Run and BigQuery."
tags: [data-engineering, cloud, streaming, gcp]
stack: [Python, Google Cloud Pub/Sub, Cloud Run, BigQuery, SQL, PySpark, Dataproc Serverless, Streamlit, Docker]
github: https://github.com/Chandana18G/wiki-live-pulse
image: /images/projects/wiki-live-pulse/dashboard.webp
imageAlt: "The Wikipedia Live Pulse dashboard on 8 December 2026: 1,242 edits in the last minute, 18.3 edits per second, 52.6% bot share and 8 spikes in 24 hours. A line chart shows bot and human edits per minute over the last hour, with a red dashed line marking one spike."
highlights: ["Kappa + Medallion on GCP", "Dead-letter topic + replay", "Live + history dashboard"]
featured: true
order: 1
---

## Problem

Wikipedia is edited around the clock, by people and by bots. The project asks how it is being
edited right now: how much of the work is done by bots, which pages are trending, and when edit
activity spikes. It is a course project for *Cloud Computing and Data Architectures* at SRH University of Applied
Sciences; I built the whole pipeline: ingestion, stream processing, reliability, spike
detection, the gold views and dashboard, deployment and IAM, the history job, tests and the
evaluation. The project was done in a team of two with Dinesh Swaminathan, who wrote security and
the advantages and disadvantages of the design; the team report is in the repository.

## Data

[Wikimedia EventStreams](https://wikitech.wikimedia.org/wiki/Event_Platform/EventStreams), the
public `recentchange` stream: one JSON event for every edit on every Wikimedia wiki, sent as
server-sent events. No API key is needed.

## Approach

- **Kappa architecture:** one stream path. A producer container reads the stream and publishes
  each edit to **Pub/Sub**, which keeps events for 7 days so they can be replayed.
- **Processor** on **Cloud Run** writes raw events (bronze) and cleaned, typed rows (silver) to
  **BigQuery**, and acknowledges messages only after they are saved, so nothing is lost. A
  message that keeps failing is retried on its own and moved to a **dead-letter topic** after
  15 attempts, and duplicates are removed by event id.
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

Measured on the live system on 9 December 2026:

- **Throughput:** 1.8 million edits in 24 hours, 20.8 edits per second on average and 42 in the busiest minute.
- **Latency:** an edit reaches the pipeline 0.49 s after Wikimedia registers it (median),
  0.94 s at p95 and 1.14 s at p99; batching and the BigQuery write add up to about 2 s.
- **Correctness:** all nine data-quality checks passed and no message was dead-lettered. In
  normal operation only 21 duplicates arrived in 25 hours, and a 10-minute replay that wrote every
  event a second time left every deduplicated count unchanged.
- **Capacity:** after a 10-minute pause, one processor cleared a backlog of 14,878 messages in
  about 45 seconds while also handling the live stream (about 375 events/s, roughly 18× the
  normal rate), at only about 20% CPU.
- **Bots:** 44.9% of all edits carry the bot flag, ranging from 79.6% on Wikimedia Commons to 7.0% on
  Wikidata.
- **Cost:** estimated at about USD 134 per month at list price, mostly for the two always-on
  workers. The actual bill for 1–9 December was USD 6.49, covered by education credits.

The cloud deployment ran from 7 to 19 December 2026 and is now offline, because the education credits
ended. The repository includes a Docker version that runs the same producer and processor on the real
Wikipedia stream, with a local SQLite file in place of BigQuery.
