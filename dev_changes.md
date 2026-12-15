# testplan → synapse → cortex → tplx 연결 변경 명세 (dev_changes.md)

작성: Dev, 2026-12-15 13:55 KST 요청분. 읽기 전용 조사로 작성했고 repo는 바꾸지 않았습니다.
대상 독자: 사내 internal repo에 같은 변경을 다시 적용할 사내 LLM.

> **참고값 주의.** 이 문서의 경로(/Users/pinesky/...), commit sha, call_id, 파일 sha256은 우리 시험 환경의 값입니다. 사내 repo에서는 경로와 기준 commit이 다를 수 있으니 **구조와 동작 규칙**만 따르고, sha는 대조용 참고로만 쓰세요. 줄 번호(path:line)는 아래 HEAD 기준입니다. 사내 repo에 적용하면서 줄이 밀리면 함수 이름과 코드 내용으로 찾으세요.

## 0. 기준 commit과 diff 파일

| repo | 대상 branch / HEAD | 비교 기준(base) | diff 파일 |
|---|---|---|---|
| synapse | ref/testplan-items-intake, 0f2189328b2a8f3fca563887399278b4e87f395e (tree 9fcf7760b2b3) | origin/main 과의 merge-base **cf2bf4a99abddeae42628b995ff9924751cfc8c9** ("merge: integrate parallel recipe source-to-recipe path") | synapse.diff |
| cortex | ref/testplan-items-tplx, 90087299230c9c683a9b59aab00addceb0b9e253 (tree 3feb78c4f2d4) | **b34c2b5903401ee1b1f1f2e37e6bbbb653f2dce5** (요청대로 사용, HEAD의 조상임을 확인) | cortex.diff |

**중요 (cortex base 주의).** b34c2b590340 은 cortex 원래 base가 아닙니다. 그 commit 자체가 이미 testplan_items 변환기(WO-12/WO-13)를 포함합니다. cortex 기능 전체가 시작된 지점은 **44a2e44d50b0cf9f9860b5a028bc91f1734eaf1d** ("Merge origin/main into feat/card-id-and-prober-id") 입니다. 그래서 diff를 셋으로 나눠 두었습니다.

| 파일 | 범위 | 내용 |
|---|---|---|
| cortex.diff | b34c2b590340..90087299230c | WO-15: ref 추출, profile_pipeline opt-in hook, test_info_gen hook |
| cortex-pre-b34c2b5.diff | 44a2e44d..b34c2b590340 | WO-12/13: 변환기 본체 p9000_testplan_items.c(1740줄 추가), header, 변환 테스트 |
| cortex-full-from-44a2e44d.diff | 44a2e44d..90087299230c | 위 둘의 합. **사내 cortex가 testplan_items 코드가 전혀 없는 상태라면 이 파일을 써야 합니다.** |

cortex.diff만 적용하면 변환기 본체가 없어 빌드가 안 됩니다. 사내 repo의 base가 44a2e44d 계열인지 먼저 확인하세요.

diff는 모두 `git diff --binary <base> <head>` 로 만들었고 제외한 파일은 없습니다. binary 파일도 없습니다. synapse의 testdata/golden_bundle.json(1951줄)은 golden 샘플(testplan repo golden, sha256 6b243cbd…) 기반의 합성 데이터이고 실제 고객 데이터가 아닙니다. diff 안에서 password, secret, key 문자열을 검색했고 비밀값은 없었습니다(검색된 "token"은 tplx의 token 필드 이름과 ref의 snapshot_token 필드 이름입니다).

### commit 목록 (오래된 것부터)

synapse (cf2bf4a9 이후 6개):

| commit | subject | trailer |
|---|---|---|
| 237d2bfa75c7 | feat(testplanitems): store and validate testplan_items_bundle/1 by sha256 | Call-Id: ee9d20dc-e15f-4cf2-994e-aa090ee176fb / T4-Patch-Sha: 96796e6231c7 |
| 65704635bb6e | feat(httpapi): testplan-items admin POST and artifact GET routes | Call-Id: 90d61fad-e5fe-4934-b908-950941b07635 / T4-Patch-Sha: a6701d2bb836 |
| 7b3d781fe686 | feat(cmd): testplan-items-serve local verification server | Call-Id: 1e7bac25-729d-4b8f-a9bf-af01492dc1bf / T4-Patch-Sha: 2e79cc5c8c66 |
| fe381e314834 | feat(testplanitems): config block and nested file finder (WO-14 call 1) | Call-Id: e2d7f927-a3c1-46e1-81ef-092b935a9b3e, Call-Id: 701edb10-ad62-4dce-b32d-de6326d01dd6 / T4-Patch-Sha: c8ccdc8a21fc, T4-Patch-Sha: 6f6a8afeac6a |
| 9f0a05a9b5fd | feat(ledger): testplan_items_ref in query context + loader (WO-14 call 2) | Call-Id: c632d161-9726-4b53-a5e7-919178876b62, Call-Id: 5b53ad63-f454-4f71-920c-eb9da41abd15 / T4-Patch-Sha: f71da439dd7f, T4-Patch-Sha: f1f018370a02 |
| 0f2189328b2a | feat(synapsed): wire testplan_items source (WO-14 call 3) | Call-Id: 435078ad-f437-49a5-93ce-73cc86ad2c79 / T4-Patch-Sha: b2f2bfd255fa |

cortex 선행분 (44a2e44d 이후, b34c2b590340 까지 4개):

| commit | subject | trailer |
|---|---|---|
| ea417aab9353 | feat(production): testplan_items bundle fetch + build_input conversion (WO-12 call 1) | Call-Id: 7abeb69f-6003-4661-ac4f-8b292050cea5 / T4-Patch-Sha: df7317fc8940 |
| 53186c4c4d54 | test(production): testplan_items conversion tests + runner link (WO-12 calls 2-3) | Call-Id: fba299e3-4317-4f79-b3c5-47364c0c1b4c, Call-Id: cb55898d-4dd8-43c6-8ca2-8f546801c7ea / T4-Patch-Sha: 46dcd9b44a60, T4-Patch-Sha: 1746a869a09f |
| 551509e8ce42 | test(production): env-gated HTTP verify case for testplan_items (WO-13 call 1) | Call-Id: e181bddc-f88b-4d0b-badd-8889a5593217 / T4-Patch-Sha: cfdaae4d9a8b |
| b34c2b590340 | fix(production): testplan_items converter reads module/dut from the item (WO-13 call 3) | Call-Id: 7d0ccfe4-a77e-41e8-9790-dd940cceca5a / T4-Patch-Sha: 74bd748b7bbb |

cortex (b34c2b590340 이후 3개):

| commit | subject | trailer |
|---|---|---|
| babd11443058 | feat(production): testplan_items to_build_input_text + ref_from_response (WO-15 calls 1-2) | Call-Id: 8c049fc9-22e9-4ee4-a82d-56fcea1cd6c5, Call-Id: ec1e4268-d56d-4fee-b519-c9adb546dcb6 / T4-Patch-Sha: a00212396c7d, T4-Patch-Sha: 2178a55e164c |
| 4f4ff2a104d2 | feat(production): opt-in testplan_items hook in profile pipeline (WO-15 call 2) | Call-Id: 27f12e52-1adb-467b-83bb-91e02eddf7c1, eeef328d-2ced-489b-9e0e-7a5632f01722, d7f84775-8d8c-4898-81d4-677ad9b7048d, 2275e9d0-52cf-483f-8ab9-5ccfe9e3592b, 18d94041-e32f-42ba-ab6f-2ad94a6fccb1 (5개) / T4-Patch-Sha: ac0c62918ae3, b43b9869b4a2, dc900c0706b6 (3개) |
| 90087299230c | feat(production): fetch testplan_items bundle in run_profile_substages when the response carries a ref (WO-15 call 3) | Call-Id: 848e3cb4-20e6-4033-9bfa-ddff9e31d74b / T4-Patch-Sha: d2c6ac3349fd |

trailer는 우리 쪽 작업 기록(T4 원장 대조용)입니다. 사내 repo에 적용할 때 그대로 옮길 필요는 없고, 사내 규칙이 있으면 그 규칙을 따르세요.

## 1. 전체 흐름

1. testplan이 최종 파일을 정해진 경로에 놓습니다. 파일 내용은 **testplan_items_bundle/1** 이어야 합니다: `{"schema":"testplan_items_bundle/1","testplan_items":{...},"type_catalog":{...}}`. testplan_items.json 단독 파일(schema testplan_items/1)은 synapse가 거부합니다(3.3 참고).
2. cortex가 synapse에 생산 query를 보내면 synapse가 파일을 찾아 검증하고 저장한 뒤, query 응답의 `data.context.testplan_items_ref` 에 ref를 넣습니다.
3. cortex는 응답에 ref가 있으면 artifact를 GET으로 받아 sha256을 확인하고, bundle을 p9000 build input으로 바꾼 뒤 tplx를 만듭니다. ref가 없으면 기존 DCOP 경로 그대로입니다.

---

# A. synapse

## A1. 변경/추가 파일 (cf2bf4a9..0f2189328b2a, 22개, +3976/-0)

| 파일 | 상태 | 역할 |
|---|---|---|
| internal/testplanitems/validate.go | 신규 | bundle 형식 검증 (A3.3) |
| internal/testplanitems/store.go | 신규 | 검증 후 compact JSON으로 sha256 content-addressed 저장, 읽기 (A3.4) |
| internal/testplanitems/source.go | 신규 | 중첩 경로 finder: partid 파일 우선, 없으면 prcsgroup 파일 (A3.1) |
| internal/config/config.go | 수정 | `[testplan_items]` 설정 구조체, 기본값, 검증 (A2) |
| configs/oracle.toml.example | 수정 | `[testplan_items]` 예시와 설명 주석 |
| internal/httpapi/testplan_items.go | 신규 | admin POST 저장, artifact GET 핸들러 (A2.2) |
| internal/httpapi/router.go | 수정 | 두 route 등록, `WithTestplanItems(store)` 추가 |
| internal/ledger/testplan_items.go | 신규 | query 시 prcsgroup 결정, 파일 조회, 오류 매핑 (A3.2) |
| internal/ledger/initial.go | 수정 | buildContextBundle에서 `s.testplanItems != nil` 일 때 ref를 채움 (:1782-1788) |
| internal/ledger/types.go | 수정 | Service에 source/required 필드, `WithTestplanItems(src, required)` 옵션 |
| internal/query/types.go | 수정 | ContextBundle에 ``TestplanItemsRef *RegistryArtifactRef `json:"testplan_items_ref,omitempty"` `` 추가 |
| cmd/synapsed/main.go | 수정 | `buildTestplanItems(cfg)` 로 store/source 생성, router와 ledger에 연결 |
| cmd/testplan-items-serve/main.go | 신규 | 로컬 검증용 서버(127.0.0.1 전용, --addr, --root). 운영 배포 대상 아님 |
| internal/testplanitems/testdata/golden_bundle.json | 신규 | 테스트용 golden bundle (26 items, FET/RES_2W/RES_4W) |
| *_test.go 8개 | 신규 | A4 참고 |

## A2. 설정과 route

### A2.1 설정 키 (`[testplan_items]` TOML 블록, internal/config/config.go:53-54, 250-271)

| 키 | 타입 | 기본값 | 의미 |
|---|---|---|---|
| enabled | bool | false | true일 때만 source와 store를 만듦 |
| root | string | "/srv/testplan" (enabled이고 비어 있을 때, config.go:269, 771) | testplan이 파일을 놓는 root. 절대 경로여야 함(:774) |
| file_name | string | "testplan_items.json" (config.go:271, 777) | prcsgroup/partid 폴더 아래 파일 이름. 이름 규칙 검사(:779) |
| store_root | string | "" → artifacts.root_path 사용 (main.go buildTestplanItems) | content-addressed 저장 위치. 둘 다 비면 기동 오류 |
| required | bool | false | 파일이 없을 때: false면 ref 생략, true면 404 |

- 설정은 TOML 파일로만 읽고, 이 블록에 대한 환경 변수는 코드에 없습니다.
- enabled=false이면 root/file_name 검증을 건너뜁니다(config.go:766-768).
- 예시 파일: configs/oracle.toml.example 의 `[testplan_items]` (enabled=false, root="/srv/testplan", file_name="testplan_items.json", store_root="", required=false).

### A2.2 route (internal/httpapi/testplan_items.go, router.go)

| method | path | 동작 |
|---|---|---|
| POST | /api/v1/synapse/admin/testplan-items | body(최대 32 MiB, :17)를 검증·저장하고 `{"testplan_items_ref":{...}}` 반환 |
| GET | /api/v1/synapse/artifacts/testplan-items/{sha256} | 저장된 compact JSON 반환. 응답 헤더 Content-Type: application/json, X-Synapse-Testplan-Items-SHA256, X-Synapse-Testplan-Items-Encoding: identity |

상태 코드:

| 상황 | HTTP | 코드 | 위치 |
|---|---|---|---|
| POST 새로 저장 | 201 | - | :51-52 |
| POST 이미 같은 내용 저장됨 | 200 | - | :50 |
| POST 검증 실패 / JSON 문법 오류 / body 읽기 실패 | 400 | ERR_BAD_REQUEST | :32, 40-43 |
| POST/GET method 불일치 | 405 | ERR_BAD_REQUEST | :26-27, 58-59 |
| store가 연결되지 않음(기능 꺼짐) | 503 | ERR_NOT_READY (retryable) | :21-24, 62-65 |
| GET sha 형식 오류(64자 소문자 hex 아님) | 400 | ERR_BAD_REQUEST | :68-71 |
| GET 해당 sha 없음 | 404 | ERR_NOT_FOUND | :76-78 |
| 저장/읽기 내부 오류 | 500 | ERR_INTERNAL | :45, 82 |

**route 등록 방식 (요청 문구 정정).** 두 route는 router 생성 시 **항상 등록**됩니다(router.go의 mux.HandleFunc 두 줄). enabled 여부는 store 연결로 갈립니다. cmd/synapsed/main.go의 buildTestplanItems는 enabled=false면 nil을 돌려주고(:1104-1106), WithTestplanItems는 tpStore가 nil이 아닐 때만 호출됩니다(:461-463). 연결되지 않은 상태에서 호출하면 503 ERR_NOT_READY가 납니다. 즉 "등록은 항상, 동작은 enabled일 때만"입니다. 운영에서는 이 POST가 인증 없이 열려 있는지도 확인이 필요합니다(초안 단계에서는 결정되지 않았습니다).

### A2.3 query 응답 쪽 오류 (internal/ledger/testplan_items.go:21-82)

| 상황 | HTTP | 코드 | 위치 |
|---|---|---|---|
| 기능 꺼짐(source nil) | - | ref 없음, 오류 없음 | :22-24 |
| 파일 없음 + required=false | - | ref 생략 | :65-67 |
| 파일 없음 + required=true | 404 | ERR_LIVE_CONTEXT_MISSING (Cause "testplan_items") | :69-76 |
| 이름 규칙 위반(ErrBadName) 또는 bundle 검증 실패(ErrInvalid) | 422 | ERR_RULE_INVALID | :77-78 |
| records의 prcsgroup이 모두 비었거나, 서로 다름 | 422 | ERR_RULE_INVALID | :46-58 |
| 그 밖의 I/O 오류 | 503 | ERR_NOT_READY (retryable) | :80 |

## A3. 핵심 로직

### A3.1 중첩 경로 finder (internal/testplanitems/source.go:73-137)

- 후보 경로: partid 파일 = `<root>/<PRCSGROUP>/<PARTID>/<file_name>` (:90), prcsgroup 파일 = `<root>/<PRCSGROUP>/<file_name>` (:97).
- 순서: partid 파일이 **일반 파일**이면 그것을 씁니다(kind "partid"). 아니면 prcsgroup 파일을 봅니다(kind "prcsgroup") (:95-109). 판정은 Lstat이고 일반 파일만 인정합니다(:139-148).
- 둘 다 없으면 ErrNotFound (:102-106).
- **partid 파일이 있는데 내용이 잘못되면 prcsgroup 파일로 넘어가지 않고 오류**입니다. 선택된 파일 하나를 읽어 store.Put으로 검증하므로, 검증 실패는 ErrInvalid가 됩니다(:127-135).
- 이름 안전성 SafeName (:29-56): 빈 값, 128 byte 초과, 앞뒤 공백, 앞의 '.', '..' 포함, '/' 또는 '\\' 포함, 제어 문자를 거부합니다. file_name, prcsgroup, partid 모두 검사합니다(:77-88).
- 파일 크기 상한 32 MiB (:17, 123-125).
- finder는 drop 폴더에 아무것도 쓰지 않습니다(테스트 TestSourceResolveDoesNotWriteUnderRoot).

### A3.2 prcsgroup 결정과 loader (internal/ledger/testplan_items.go)

- prcsgroup은 records의 공통값입니다. `commonPrcsgrp` (internal/ledger/result_header.go:62-82)는 모든 record의 Prcsgrp(앞뒤 공백 제거)가 같고 비어 있지 않을 때만 그 값을 돌려주고, 아니면 ""를 돌려줍니다.
- ""이면 record들의 prcsgroup을 모아 정렬한 뒤 판정합니다(:27-58).
  - 값이 하나도 없으면: `testplan_items: no prcsgroup value found in records; partid=%q` → 422 ERR_RULE_INVALID.
  - 값이 서로 다르면: `testplan_items: records disagree on prcsgroup: [정렬된 서로 다른 값들]` (일부 record에 값이 없으면 ` (some records have none)` 추가) → 422 ERR_RULE_INVALID.
- partid는 query의 masterPartid입니다(initial.go:1612, 1783).
- 성공하면 ref를 `data.context.testplan_items_ref` 에 넣습니다. ref 필드는 snapshot_token, uri, encoding, sha256 이고 snapshot_token은 sha256과 같습니다(store.go:122-129). uri는 `/api/v1/synapse/artifacts/testplan-items/<sha256>` 입니다.

### A3.3 bundle 검증 (internal/testplanitems/validate.go:23-110)

검증은 **형식만** 봅니다. 모르는 키와 disabled output은 허용하고, 값은 해석하지 않습니다(:21-22).

1. JSON 하나만 있어야 하고, 뒤에 값이 더 있으면 오류 (:24-35). 숫자는 UseNumber로 읽습니다.
2. 최상위는 object이고 `schema` 가 `testplan_items_bundle/1` (:37-43).
3. `testplan_items` 는 object이고 `schema` 가 `testplan_items/1` (:46-52). `items` 는 비어 있지 않은 배열 (:53-59).
4. 각 item은 object, `item_key` 는 문자열, `seq` 는 정수, `outputs` 는 배열 (:60-80).
5. 각 output은 object이고 `name`, `code`, `source_key` 는 문자열, `enabled` 는 bool (:81-95).
6. `type_catalog` 는 object이고 `schema` 가 `type_catalog/1`, `types` 는 object (:98-108).

item의 다른 필드(dut_type, subtype, resolved_values 등)는 검사하지 않습니다. 그래서 빈 pins/values, int와 float 차이, 모르는 dut_type, null subtype 때문에 synapse가 거부하는 일은 없습니다(12-15 확인). 내용 검증은 cortex가 합니다.

### A3.4 저장과 sha256 ref (internal/testplanitems/store.go)

- Put: Validate → `json.Compact` → compact 결과의 sha256 (:45-54). 저장 경로는 `<store_root>/testplan_items/sha256/<앞 2자>/<sha>.json` (:118-120). 임시 파일에 쓰고 rename 합니다.
- **ref의 sha256은 원본 파일의 sha256과 다른 것이 정상입니다.** 저장 바이트는 공백이 제거된 compact JSON이기 때문입니다. 12-15 13:06 실행에서 파일 sha는 f756cf67…, ref/GET sha는 972ba4c9… 였고, GET 본문의 sha는 ref sha와 같았습니다.
- 같은 내용을 다시 넣으면 기존 파일을 그대로 쓰고 created=false(HTTP 200)입니다(:59-61).

---

# B. cortex

## B1. 변경/추가 파일

b34c2b590340..90087299230c (cortex.diff, 9개 파일):

| 파일 | 역할 |
|---|---|
| plugins/cortex-production/include/cortex_production/p9000_testplan_items.h | `ref_from_response`, `to_build_input_text` 선언 추가 |
| plugins/cortex-production/include/cortex_production/prod_profile.h | profile 입력 구조체에 `testplan_items_raw`, `testplan_items_len` 추가(기본 NULL/0 = 꺼짐) |
| plugins/cortex-production/src/p9000_testplan_items.c | ref 추출 함수, text 버전 변환 함수 추가. build input에 resolution_status/identity_source, mask_signatures, die_masks, manifest ref 문자열 추가 |
| plugins/cortex-production/src/profile_pipeline.c | opt-in hook: testplan_items_raw가 있으면 변환 결과를 build input으로 씀 |
| plugins/cortex-production/src/test_info_gen.c | run_profile_substages에서 응답의 ref를 읽고 fetch |
| tests/functional/run_functional.sh | 링크 대상에 p9000_testplan_items.o, http_client.o 추가 |
| tests/functional/test_production_p9000_artifact.c 외 2개 | 테스트 (B4) |

44a2e44d..b34c2b590340 (선행분, cortex-pre-b34c2b5.diff): plugins/cortex-production/Makefile(+1), p9000_testplan_items.h(+58), p9000_testplan_items.c(+1740, 변환기 본체), run_functional.sh, test_production_p9000_artifact.c(+503), test_production_run_orchestrator.c(+91).

## B2. 설정

cortex 쪽에는 새 설정 키가 없습니다. 동작은 synapse 응답에 ref가 있는지로만 켜집니다(opt-in). 검증용 테스트에서만 환경 변수 `TESTPLAN_REF_SYNAPSE_URL`, `TESTPLAN_REF_CASE_DIR` 를 씁니다(test_production_p9000_artifact.c:3453-3454). 둘 중 하나라도 없으면 HTTP 검증 case는 건너뜁니다.

## B3. 핵심 로직

### B3.1 test_info_gen hook (test_info_gen.c, run_profile_substages)

- `prod_p9000_testplan_items_ref_from_response(in->synapse_response_json, &ref_raw)` 가 `data.context.testplan_items_ref` 를 찾습니다(p9000_testplan_items.c:1652-1695).
  - 경로가 없으면 OK이고 ref는 NULL → 기존 흐름 유지.
  - 있는데 object가 아니면 ERR_INVAL.
- ref가 있으면 `prod_p9000_testplan_items_fetch(in->ctx->synapse_url, ref_raw, ...)` (:831-963)로 받습니다.
  - ref의 uri, encoding, sha256을 검사합니다. encoding은 없거나 빈 문자열이거나 "identity"만 허용하고, 그 밖은 ERR_UNSUPPORTED입니다. sha256은 64자 소문자 hex여야 합니다.
  - GET timeout은 10000 ms (:14).
  - 받은 본문의 sha256이 ref.sha256과 다르면 ERR_INVAL "testplan_items sha256 mismatch" (:943).
- 성공하면 `input.testplan_items_raw/len` 에 넣습니다.
- 실패하면 오류 코드 `TESTPLAN_ITEMS_FETCH_FAIL` 로 stage가 실패합니다. 기존 경로로 넘어가지 않습니다.

### B3.2 profile_pipeline opt-in hook (profile_pipeline.c:1480-1545)

- `input->testplan_items_raw` 가 있으면 `prod_p9000_testplan_items_to_build_input_text` 결과를 build input으로 씁니다(:1480-1512). testplan 이름은 `build_framework_testplan_name` 으로 만듭니다.
- 변환이 실패하면 실패 처리하고 **DCOP 경로로 되돌아가지 않습니다**(no DCOP fallback).
- raw가 없으면 기존 DCOP 기반 render를 그대로 씁니다(:1513 이후).
- 결과는 `production/testplans/<profile_id>/groups/<testplan_group_id>/p9000_build_input.json` 에 씁니다.

### B3.3 변환 규칙 (p9000_testplan_items.c)

- 입력은 bundle 전체입니다. schema 3개(bundle, testplan_items, type_catalog)를 확인합니다(:965-1015).
- seq는 정수이고 **엄격히 증가**해야 합니다(:1045). 각 output의 enabled는 bool이어야 합니다.
- enabled output이 하나도 없는 item은 건너뜁니다(:1745-1756). 전체에서 enabled output이 하나도 없으면 오류 "no enabled outputs: nothing to export" (:1069). 즉 **disabled output은 먼저 걸러집니다.**
- output의 name은 `<dut>~<code>`, group이 DEFAULT나 빈 값이 아니면 `<dut>~<code>_<group>` 이어야 합니다. 다르면 오류 (:1479).
- 이름에는 백틱, 제어 문자를 쓸 수 없고, module/dut/code에는 '~'도 쓸 수 없습니다(:1076-1097).
- **catalog 조회 (all-or-nothing):** item의 (dut_type, meas_code)로 `type_catalog.types[dut_type].measurements[meas_code]` 를 찾습니다(:1396-1414). dut_type이 없으면 "catalog dut_type not found", measurement가 없으면 "catalog measurement not found" 오류이고, **항목 하나가 실패하면 변환 전체가 실패**합니다. 일부만 건너뛰지 않습니다.
- **pin_keys 사용, pin_order 무시:** 핀은 measurement의 `pin_keys` 순서로만 씁니다(:1176-1212, 오류 메시지 :1192). type의 `pin_order` 는 읽지 않습니다(파일 안 grep 0건). 예: VRAMP.STAIRVBD는 pin_keys가 [RAMP_PIN, BASE_PIN] 2개이고 pin_order는 [RAMP, BASE, GUARD] 3개인데, 출력에는 RAMP_PIN, BASE_PIN만 나오고 GUARD는 나오지 않습니다(오류 아님, 12-15 13:06 확인).
- **missing pin value:** pin_keys에 있는 키가 resolved_values에 없으면 오류 "item_key=... missing pin value: <key>" (:1192). 핀 값은 문자열 또는 정수여야 합니다.
- 핀이 아닌 값은 catalog params의 type(REAL, INTEGER, STRING, NUM_STRING)에 따라 씁니다. catalog에 없는 키는 STRING으로 취급합니다(:1214-1290).
- **숫자 형식:** 숫자는 `%.15g` 로 문자열화합니다(:1157-1160). 그래서 입력의 1.0과 1은 둘 다 `1` 로 나옵니다.
- **subtype은 읽지 않습니다.** 변환 코드에 subtype 참조가 없습니다(grep 0건). NFET_IO_01 같은 subtype 항목이 없어져도 영향이 없습니다.
- catalog의 모르는 키(예: measurement의 `pack`)는 무시됩니다. 코드는 필요한 키만 이름으로 찾습니다.

### B3.4 하드코딩 값과 사내 repo가 정해야 할 것

| 값 | 위치 | 내용 |
|---|---|---|
| tgroup_key "TG_STD_1" | :1444 | 모든 group에 같은 값 |
| die {"x":10,"y":20}, site "STD-1" | :1596, 1605, 1624 | dies, execution_groups.dies, die_masks에 고정 |
| 기본 variant/execution group/mask/profile/flatzone | :1731-1734 | v001, eg001, mask001, p001, bottom (opts가 비었을 때) |
| design 값 | :1580 | ref_die (5,4), step_pitch/chip_size (26000,33000), wafer 300000 um |
| module 좌표 | :1592 | (11111, 22222) |
| probe | :1629 | probe_card CARD_A, tester P9000, pad_channel_map 고정 |

testplan_items에는 tgroup, die, site 정보가 없어서 모든 항목이 같은 고정값을 받습니다. 입력 차이 때문에 깨지는 부분은 아니지만, **실제 die/site/tgroup이 제품마다 다르다면** 사내 repo에서 이 값들을 어디서 가져올지(설정, design 정보, synapse context 등) 정해야 합니다. 초안은 golden 샘플과 맞추기 위한 고정값입니다.

---

# C. 테스트

## C1. synapse 추가 테스트

- cmd/synapsed/testplan_items_wire_test.go: TestWireFixtureTestplanItemsDisabled, TestWireFixtureTestplanItemsStoreAndRead, TestBuildTestplanItemsDisabled, TestBuildTestplanItemsRequiresStoreRoot, TestBuildTestplanItemsExplicitStoreRoot, TestBuildTestplanItemsArtifactsRootFallback
- internal/config/config_testplan_items_test.go: TestLoadTestplanItemsDisabledDefaults, TestLoadTestplanItemsEnabledDefaults, TestLoadTestplanItemsCustomFileName, TestLoadTestplanItemsRejectsRelativeRoot, TestLoadTestplanItemsFileNameValidation, TestLoadTestplanItemsAllKeys
- internal/httpapi/testplan_items_test.go: TestTestplanItemsStoreAndRead, TestTestplanItemsRequestErrors, TestTestplanItemsNotWired, TestTestplanItemsRouteDoesNotCaptureP9000Artifacts
- internal/ledger/testplan_items_test.go: TestLoadTestplanItemsRefNilSource, ...PartidFile, ...PrefersPartidFile, ...PrcsgroupFallback, ...MissingOptional, ...MissingRequired, ...MixedPrcsgroup, ...SomePrcsgroupMissing, ...NoPrcsgroup, ...InvalidPartidFileDoesNotFallBack, ...BadPartidName
- internal/query/testplan_items_ref_test.go: TestContextBundleTestplanItemsRefOmittedWhenNil, TestContextBundleTestplanItemsRefFields
- internal/testplanitems/source_test.go: TestSourceResolvePartidFile, ...PrefersPartidFile, ...PrcsgroupFallback, ...NotFound, ...InvalidPartidDoesNotFallBack, ...CustomFileName, ...RejectsBadNames, ...RejectsTraversalOutsideRoot, ...DoesNotWriteUnderRoot
- internal/testplanitems/store_test.go: TestStorePutRead, TestStoreGoldenBundle, TestStoreReadRejectsInvalidSHA, TestStoreReadUnknownSHA, TestStorePutCancelledContext
- internal/testplanitems/validate_test.go: TestValidateRejectsInvalidShapes, TestValidateGoldenBundle, TestValidateAllowsUnknownKeys

실행: repo root에서 `GOFLAGS=-mod=vendor go test -count=1 ./...`
합격 기준: rc 0, 53개 패키지 ok (12-15 실행: 10:55, 그리고 13:06 재실행 모두 rc 0, 53 ok).

새 입력으로 finder를 확인하는 방법: 저장소 복사본에서 `internal/testplanitems/testdata/golden_bundle.json` 을 새 bundle로 바꾸고 testplanitems, ledger, httpapi, query, config, synapsed 패키지 테스트를 돌립니다. 12-15 13:06 실행 결과는 rc 0, PASS 159, FAIL 0 입니다(verbose 출력 기준). 원본 저장소는 바꾸지 마세요.

## C2. cortex 추가/변경 테스트

- test_production_p9000_artifact.c: test_testplan_items_success_and_tplx_types, _one_output_disabled, _middle_item_disabled, _all_outputs_disabled, _validation_errors, _duplicate_output_name_accepted, _string_expression_is_verbatim, _ref_from_response, _to_build_input_text, _fetch_with_fake_get, _http_verify_cases(환경 변수가 있을 때만 동작). 기준 commit에서 600/600 assertions.
- test_production_profile_generate.c: test_generate_with_testplan_items_bundle, test_generate_testplan_items_bad_seq_does_not_fall_back, 그리고 기본값이 꺼짐인지 확인.
- test_production_run_orchestrator.c: test_testplan_items_fetch_failure_fails_stage.

실행 순서 (cortex repo root, pinesky-lib가 ../pinesky-lib에 있어야 함):
1. `make -j8 plugins`
2. `make -j8 framework-client`  ← **반드시 run_functional 전에.** 빠뜨리면 test_cx_run_lifecycle 이 `lib/libcortex_framework_client.a` 없음으로 컴파일 실패합니다(12-15 11:10 확인, 이 라이브러리는 test_framework_client 가 뒤늦게 만듦).
3. `bash tests/functional/run_functional.sh`

합격 기준: run_functional **74/74 passed, rc 0** (12-15 재실행 결과). 그중 test_production_p9000_artifact, test_production_profile_generate, test_production_run_orchestrator 는 PASS.

verify-v2 (golden 기준 C1-C3 비교): 시험 폴더의 tools/verify-v2.sh 를 복사해 경로(WORK/CORTEX/SYNAPSE/OUT/RUNNER)를 바꾼 verify-v2-check.sh 를 썼습니다. 이 스크립트는 synapse의 testplan-items-serve를 띄우고, cortex 테스트를 환경 변수와 함께 돌린 뒤 tplx_test_compare.py로 비교합니다. Docker 이미지 t3verify-testplan:py313-openpyxl-20261213 이 필요합니다. 결과: **OVERALL PASS, C1 26/26, C2 26/26, C3 25/25** (12-15 11:10, 13:06 재실행 모두 rc 0). 스크립트와 비교 도구는 repo 밖의 시험 도구이므로 사내 repo에는 없을 수 있습니다.

## C3. 새 bundle 입력 (12-15 13:06 실행)

- 입력: testplan_items_bundle.json, 85917 B, sha256 f756cf67…3e38, 39 items, type 16개, measurement 24개.
- synapse admin POST: HTTP 201.
- cortex 변환: 전체 bundle rc 0, tplx 39행. 항목별 변환 39/39 rc 0. 실패 0.
- 즉 **새 bundle 39/39**.

---

# D. 사내 LLM을 위한 적용 순서

1. 사내 synapse/cortex의 현재 base를 확인하고, 위 base commit과의 차이를 파악합니다. cortex는 testplan_items 변환기(WO-12/13)가 이미 있는지 보고, 없으면 cortex-full-from-44a2e44d.diff 를 기준으로 합니다.
2. synapse: 새 패키지 internal/testplanitems(validate, store, source)와 testdata를 먼저 넣고, config → httpapi → ledger/query → cmd/synapsed 순서로 연결합니다. `go test ./...` 로 확인합니다.
3. cortex: 변환기 본체와 header, Makefile/run_functional.sh 링크를 넣고, 그다음 ref_from_response/to_build_input_text, profile_pipeline hook, test_info_gen hook 순서로 넣습니다. `make plugins`, `make framework-client`, `run_functional.sh` 로 확인합니다.
4. diff가 깨끗이 적용되지 않으면 줄 번호가 아니라 함수 이름과 주변 코드로 위치를 찾습니다. 충돌을 임의로 해결하지 말고 기록합니다.
5. 통합 확인: testplan이 놓는 파일이 **bundle 형식**인지, 새 type_catalog에 모든 (dut_type, meas_code)가 있는지 확인합니다. 최종 입력은 catalog를 포함한 bundle이어야 합니다.
6. 운영 연결(설정 enabled=true, 실제 경로, POST 인증)과 GitHub push는 별도 승인 사항입니다. 이 문서는 코드 변경 명세일 뿐입니다.

# E. 알려진 제약과 주의

- drop 파일은 bundle이어야 합니다. testplan_items/1 단독 파일은 POST에서 400, finder 경로에서 422가 됩니다.
- 변환은 all-or-nothing입니다. catalog에 (dut_type, meas_code) 하나라도 없으면 전체가 실패합니다.
- catalog의 pin_keys에 있는 핀 값이 비어 있으면 전체가 실패합니다(missing pin value).
- TG_STD_1, die, site 등은 고정값입니다(B3.4).
- 시험 환경의 경로, sha, 포트, 컨테이너 이름은 참고값입니다.
