# Deep Report Contract

## Required Main Batch Artifacts

- `query-manifest.json`
- `conversation-results.json`
- `raw-dumps/`
- `citation-facts.json`
- `normalized-citation-facts.json`
- `query-summary.json`
- `signal-hypotheses.json`
- `expansion-decision.json`
- `falsification-probes.json`
- `restaurant-exposure-index.json`
- `citation-url-index.json`
- `report.html`
- `final-analysis-report.html`

## Required Probe Batch Artifacts

- `query-manifest.json`
- `conversation-results.json`

## Required HTML Tabs

- `분석`
- `본배치 질의·원문`
- `Probe 질의·원문`
- `노출 식당 집계`
- `인용 URL 목록`

## Required HTML Content

- 핵심 수치: 제출 질의 수, success 회수, citation facts, 평균 citation
- 상위 플랫폼/도메인과 도메인 타입 분포
- signal hypotheses 요약
- 본배치 모든 query/response 원문
- probe 모든 query/response 원문
- 식당별 노출 집계
- URL별 인용 집계

## Required Logical Stages

1. Main batch queue
2. Main batch collect
3. Citation extract
4. Citation normalize
5. Query summary
6. Signal hypotheses
7. Expansion decision
8. Probe generation
9. Probe queue
10. Probe collect
11. Restaurant exposure index
12. Citation URL index
13. Final HTML render

## Strict Rule

위 stage 또는 artifact 중 하나라도 빠지면 `deep report`가 아니라 `partial report`다.
