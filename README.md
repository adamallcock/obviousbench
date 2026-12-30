---
title: ObviousBench v0.2.0 aggregate results
date: 2026-12-30
type: release-bundle
status: local-prep
---

# ObviousBench v0.2.0 aggregate results

Explore the [leaderboard](https://obviousbench.com/#explorer-table) and
[cost frontier](https://obviousbench.com/#frontier). This repository includes
public examples and the aggregate v0.2 summary CSV and report.

It intentionally excludes private held-out prompts, raw logs, raw model
outputs, private review HTML, private item-level outcomes, and private
attempt-level outcomes.

## Snapshot

- Private held-out items: 144
- Model/config rows: 876
- Complete rows: 876
- Attempt rows: 378432
- Scored attempts: 378432
- Estimated cost: $324.58

## Pricing and scoring notes

- LongCat 2.6 Flash Preview has an estimated cost of $0.049 per million uncached input or output tokens. At the December 30, 2026 pack price of $4.90 for 50 million units, each token consumes half a unit. The estimate assumes full use within 30 days. Cache hits are free. Reasoning tokens are included in output. The API supplied no per-call USD charge.
- Ling 3.2 Air retains the answers returned by Featherless FP8 through OpenRouter. With thinking enabled, six answers matched the reasoning field exactly. Three earned answer credit and none passed strict scoring.
- Muse Glimmer 1.5 uses DeepInfra FP4 via OpenRouter at four effort settings. SubQ Savant 1.5 includes the three native levels Low, High and Max. The rolling Solar Mini 4.5 handle was measured again in December. Its new serving date does not establish a change in weights.

## Included Files

- `configs/registries/model_registry_v1.yaml`
- `configs/registries/model_thinking_settings_v1.yaml`
- `data/public_examples/arithmetic.jsonl`
- `data/public_examples/character_count.jsonl`
- `data/public_examples/constraint_awareness.jsonl`
- `data/public_examples/format_compliance.jsonl`
- `data/public_examples/negation.jsonl`
- `data/public_examples/ordering.jsonl`
- `data/public_examples/spelling_transform.jsonl`
- `data/public_examples/word_count.jsonl`
- `docs/positioning/background-and-rhetoric.md`
- `docs/reference/benchmark-card.md`
- `docs/reference/methodology.md`
- `docs/reference/scoring-policy.md`
- `docs/reference/source-policy.md`
- `docs/release/v0_2/generated/README.md`
- `docs/release/v0_2/generated/background-and-rhetoric.md`
- `docs/release/v0_2/generated/github-release-notes.md`
- `docs/release/v0_2/generated/huggingface-dataset-card.md`
- `docs/release/v0_2/generated/interactive-results.html`
- `docs/release/v0_2/generated/launch-essay-draft.md`
- `docs/release/v0_2/generated/model-size-review.csv`
- `docs/release/v0_2/generated/project-page.md`
- `docs/release/v0_2/generated/provenance.json`
- `docs/release/v0_2/generated/public-release-checklist.md`
- `docs/release/v0_2/generated/release-metadata.json`
- `docs/release/v0_2/generated/social-snippets.md`
- `reports/v0_2/aggregate/report.md`
- `reports/v0_2/aggregate/summary.csv`
