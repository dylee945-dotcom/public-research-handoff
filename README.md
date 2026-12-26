# Public research handoff / 공개자료 인수 규격

이 저장소는 공개입니다. 누구나 읽을 수 있으므로 공개 출처 기반의 일반적인 자료와 중립적인 인수 규격만 저장합니다. 비공개 업무 전략·개인정보·고객 기록·계정 정보는 저장하지 않습니다.

## 전달 규칙

- 공개 원문 URL, 확인일, 자료에서 확인한 구체적인 사실과 근거 위치를 기록합니다. 원문 전체를 복제하지 않습니다.
- 실제 수치를 확인하지 못하면 null, 검증 상태는 unverified로 기록합니다. 실제 0인 경우에만 0을 씁니다.
- 동일한 source_id + record_id + version은 중복으로 추가하지 않습니다. 정정은 version을 증가시키고 이전 기록을 보존합니다.
- JSONL은 UTF-8 한 줄에 한 레코드입니다. 동일 ID의 CSV와 짧은 근거 문서를 함께 제공합니다.
- 날짜는 ISO 8601 형식을 사용합니다. 실제 확인 시각에는 한국 시간 +09:00을 포함합니다.
- 실제 고객, 사건, 개인 연락처, DM, 수임·수납·비용 등 비공개 실적, 인증정보, 비공개 저장소 경로, 원본 음성·영상·사진은 공개하지 않습니다.
- 쓰기 권한이 없다면 파일로 제공합니다. 공개 읽기가 쓰기 권한을 부여하지 않습니다. 자동 게시·발송·광고·변경은 별도 승인 없이 하지 않습니다.

## Standard fields v1

각 항목은 독립적인 JSON 키 또는 CSV 열입니다.

source_id, record_id, version, observed_at_kst, source_url, source_type, evidence_ref, evidence_status, segment, language, problem, search_intent, channel, keyword, competitor_signal, demand_signal, opportunity_reason, content_title, format, script_draft_ref, cta_kind, hypothesis, experiment_id, measurement_period, reach, click, inquiry, paid_consult, retained, collected_amount, cost, net_contribution, legal_review_status, language_review_status, asset_rights_status, personal_brand_status, approval_status, next_action

- source_id / record_id / version: 원천과 기록의 안정적인 고유 ID 및 버전.
- evidence_ref: 공개 자료의 제목·행·관측 위치. evidence_status: public_source_checked, reported, unverified.
- segment / language / problem / search_intent / channel / keyword: 비식별 시장군, 언어 코드, 일반 수요, 검색 의도, 공개 채널, 검색어.
- competitor_signal / demand_signal / opportunity_reason: 공개 경쟁·수요 신호. 내부 전략은 별도 비공개 보관.
- content_title / format / script_draft_ref / cta_kind: 공개 가능한 내용 후보와 다음 행동 유형.
- hypothesis / experiment_id / measurement_period: 공개 가능한 가설, 식별자, 기간.
- reach, click, inquiry, paid_consult, retained, collected_amount, cost, net_contribution: 확인된 공개 수치만 기재합니다. 비공개 실제 상담·수임·수납·비용·성과는 이 공개 저장소에서 null로 유지합니다.
- legal_review_status, language_review_status, asset_rights_status, personal_brand_status, approval_status: unverified, pending, approved, rejected, not_applicable 등 상태 표시.
- next_action: 공개 가능한 다음 검토 항목.

## Batch format

batch_<ID>.jsonl + 동일 ID의 CSV + 근거 요약 + 누적 유효 기록, 중복 제거, 미확인 수. 연구 결과는 법률 의견, 발행 승인 또는 실제 수임 성과가 아닙니다.
