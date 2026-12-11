# FLOW 포크 (starlawfirm-org/sdkjs)

ONLYOFFICE `sdkjs` 를 FLOW 드라이브 문서 편집 서버용으로 고쳐 쓰는 공개 포크다(AGPL-3.0 — 원본 라이선스 그대로, 수정한 소스는 이 저장소로 공개).

- 기준 가지: `flow/v<판>` — 운영 문서 서버 이미지와 같은 ONLYOFFICE 태그에서 딴다(지금 `flow/v10.0.0.169` = `onlyoffice/documentserver:10.0.0.1`)
- 고친 것은 이 기준 가지로 PR 을 낸다. ONLYOFFICE 새 판으로 올릴 때는 새 태그에서 `flow/v<새 판>` 을 따고 고친 커밋을 다시 얹는다
- 빌드: `cd build && python3 build.py --product cell` → `deploy/sdkjs/cell/sdk-all.js` · `sdk-all-min.js` 를 문서 서버 `/var/www/onlyoffice/documentserver/sdkjs/cell/` 에 덮고 `.gz` 를 다시 만든다

## 고친 것

| 무엇 | 파일 | 효과 |
|---|---|---|
| MATCH 정확 일치(0)를 범위마다 해시 색인으로 찾음(와일드카드 키는 원래대로 훑음) | `cell/model/FormulaObjects/lookupandreferenceFunctions.js` `getExactMatchIndex` | 10만 행 표 × 1만 행 조회 파일 여는 시간 22초 → 7초. 원본과 계산 결과 같음 |
