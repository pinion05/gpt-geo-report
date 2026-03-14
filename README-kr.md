# GPT GEO Report

[Read the English README](./README.md)

**특정 주제에서 GPT GEO가 어떻게 작동하는지, 그리고 무엇이 상위 노출을 만드는지 파헤치세요.**

> [!IMPORTANT]
> 이 스킬 템플릿을 쓰기 전에, 먼저 에이전트에게 `gpt-geo` 프로젝트를 자신의 환경에 맞게 수정하라고 요청해야 합니다.
> 이 패키지는 바로 실행하는 완제품이 아니라, 환경에 맞게 적응해서 쓰는 템플릿입니다.

## 이 문서는 무엇인가

`gpt-geo-report`는 정해진 query bundle을 ChatGPT 웹에 보내고, 그 결과를 deep GEO 보고서로 바꾸기 위한 휴대 가능한 스킬 템플릿입니다.

식당, 여행, 로컬 서비스처럼 인용 출처, 엔티티 정합성, 반복 노출이 중요한 주제에서 특히 유용합니다.

이 패키지는 한 머신의 절대경로에 묶이지 않도록 아래를 분리합니다.

- 스킬과 보고서 계약
- query bundle
- 프로젝트별 스크립트 경로를 담는 `pipeline map`

## 실제로 얻게 되는 것

이 워크플로우를 쓰면 다음을 할 수 있습니다.

- 특정 주제에서 GPT가 실제로 어떤 사이트를 많이 인용하는지 바로 볼 수 있습니다.
- 제출한 모든 GPT 질의와 회수한 모든 답변 원문을 한 보고서에서 확인할 수 있습니다.
- 본배치 결과와 reverse-engineering probe 답변을 나란히 볼 수 있습니다.
- 식당 같은 엔티티가 여러 응답에서 얼마나 반복 노출됐는지 집계해서 볼 수 있습니다.
- 모든 인용 URL을 한 곳에서 검토할 수 있습니다.
- 스킬 패키지 자체를 뜯어고치지 않고, `pipeline map`만 바꿔 다른 환경으로 옮길 수 있습니다.

## 빠른 시작

1. 먼저 에이전트에게 `gpt-geo` 프로젝트를 자신의 환경에 맞게 수정하라고 요청합니다.
2. 대상 프로젝트에 맞는 query bundle과 `pipeline map`을 준비합니다.
3. 배치 워크플로우를 실행하고 최종 HTML 보고서를 생성합니다.

## 패키지 구성

- [`SKILL.md`](./SKILL.md)
- [`contracts/deep-report-contract.md`](./contracts/deep-report-contract.md)
- [`templates/pipeline-map.example.yaml`](./templates/pipeline-map.example.yaml)
- [`templates/query-bundle.example.json`](./templates/query-bundle.example.json)

## 필요한 입력값

- `query_bundle_path`
- `report_root`
- `batch_label`
- `pipeline_map_path`

## 최종 결과물에서 보게 되는 것

최종 보고서는 보통 아래 탭 구성을 갖습니다.

- 분석과 핵심 결론
- 본배치 전체 질의와 답변 원문
- reverse-engineering probe 전체 질의와 답변 원문
- 식당 같은 엔티티의 노출 집계
- 모든 인용 URL과 인용 횟수

엄격한 산출물 계약은 [`contracts/deep-report-contract.md`](./contracts/deep-report-contract.md)에 정리되어 있습니다.

## 휴대 가능하게 설계된 이유

이 패키지는 스킬 본문에 프로젝트 스크립트 경로를 하드코딩하지 않습니다.

대신 `pipeline_map_path`를 통해 아래 같은 stage를 대상 프로젝트에 연결합니다.

- `queue_main`
- `collect_main`
- `extract_citations`
- `normalize_citations`
- `build_query_summary`
- `build_signal_hypotheses`
- `decide_expansion_round`
- `generate_probes`
- `render_report`

시작할 때는 [`templates/pipeline-map.example.yaml`](./templates/pipeline-map.example.yaml)을 복사해서 수정하면 됩니다.

## 한계

- 결과 품질은 query bundle 품질에 크게 좌우됩니다.
- ChatGPT 웹 UI와 동작 방식은 바뀔 수 있습니다.
- 응답에 붙은 citation이 항상 각 엔티티의 1:1 직접 근거를 의미하지는 않습니다.
