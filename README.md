# GPT GEO Report

[한국어 문서 보기](./README-kr.md)

**Discover how GPT GEO works for a topic and uncover what drives top visibility.**

> [!IMPORTANT]
> You must first ask your agent to adapt the `gpt-geo` project to your environment before using this skill template.
> This package is meant to be adapted, not executed as-is.

## What This Is

`gpt-geo-report` is a portable skill template for running a predefined query bundle through the ChatGPT website and turning the results into a deep GEO report.

It is designed for topic-specific investigations such as restaurants, travel, local services, or other GEO-heavy verticals where citations, entity consistency, and repeated exposure matter.

Instead of hardcoding one machine's paths, this package separates:

- the skill and reporting contract
- the query bundle
- the project-specific script paths through a `pipeline map`

## What You Get

With this workflow, you can:

- see which sites GPT actually cites most often for your topic
- inspect every submitted GPT query and every collected answer in one report
- compare the main batch against reverse-engineering probe answers
- review which entities, such as restaurants, repeatedly surface across responses
- inspect every cited URL in one place instead of hunting through raw dumps
- hand the same workflow to another environment by changing the `pipeline map`, not the skill package

## Quick Start

1. Ask your agent to adapt the `gpt-geo` project to your environment.
2. Prepare a query bundle and a `pipeline map` for your target project.
3. Run the batch workflow and generate the final HTML report.

## Package Contents

- [`SKILL.md`](./SKILL.md)
- [`contracts/deep-report-contract.md`](./contracts/deep-report-contract.md)
- [`templates/pipeline-map.example.yaml`](./templates/pipeline-map.example.yaml)
- [`templates/query-bundle.example.json`](./templates/query-bundle.example.json)

## Required Inputs

- `query_bundle_path`
- `report_root`
- `batch_label`
- `pipeline_map_path`

## Output Experience

The final report is expected to include tabbed views for:

- analysis and key conclusions
- every main-batch query and raw answer
- every reverse-engineering probe and raw answer
- entity exposure summaries such as restaurant exposure
- every cited URL with counts and source domains

The strict output contract lives in [`contracts/deep-report-contract.md`](./contracts/deep-report-contract.md).

## Portable By Design

This package does not hardcode project script paths inside the skill.

Instead, you point the workflow at a project-specific `pipeline_map_path` file that maps stages such as:

- `queue_main`
- `collect_main`
- `extract_citations`
- `normalize_citations`
- `build_query_summary`
- `build_signal_hypotheses`
- `decide_expansion_round`
- `generate_probes`
- `render_report`

Use [`templates/pipeline-map.example.yaml`](./templates/pipeline-map.example.yaml) as your starting point.

## Limitations

- Results depend heavily on the quality of your query bundle.
- ChatGPT web behavior and UI can change over time.
- A citation in a response is not always one-to-one evidence for each mentioned entity.
