---
title: "Start Here"
generation:
  schema_version: 2
  date: "2026-12-25"
  stage: render
  mode: light
  runtime: codex
  provider: openai
  agent: speech-generation-render-agent
  model: "gpt-5"
  commit: "320cbc5"
---

→ [[index|Home]]

Choose the route that matches your question. Each route links back to the papers and structured
evidence behind its conclusions.

> [!warning]
> **Current coverage.** The concept pages cover research published through September 30, 2026. The catalog also includes papers awaiting review.

## I want a gentle introduction to the field

Read the [[overview|Field Overview]]. It connects all 23 concepts and explains the main trade-offs:
what speech tokens preserve, where latency comes from, how control affects identity, and why one
evaluation score is rarely enough.

## I want to understand what changed during a quarter

Start with [[reports/quarterly/2026-Q3|Speech Generation — Q3 2026]]. It compares evidence through June 30 with evidence through September 30. The [[reports/index|reports catalog]] lists earlier quarters, including [[reports/quarterly/2026-Q2|Q2 2026]].

Quarterly reports are saved records. Later changes to the concept pages do not rewrite them.

## I want a quick view of one topic

Choose a Concept Overview. It defines the topic, summarizes the main findings, compares the main
method families, and lists the trade-offs and open questions that matter most.

→ [[concepts/index|Browse the concept catalog]]

All 23 concepts have complete Overview and In Depth pairs, including singing and fine-tuning.

## I want to examine one topic in depth

From the same [[concepts/index|concept catalog]], choose an **In Depth** page. It explains where
studies agree, why some comparisons are hard to interpret, how the methods relate, and what the
research still cannot establish.

## I want to find a paper

Use the [[papers/index|paper catalog]] to browse all 1,061 paper pages, or search for a title, author,
system, benchmark, venue, or paper ID.

## I want to inspect the complete evidence structure

The reader pages show the findings that matter most. They do not reproduce the complete evidence
graph. The full concept records live in `_claims/{concept}.yaml`. Reviewed links between concepts
live in `_claims/_reconciliation/registry.yaml`. Saved quarterly assessments live in
`_claims/_reconciliation/snapshots/`.

The Q4 snapshot records the publication cutoff, review date, paper set, claim assessments, method
families, and approved links used by the Q4 report. The Q3 snapshot remains available for the
previous quarter.
