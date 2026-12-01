# Production Drift & Hallucination Anomaly Detector

> Role: AI Evaluation, Infrastructure & Reliability Engineer · Project 7
> Build order: 38 of 40 · Status: not started

## Goal
Stream live production traces from LangSmith to flag sudden spikes in fallback tool calls, token inflation, or low faithfulness scores before users report issues.

## Stack
LangSmith API (trace export), Python, pandas/statistics, scheduler, Slack alerts

## Build plan
1. Trace ingestion job pulling runs from LangSmith with incremental cursor
2. Feature extraction: fallback tool-call rate, tokens per request, faithfulness score
3. Anomaly detection (rolling z-score or EWMA) per metric and per route
4. Alerts to Slack with links to example traces

## Definition of done
Injected anomalies in replayed traces detected within one window; alerts link to traces.

## Working rules for Claude
- Never commit secrets. Keep keys in `.env` and commit `.env.example` only.
- Use synthetic or public data. Do not use real customer data or PHI.
- Keep a `README.md` in this folder updated with setup, run, and test commands once built.
- Add tests for the core logic and an evaluation or benchmark where the goal says measurable.
- Log decisions in a `DECISIONS.md` file when you choose between approaches.
