# testplan 연동 구현 지시서 (v20 bundle 기준)

대상: 사내 repo(testplan, synapse, cortex)에 testplan 연동을 구현하는 LLM
기준 자료: testplan v20 (2026-12-15 KST)
이 문서의 숫자와 스키마는 아래 파일에서 직접 확인한 값이다.

| 파일 | 크기 | sha256 |
|---|---|---|
| /workspace/testplan-typecatalog-draft/testplan_v20_bundle.json | 85,917 B | f756cf67a1eb36547e6f724bab8426754e681b967a9908c1625cd32635793e38 |
| /workspace/testplan-typecatalog-draft/testplan_v20_items.json | 51,424 B | 2cdd59bf78475ba3ed732d76972b9c9d92dec4b1d5ecd79c12f96373758598fa |
| /workspace/testplan-typecatalog-draft/testplan_v20_type_catalog.json | 27,769 B | 4a5b86644324b4e2c674174fc7b7adc63362bffa1bca1e67d417b74f8a80ff7a |
| /workspace/testplan-typecatalog-draft/testplan_v20_final.html | 201,543 B | a0b7142055b37e29452c5c41af98eed7f95289c60fb8f71b6f2ecfea487955e2 |

---

## 1. 목표와 흐름

### 1.1 목표
testplan이 만든 bundle 파일을 synapse가 정해진 경로에서 읽어 보관하고, cortex가 요청하면 내주며, cortex가 그 bundle로 tplx(테스트 실행 파일)를 만들게 한다.

### 1.2 흐름
1. testplan은 bundle 파일을 아래 경로에 **내려놓기만** 한다. testplan에는 synapse로 보내는 코드가 없다.
2. cortex가 요청하면 synapse가 해당 파일을 찾아 내준다.
3. cortex는 받은 bundle(testplan_items + type_catalog)로 tplx를 만든다.

### 1.3 파일 경로 (중첩 구조)
| 종류 | 경로 |
|---|---|
| 기본 파일 | \`<root>/<PRCSGROUP>/testplan_items.json\` |
| partid 전용 파일 | \`<root>/<PRCSGROUP>/<PARTID>/testplan_items.json\` |

- partid 전용 파일이 있으면 **그 파일을 먼저** 쓴다. 없으면 기본 파일을 쓴다.
- \`root\` 기본값은 \`/srv/testplan\`이다.
- \`root\`와 파일 이름(\`testplan_items.json\`)은 **설정값**이다. 코드에 고정하지 않는다.
- 내려놓는 파일의 이름은 \`testplan_items.json\`이지만, 내용은 bundle(\`testplan_items_bundle/1\`)이다.
- PRCSGROUP = 공정 그룹 이름, PARTID = 제품(부품) 이름.

### 1.4 기능 기본값
- \`enabled = false\`: 기능은 기본으로 꺼져 있다. 꺼져 있으면 기존 동작과 같아야 한다.
- \`required = false\`: 파일을 찾지 못해도 요청을 실패시키지 않는다.

---

## 2. 데이터 형식

### 2.1 파일 인코딩
- UTF-8 JSON, 2칸 들여쓰기, 파일 끝에 줄바꿈 1개.
- 한글 등 비ASCII 문자는 이스케이프하지 않는다.

### 2.2 최상위 (bundle)
\`\`\`json
{
  "schema": "testplan_items_bundle/1",
  "testplan_items": { "schema": "testplan_items/1", "items": [ ... ] },
  "type_catalog": { "schema": "type_catalog/1", "types": { ... } }
}
\`\`\`

| 필드 | 타입 | 값 |
|---|---|---|
| schema | string | \`"testplan_items_bundle/1"\` (고정) |
| testplan_items | object | 테스트 항목 목록 (2.3) |
| type_catalog | object | type별 규칙 (2.4) |

v20 bundle: items **39개**, types **16개**, measurements **24개**. types 목록:
FET, RES_2T, RES_4T, BTI, CAP, LEAK, PCHK, VRAMP, LATCHUP, SRAM_NODE, SRAM_READ, SRAM_STBY, POWER_GATE, CBCM, CBCM_6PAD, ROSC.

synapse는 bundle 형식이 아니면 받지 않는다. 단독 testplan_items/1 파일은 bundle이 아니다.

### 2.3 testplan_items (\`testplan_items/1\`)
| 필드 | 타입 | 설명 |
|---|---|---|
| schema | string | \`"testplan_items/1"\` |
| items | array | 항목 목록 |

items[] 원소:

| 필드 | 타입 | 설명 |
|---|---|---|
| item_key | string | \`<module>.<dut>.<group>.<meas_code>\` |
| seq | integer | 1부터 시작하는 순번. drop 대상만 남겨 다시 매김 (v20: 1..39) |
| module | string | 모듈 이름 |
| dut | string | DUT 이름 |
| group | string | 그룹 (예: NOM, HV, DEFAULT) |
| dut_type | string | type 이름. \`type_catalog.types\`의 키 |
| subtype | string 또는 null | 하위 종류. 기본이면 null (v20 39개 모두 null) |
| meas_code | string | 측정 항목(category) 이름. \`types.<dut_type>.measurements\`의 키 |
| sdk_algorithm | string | SDK 알고리즘 이름 |
| outputs | array | 출력 목록 |
| resolved_values | object | 핀 번호와 파라미터 값 (키: 이름, 값: string / number) |
| param_owners | object | 파라미터별 소유 (\`"device"\` 또는 \`"test"\`). 핀 키는 들어 있지 않음 |

outputs[] 원소:

| 필드 | 타입 | 설명 |
|---|---|---|
| code | string | 출력 코드 (예: \`IDOFF\`) |
| name | string | 출력 이름 (예: \`NFET_01~IDOFF_NOM\`) |
| source_key | string | SDK 결과 키 (예: \`MEAS_VALUE01\`) |
| enabled | boolean | 사용 여부 (v20: 143개 모두 true) |

v20 bundle의 outputs는 모두 143개다.

예시 1 (FET IOFF):
\`\`\`json
{
  "item_key": "TEG_M01.NFET_01.NOM.IOFF",
  "seq": 1,
  "module": "TEG_M01",
  "dut": "NFET_01",
  "group": "NOM",
  "dut_type": "FET",
  "subtype": null,
  "meas_code": "IOFF",
  "sdk_algorithm": "dc_parametric_pin_table",
  "outputs": [
    {"code": "IDOFF", "name": "NFET_01~IDOFF_NOM", "source_key": "MEAS_VALUE01", "enabled": true},
    {"code": "IGOFF", "name": "NFET_01~IGOFF_NOM", "source_key": "MEAS_VALUE02", "enabled": true},
    {"code": "ISOFF", "name": "NFET_01~ISOFF_NOM", "source_key": "MEAS_VALUE03", "enabled": true},
    {"code": "IBOFF", "name": "NFET_01~IBOFF_NOM", "source_key": "MEAS_VALUE04", "enabled": true}
  ],
  "resolved_values": {
    "PIN01": "1", "PIN02": "2", "PIN03": "3", "PIN04": "4",
    "FORCE_VALUE": "0.8,0,0,0",
    "MODE": "FVMI,FVMI,FVMI,FVMI",
    "FORCE_COMP": "1E-1,1E-1,1E-1,1E-1",
    "MEAS_RANGE": "1E-6,1E-6,1E-6,1E-6",
    "INTEGRATION": "SHORT,SHORT,SHORT,SHORT",
    "INSTRUMENT": "PSMU,PSMU,PSMU,PSMU",
    "DELAY_S": 0.001
  },
  "param_owners": {
    "FORCE_VALUE": "device", "MODE": "test", "FORCE_COMP": "test", "MEAS_RANGE": "test",
    "INTEGRATION": "test", "INSTRUMENT": "test", "DELAY_S": "test"
  }
}
\`\`\`

예시 2 (FET VT, 일부):
\`\`\`json
{
  "item_key": "TEG_M01.NFET_01.NOM.VT",
  "seq": 2,
  "dut_type": "FET",
  "meas_code": "VT",
  "sdk_algorithm": "threshold_search_fet8",
  "outputs": [
    {"code": "VTLIN", "name": "NFET_01~VTLIN_NOM", "source_key": "VT_LIN", "enabled": true},
    {"code": "VTSAT", "name": "NFET_01~VTSAT_NOM", "source_key": "VT_SAT", "enabled": true}
  ],
  "resolved_values": {
    "DRAIN_PIN": "1", "GATE_PIN": "2", "SOURCE_PIN": "3", "BULK_PIN": "4",
    "VD_LIN": 0.05, "VD_SAT": 0.8, "VG_START": 0, "VG_STOP": 0.8,
    "I_TARGET": 1e-06, "W": 1, "L": 0.1, "Num": 1, "SEARCH_MODE": "BOTH",
    "ID_COMP": 0.001, "IG_COMP": 0.001, "DELAY_S": 0.001, "INTEGRATION": "SHORT"
  }
}
\`\`\`

값 표기 주의:
- 핀 번호는 **문자열**이다. 한 핀에 번호가 여러 개면 공백으로 잇는다 (예: \`"1 3"\`).
- 쉼표로 묶은 목록 값(FORCE_VALUE, MODE 등)도 문자열이다.
- 숫자 파라미터는 JSON 숫자다.

### 2.4 type_catalog (\`type_catalog/1\`)
| 필드 | 타입 | 설명 |
|---|---|---|
| schema | string | \`"type_catalog/1"\` |
| types | object | 키 = type 이름, 값 = type 정의 |

types.<TYPE>:

| 필드 | 타입 | 설명 |
|---|---|---|
| pin_order | string[] | 핀 이름 순서 (선택 핀 포함) |
| required_specs | string[] | 필수 스펙 이름 |
| optional_specs | string[] | 선택 스펙 이름 |
| default_items | string[] | 이 type의 measurement 이름 목록 |
| subtypes | object | 키 = subtype 이름, 값 = \`{default_items: string[], param_defaults: object}\` |
| measurements | object | 키 = meas_code, 값 = measurement 정의 |

measurements.<MEAS>:

| 필드 | 타입 | 설명 |
|---|---|---|
| sdk_algorithm | string | SDK 알고리즘 이름 |
| pin_keys | string[] | resolved_values에서 핀 번호를 담는 키 |
| outputs | object | 키 = 출력 code, 값 = source_key |
| params | object | 키 = 파라미터 이름, 값 = \`{owner, type, default}\` |
| pack | object (선택) | 묶음 파라미터 이름과 구성 원소 이름. **cortex는 이 키를 무시한다** |

params.<이름>:

| 필드 | 타입 | 값 |
|---|---|---|
| owner | string | \`"device"\` 또는 \`"test"\` |
| type | string | \`"REAL"\`, \`"INTEGER"\`, \`"NUM_STRING"\`, \`"STRING"\` 중 하나 |
| default | number 또는 string | 기본값. 식이면 문자열 (예: \`"vdd * sign"\`, \`"i_target * width / length"\`) |

예시 1 (RES_2T):
\`\`\`json
"RES_2T": {
  "pin_order": ["P1", "P2"],
  "required_specs": ["i_force"],
  "optional_specs": [],
  "default_items": ["RS2T"],
  "subtypes": {},
  "measurements": {
    "RS2T": {
      "sdk_algorithm": "resistance_pin_table",
      "pin_keys": ["PIN01", "PIN02"],
      "outputs": {"RS2T": "RESISTANCE01"},
      "params": {
        "FORCE_COMP": {"owner": "device", "type": "REAL", "default": "i_force"},
        "MODE": {"owner": "test", "type": "STRING", "default": "FIMV"},
        "INSTRUMENT": {"owner": "test", "type": "STRING", "default": "PSMU"},
        "OFFSET_ENABLE": {"owner": "test", "type": "INTEGER", "default": 0},
        "DELAY_S": {"owner": "test", "type": "REAL", "default": 0.001}
      }
    }
  }
}
\`\`\`

예시 2 (FET IOFF, pack 있음):
\`\`\`json
{
  "sdk_algorithm": "dc_parametric_pin_table",
  "pin_keys": ["PIN01", "PIN02", "PIN03", "PIN04"],
  "outputs": {"IDOFF": "MEAS_VALUE01", "IGOFF": "MEAS_VALUE02", "ISOFF": "MEAS_VALUE03", "IBOFF": "MEAS_VALUE04"},
  "params": {
    "vd": {"owner": "device", "type": "REAL", "default": "vdd * sign"},
    "vg": {"owner": "device", "type": "REAL", "default": 0}
  },
  "pack": {"FORCE_VALUE": ["vd", "vg", "vs", "vb"]}
}
\`\`\`
(params는 vd, vg만 보였다. 실제 파일에는 vs, vb와 테스트 파라미터도 있다.)

FET의 subtypes: \`"IO": {"default_items": ["IOFF", "VT", "SS", "IDLIN", "IDSAT"], "param_defaults": {}}\`.

### 2.5 pack 키
- pack은 쉼표로 묶인 값 하나(예: item의 \`FORCE_VALUE = "0.8,0,0,0"\`)가 어떤 원소들로 이루어지는지 적은 것이다.
- v20에서 pack이 있는 measurement는 \`FET.IOFF\` 하나다: \`"pack": {"FORCE_VALUE": ["vd", "vg", "vs", "vb"]}\`.
- cortex는 pack을 무시한다. item의 FORCE_VALUE 값은 문자열 그대로 쓴다.
- 따라서 구현에서 pack을 새로 해석할 필요는 없다. 다만 pack이 있어도 스키마 검사에서 거부하면 안 된다.

### 2.6 핀 미정 항목 제외 규칙
- type의 pin_order가 정해지지 않은 항목은 **drop 파일(bundle)에서 뺀다**. 표 ③에는 "확인 필요"로 남는다.
- v20에서 빠진 항목 3개: \`TEG_M01.Q_01.DEFAULT.VBE\`, \`TEG_M01.BD_01.DEFAULT.BV\`, \`TEG_M01.INV_01.DEFAULT.HOLD\`.
- 이유: 핀 값이 빈 항목이 하나라도 있으면 cortex 변환이 전부 실패한다.
- 참고: 예전 형식 \`testplan_items.json\` 저장(42항목)에는 이 3개가 들어 있다. synapse에 넘길 파일은 bundle이다.

### 2.7 v20 데이터 자체 점검 결과 (참고)
- 39개 항목의 (dut_type, meas_code)는 모두 카탈로그에 있다.
- 카탈로그 pin_keys마다 항목에 값이 있다.
- resolved_values의 키는 카탈로그 params 또는 pack으로 덮인다.
- 출력 code와 source_key는 카탈로그와 같다.
- 남은 차이 1건: \`VRAMP.STAIRVBD\`는 pin_keys가 2개(RAMP_PIN, BASE_PIN)인데 type pin_order는 3개(RAMP, BASE, GUARD)다. 아직 결정되지 않은 질문이다.

---

## 3. testplan 쪽 작업

근거: \`/workspace/testplan-typecatalog-draft/v20-build/build_v20.py\`와 그것이 만든 \`testplan_v20_final.html\`.
testplan 표는 HTML 한 파일 앱이며, 같은 내용을 엑셀(시트 ①모듈DUT스펙, ②기준정보, ③최종테스트플랜)로 저장한다.

### 3.1 입력
- ① 모듈·DUT·스펙: DUT마다 type, subtype, 핀 번호, 스펙 값, polarity, 할 category 목록.
- ② 기준정보: A Type(핀 이름 순서, 선택 핀, subtype, category 목록), B Category(핀 맵핑, 파라미터, output 맵핑), C Algorithm(SDK 알고리즘별 핀 키, 파라미터 종류).
- ③ 최종 테스트플랜: ①과 ②로 계산한 행. 각 행에 오류(\`_errs\`), 확인 필요(\`_warns\`), 잘못된 행 표시(\`_bad\`)가 붙는다.

### 3.2 bundle에 넣을 행 고르기
③의 행 중 아래를 모두 만족하는 행만 쓴다.
1. 오류가 없다 (\`_errs\`가 비어 있음).
2. 잘못된 행이 아니다 (\`_bad\`가 아님. type 미정의, 항목 미정의 행).
3. 확인 필요가 없다 (\`_warns\`가 비어 있음. 여기에는 "type의 pin_order 미정"이 들어간다).

예전 형식 items 저장은 1, 2만 보고 고른다(확인 필요 행 포함). bundle 저장만 3까지 본다.

### 3.3 testplan_items 만들기
- 고른 행마다 다음 필드를 그대로 옮긴다: item_key, module, dut, group, dut_type, subtype, meas_code, sdk_algorithm, outputs, resolved_values, param_owners.
- seq는 고른 행 순서대로 1부터 다시 매긴다.
- 결과는 \`{"schema": "testplan_items/1", "items": [...]}\`.

### 3.4 type_catalog 만들기
1. 고른 행을 (dut_type, meas_code)별로 묶는다.
2. ② A Type을 표 순서대로 본다. 고른 행에 쓰이지 않은 type은 넣지 않는다.
3. type마다 measurement 목록(cats)을 만든다: A의 categories 중 고른 행에 있는 것을 A 순서대로, 그다음 A에 없지만 행에 있는 meas_code를 덧붙인다.
4. required_specs: cats의 각 B Category required_specs를 중복 없이 모은다.
5. optional_specs: cats의 optional_specs 중 required_specs에 없고 아직 없는 것을 모은다.
6. subtypes: A의 subtype마다 \`{default_items: cats, param_defaults: {}}\`.
7. pin_order: A의 pin_order 뒤에 optional_pins를 붙인다.
8. measurement마다:
   - sdk_algorithm: 그 행의 sdk_algorithm.
   - pin_keys: 그 행의 핀 키 목록에서 빈 값을 뺀 것.
   - outputs: 그 행 outputs의 \`code: source_key\`.
   - params:
     - B Category에 파라미터 정의가 있으면 그 정의(\`이름=값\` 줄)를 순서대로 쓴다.
       - 파라미터 종류와 소유는 C Algorithm과 B의 category별 설정을 따른다. 없으면 STRING, test.
       - 종류가 REAL_LIST(묶음 값)이면 쉼표로 나눈 원소마다 REAL 파라미터를 만들고, pack에 \`묶음 이름: [원소 이름...]\`을 적는다. 원소가 4개면 이름은 vd, vg, vs, vb, 아니면 \`<이름 소문자>_<번호>\`.
       - default: 극성에 따라 부호가 바뀌는(±) 파라미터는 값이 0이면 숫자 0, 아니면 \`"<값> * sign"\` 문자열. 그 밖에는 숫자로 읽을 수 있고 STRING이 아니면 숫자, 아니면 문자열.
     - B Category에 파라미터 정의가 없으면(스펙 값을 그대로 넘기는 항목) 그 행들의 resolved_values에서 핀 키를 뺀 키마다 파라미터를 만든다. owner는 행의 param_owners(없으면 device), type은 숫자이고 키가 num이면 INTEGER, 숫자면 REAL, 아니면 STRING, default는 키 이름.
   - pack이 하나라도 있으면 pack을 넣는다.
9. 결과: \`{"schema": "type_catalog/1", "types": {...}}\`.

### 3.5 저장
- bundle = \`{"schema": "testplan_items_bundle/1", "testplan_items": ..., "type_catalog": ...}\`.
- 파일 이름: \`testplan_items_bundle.json\`. 형식은 2.1.
- v20 화면에는 "testplan_items_bundle.json으로 저장" 버튼이 있고, 저장 뒤 "39행 · type 16개 · measurement 24개 · 제외 3행(오류·확인 필요)"을 표시한다.
- 이 bundle을 1.3의 경로에 두는 일(drop)은 아직 만들지 않았다. 이 부분은 별도 승인 대상이다.

---

## 4. synapse · cortex 작업

출처: Dev의 `dev_changes.md`(2026-12-15)와 diff 4개. 경로(/Users/pinesky/...), commit sha, 파일 sha256은 시험 환경의 참고값이다. 사내 repo에서는 경로와 기준 commit이 다를 수 있으니 구조와 동작 규칙만 따르고, sha는 대조용으로만 쓴다. 줄 번호는 적용하면서 밀릴 수 있으니 함수 이름과 코드 내용으로 찾는다.

### 4.0 diff 파일 안내
| 파일 | 범위 | 내용 |
|---|---|---|
| synapse.diff | merge-base cf2bf4a99abd .. 0f2189328b2a | synapse 변경 전체 (22개 파일, +3976/-0) |
| cortex.diff | b34c2b590340 .. 90087299230c | WO-15 hook 변경만 (ref 추출, profile_pipeline opt-in hook, test_info_gen hook) |
| cortex-pre-b34c2b5.diff | 44a2e44d .. b34c2b590340 | WO-12/13 변환기 본체 (p9000_testplan_items.c +1740, header, 변환 테스트) |
| cortex-full-from-44a2e44d.diff | 44a2e44d .. 90087299230c | 위 두 cortex diff의 합 |

- b34c2b590340은 이미 변환기(WO-12/13)를 포함하고 있다. cortex 기능 전체가 시작된 지점은 44a2e44d다.
- **cortex.diff만 적용하면 변환기 본체가 없어 빌드되지 않는다.**
- 사내 cortex에 testplan_items 코드가 전혀 없으면 **cortex-full-from-44a2e44d.diff**를 쓴다.
- 사내 cortex에 변환기 본체가 이미 있으면 cortex.diff(hook 변경)를 쓴다.
- diff는 모두 `git diff --binary <base> <head>`로 만들었고 제외한 파일은 없다.

### 4.1 기능 요약
**synapse**
- 중첩 경로 찾기: `<root>/<PRCSGROUP>/<PARTID>/<file_name>`을 먼저 보고, 없으면 `<root>/<PRCSGROUP>/<file_name>`을 본다.
- bundle 스키마 검사: admin POST에서 `testplan_items_bundle/1` 형식이 아니면 400 ERR_BAD_REQUEST, 맞으면 새로 저장 시 201, 같은 내용이 이미 있으면 200.
- 두 route(admin POST, artifact GET)는 router 생성 시 **항상 등록**된다. enabled=false이면 store가 연결되지 않고, 이 상태에서 호출하면 503 ERR_NOT_READY가 난다. 즉 "등록은 항상, 동작은 enabled일 때만"이다.
- 422 ERR_RULE_INVALID는 admin POST가 아니라 **query 경로**에서만 나온다 (4.2.3).

**cortex**
- test_info_gen 단계(run_profile_substages)에서 synapse 응답의 `data.context.testplan_items_ref`를 읽고, ref가 있으면 bundle을 받아 sha256을 확인한 뒤, profile_pipeline에서 그 bundle로 tplx를 만든다. ref가 없으면 기존 DCOP 경로 그대로다.

### 4.2 synapse 상세 변경 내역

#### 4.2.1 변경/추가 파일 (22개)
| 파일 | 상태 | 역할 |
|---|---|---|
| internal/testplanitems/validate.go | 신규 | bundle 형식 검증 (4.2.5) |
| internal/testplanitems/store.go | 신규 | 검증 후 compact JSON으로 sha256 기준 저장, 읽기 (4.2.6) |
| internal/testplanitems/source.go | 신규 | 중첩 경로 찾기: partid 파일 우선, 없으면 prcsgroup 파일 (4.2.4) |
| internal/config/config.go | 수정 | `[testplan_items]` 설정 구조체, 기본값, 검증 |
| configs/oracle.toml.example | 수정 | `[testplan_items]` 예시와 설명 주석 |
| internal/httpapi/testplan_items.go | 신규 | admin POST 저장, artifact GET 핸들러 |
| internal/httpapi/router.go | 수정 | 두 route 등록, `WithTestplanItems(store)` 추가 |
| internal/ledger/testplan_items.go | 신규 | query 시 prcsgroup 결정, 파일 조회, 오류 매핑 |
| internal/ledger/initial.go | 수정 | buildContextBundle에서 source가 연결됐을 때 ref를 채움 |
| internal/ledger/types.go | 수정 | Service에 source/required 필드, `WithTestplanItems(src, required)` 옵션 |
| internal/query/types.go | 수정 | ContextBundle에 `testplan_items_ref` (omitempty) 추가 |
| cmd/synapsed/main.go | 수정 | `buildTestplanItems(cfg)`로 store/source 생성, router와 ledger에 연결 |
| cmd/testplan-items-serve/main.go | 신규 | 로컬 검증용 서버 (127.0.0.1 전용, --addr, --root). 운영 배포 대상 아님 |
| internal/testplanitems/testdata/golden_bundle.json | 신규 | 테스트용 golden bundle (26 items, FET/RES_2W/RES_4W) |
| *_test.go 8개 | 신규 | 4.4.1 참고 |

#### 4.2.2 설정 키 (`[testplan_items]` TOML 블록)
| 키 | 타입 | 기본값 | 의미 |
|---|---|---|---|
| enabled | bool | false | true일 때만 source와 store를 만듦 |
| root | string | "/srv/testplan" (enabled이고 비어 있을 때) | testplan이 파일을 놓는 root. 절대 경로여야 함 |
| file_name | string | "testplan_items.json" | prcsgroup/partid 폴더 아래 파일 이름. 이름 규칙 검사 |
| store_root | string | "" (artifacts.root_path 사용) | 저장 위치. 둘 다 비면 기동 오류 |
| required | bool | false | 파일이 없을 때 false면 ref 생략, true면 404 |

- 설정은 TOML 파일로만 읽는다. 이 블록에 대한 환경 변수는 없다.
- enabled=false이면 root/file_name 검증을 건너뛴다.

#### 4.2.3 route와 상태 코드
| method | path | 동작 |
|---|---|---|
| POST | /api/v1/synapse/admin/testplan-items | body(최대 32 MiB)를 검증·저장하고 `{"testplan_items_ref":{...}}` 반환 |
| GET | /api/v1/synapse/artifacts/testplan-items/{sha256} | 저장된 compact JSON 반환. 헤더 Content-Type: application/json, X-Synapse-Testplan-Items-SHA256, X-Synapse-Testplan-Items-Encoding: identity |

admin POST / artifact GET:

| 상황 | HTTP | 코드 |
|---|---|---|
| POST 새로 저장 | 201 | - |
| POST 이미 같은 내용 저장됨 | 200 | - |
| POST 검증 실패 / JSON 문법 오류 / body 읽기 실패 | 400 | ERR_BAD_REQUEST |
| POST/GET method 불일치 | 405 | ERR_BAD_REQUEST |
| store가 연결되지 않음 (enabled=false) | 503 | ERR_NOT_READY (retryable) |
| GET sha 형식 오류 (64자 소문자 hex 아님) | 400 | ERR_BAD_REQUEST |
| GET 해당 sha 없음 | 404 | ERR_NOT_FOUND |
| 저장/읽기 내부 오류 | 500 | ERR_INTERNAL |

query 경로 (ledger):

| 상황 | HTTP | 코드 |
|---|---|---|
| 기능 꺼짐 (source 없음) | - | ref 없음, 오류 없음 |
| 파일 없음 + required=false | - | ref 생략 |
| 파일 없음 + required=true | 404 | ERR_LIVE_CONTEXT_MISSING |
| 이름 규칙 위반 또는 bundle 검증 실패 | 422 | ERR_RULE_INVALID |
| records의 prcsgroup이 모두 비었거나 서로 다름 | 422 | ERR_RULE_INVALID |
| 그 밖의 I/O 오류 | 503 | ERR_NOT_READY (retryable) |

- 단독 testplan_items/1 파일은 POST에서 400, finder 경로에서 422가 된다.

#### 4.2.4 중첩 경로 찾기와 prcsgroup 결정
- partid 파일 = `<root>/<PRCSGROUP>/<PARTID>/<file_name>`, prcsgroup 파일 = `<root>/<PRCSGROUP>/<file_name>`.
- partid 파일이 일반 파일이면 그것을 쓴다. 아니면 prcsgroup 파일을 본다. 판정은 Lstat이고 일반 파일만 인정한다.
- 둘 다 없으면 파일 없음.
- **partid 파일이 있는데 내용이 잘못되면 prcsgroup 파일로 넘어가지 않고 오류**다.
- 이름 안전성 검사: 빈 값, 128 byte 초과, 앞뒤 공백, 앞의 '.', '..' 포함, '/' 또는 '\\' 포함, 제어 문자를 거부한다. file_name, prcsgroup, partid 모두 검사한다.
- 파일 크기 상한 32 MiB.
- 파일 찾는 쪽은 drop 폴더에 아무것도 쓰지 않는다.
- prcsgroup은 records의 공통값이다. 모든 record의 값이 같고 비어 있지 않을 때만 쓴다. 값이 하나도 없거나 서로 다르면 422 ERR_RULE_INVALID.
- partid는 query의 masterPartid다.
- 성공하면 ref를 `data.context.testplan_items_ref`에 넣는다. ref 필드는 snapshot_token, uri, encoding, sha256이고, snapshot_token은 sha256과 같다. uri는 `/api/v1/synapse/artifacts/testplan-items/<sha256>`.

#### 4.2.5 bundle 검증
검증은 형식만 본다. 모르는 키와 disabled output은 허용하고, 값은 해석하지 않는다.
1. JSON 하나만 있어야 하고, 뒤에 값이 더 있으면 오류.
2. 최상위는 object이고 `schema`가 `testplan_items_bundle/1`.
3. `testplan_items`는 object이고 `schema`가 `testplan_items/1`. `items`는 비어 있지 않은 배열.
4. 각 item은 object, `item_key`는 문자열, `seq`는 정수, `outputs`는 배열.
5. 각 output은 object이고 `name`, `code`, `source_key`는 문자열, `enabled`는 bool.
6. `type_catalog`는 object이고 `schema`가 `type_catalog/1`, `types`는 object.

item의 다른 필드(dut_type, subtype, resolved_values 등)는 검사하지 않는다. 내용 검증은 cortex가 한다.

#### 4.2.6 저장과 sha256
- 검증한 뒤 compact JSON으로 만들고 그 결과의 sha256을 쓴다. 저장 경로는 `<store_root>/testplan_items/sha256/<앞 2자>/<sha>.json`. 임시 파일에 쓰고 rename한다.
- **ref의 sha256은 원본 파일의 sha256과 다른 것이 정상**이다. 저장 바이트는 공백이 빠진 compact JSON이기 때문이다. 12-15 13:06 실행에서 파일 sha는 f756cf67…, ref/GET sha는 972ba4c9…였고, GET 본문의 sha는 ref sha와 같았다.
- 같은 내용을 다시 넣으면 기존 파일을 그대로 쓰고 200을 돌려준다.

#### 4.2.7 synapse 주의점
- 두 route는 항상 등록되므로, 운영에서 admin POST가 인증 없이 열려 있는지 확인이 필요하다. 결정되지 않았다 (7절).
- cmd/testplan-items-serve는 로컬 검증용이며 운영 배포 대상이 아니다.

### 4.3 cortex 상세 변경 내역

#### 4.3.1 변경/추가 파일
b34c2b590340 .. 90087299230c (cortex.diff, 9개):

| 파일 | 역할 |
|---|---|
| plugins/cortex-production/include/cortex_production/p9000_testplan_items.h | `ref_from_response`, `to_build_input_text` 선언 추가 |
| plugins/cortex-production/include/cortex_production/prod_profile.h | profile 입력 구조체에 `testplan_items_raw`, `testplan_items_len` 추가 (기본 NULL/0 = 꺼짐) |
| plugins/cortex-production/src/p9000_testplan_items.c | ref 추출 함수, text 버전 변환 함수 추가. build input에 resolution_status/identity_source, mask_signatures, die_masks, manifest ref 문자열 추가 |
| plugins/cortex-production/src/profile_pipeline.c | opt-in hook: testplan_items_raw가 있으면 변환 결과를 build input으로 씀 |
| plugins/cortex-production/src/test_info_gen.c | run_profile_substages에서 응답의 ref를 읽고 받음 |
| tests/functional/run_functional.sh | 링크 대상에 p9000_testplan_items.o, http_client.o 추가 |
| tests/functional/test_production_p9000_artifact.c | 테스트 |
| tests/functional/test_production_profile_generate.c | 테스트 |
| tests/functional/test_production_run_orchestrator.c | 테스트 |

44a2e44d .. b34c2b590340 (cortex-pre-b34c2b5.diff, diff에서 확인한 5개): plugins/cortex-production/Makefile, p9000_testplan_items.h(+58), p9000_testplan_items.c(+1740, 변환기 본체), tests/functional/run_functional.sh, tests/functional/test_production_p9000_artifact.c(+503).
(dev_changes.md는 이 구간에 test_production_run_orchestrator.c(+91)도 있다고 적었지만, cortex-pre-b34c2b5.diff에는 그 파일이 없다. 이 파일은 cortex.diff에 있다. 파일 목록은 diff를 기준으로 한다.)

cortex-full-from-44a2e44d.diff: 위 파일들을 합친 10개.

#### 4.3.2 설정
- cortex 쪽에는 새 설정 키가 없다. 동작은 synapse 응답에 ref가 있는지로만 켜진다 (opt-in).
- 검증용 테스트에서만 환경 변수 `TESTPLAN_REF_SYNAPSE_URL`, `TESTPLAN_REF_CASE_DIR`를 쓴다. 둘 중 하나라도 없으면 HTTP 검증 case는 건너뛴다.

#### 4.3.3 test_info_gen hook (run_profile_substages)
- `prod_p9000_testplan_items_ref_from_response`가 `data.context.testplan_items_ref`를 찾는다.
  - 경로가 없으면 정상이고 ref는 없음. 기존 흐름 유지.
  - 있는데 object가 아니면 ERR_INVAL.
- ref가 있으면 `prod_p9000_testplan_items_fetch`로 받는다.
  - ref의 uri, encoding, sha256을 검사한다. encoding은 없거나 빈 문자열이거나 "identity"만 허용하고, 그 밖은 ERR_UNSUPPORTED. sha256은 64자 소문자 hex여야 한다.
  - GET timeout은 10000 ms.
  - 받은 본문의 sha256이 ref.sha256과 다르면 ERR_INVAL "testplan_items sha256 mismatch".
- 성공하면 `input.testplan_items_raw/len`에 넣는다.
- 실패하면 `TESTPLAN_ITEMS_FETCH_FAIL`로 stage가 실패한다. 기존 경로로 넘어가지 않는다.

#### 4.3.4 profile_pipeline opt-in hook
- `input->testplan_items_raw`가 있으면 `prod_p9000_testplan_items_to_build_input_text` 결과를 build input으로 쓴다. testplan 이름은 `build_framework_testplan_name`으로 만든다.
- 변환이 실패하면 실패 처리하고 DCOP 경로로 되돌아가지 않는다.
- raw가 없으면 기존 DCOP 기반 render를 그대로 쓴다.
- 결과는 `production/testplans/<profile_id>/groups/<testplan_group_id>/p9000_build_input.json`에 쓴다.

#### 4.3.5 변환 규칙
- 입력은 bundle 전체다. schema 3개(bundle, testplan_items, type_catalog)를 확인한다.
- seq는 정수이고 엄격히 증가해야 한다. 각 output의 enabled는 bool이어야 한다.
- enabled output이 하나도 없는 item은 건너뛴다. 전체에서 enabled output이 하나도 없으면 오류 "no enabled outputs: nothing to export".
- output의 name은 `<dut>~<code>`, group이 DEFAULT나 빈 값이 아니면 `<dut>~<code>_<group>`이어야 한다. 다르면 오류.
- 이름에는 백틱, 제어 문자를 쓸 수 없고, module/dut/code에는 '~'도 쓸 수 없다.
- **catalog 조회 (all-or-nothing):** item의 (dut_type, meas_code)로 `type_catalog.types[dut_type].measurements[meas_code]`를 찾는다. 없으면 오류이고, 항목 하나가 실패하면 변환 전체가 실패한다.
- **pin_keys 사용, pin_order 무시:** 핀은 measurement의 `pin_keys` 순서로만 쓴다. type의 `pin_order`는 읽지 않는다. 그래서 VRAMP.STAIRVBD(pin_keys 2개, pin_order 3개)는 오류 없이 RAMP_PIN, BASE_PIN만 나온다 (12-15 13:06 확인). 2.7의 차이는 cortex에서 오류가 아니다.
- pin_keys에 있는 키가 resolved_values에 없으면 오류 "missing pin value". 핀 값은 문자열 또는 정수여야 한다.
- 핀이 아닌 값은 catalog params의 type(REAL, INTEGER, STRING, NUM_STRING)에 따라 쓴다. catalog에 없는 키는 STRING으로 취급한다.
- 숫자는 `%.15g`로 문자열화한다. 입력의 1.0과 1은 둘 다 `1`로 나온다.
- subtype은 읽지 않는다.
- catalog의 모르는 키(예: measurement의 `pack`)는 무시한다.

#### 4.3.6 하드코딩 값 (주의)
| 값 | 내용 |
|---|---|
| tgroup_key "TG_STD_1" | 모든 group에 같은 값 |
| die {"x":10,"y":20}, site "STD-1" | dies, execution_groups.dies, die_masks에 고정 |
| 기본 variant/execution group/mask/profile/flatzone | v001, eg001, mask001, p001, bottom (opts가 비었을 때) |
| design 값 | ref_die (5,4), step_pitch/chip_size (26000,33000), wafer 300000 um |
| module 좌표 | (11111, 22222) |
| probe | probe_card CARD_A, tester P9000, pad_channel_map 고정 |

testplan_items에는 tgroup, die, site 정보가 없어서 모든 항목이 같은 고정값을 받는다. 초안은 golden 샘플과 맞추기 위한 고정값이다. 실제 값이 제품마다 다르다면 어디서 가져올지 사내 쪽에서 정해야 한다 (7절).

### 4.4 테스트와 합격 기준

#### 4.4.1 synapse 추가 테스트
- cmd/synapsed/testplan_items_wire_test.go: TestWireFixtureTestplanItemsDisabled, TestWireFixtureTestplanItemsStoreAndRead, TestBuildTestplanItemsDisabled, TestBuildTestplanItemsRequiresStoreRoot, TestBuildTestplanItemsExplicitStoreRoot, TestBuildTestplanItemsArtifactsRootFallback
- internal/config/config_testplan_items_test.go: TestLoadTestplanItemsDisabledDefaults, TestLoadTestplanItemsEnabledDefaults, TestLoadTestplanItemsCustomFileName, TestLoadTestplanItemsRejectsRelativeRoot, TestLoadTestplanItemsFileNameValidation, TestLoadTestplanItemsAllKeys
- internal/httpapi/testplan_items_test.go: TestTestplanItemsStoreAndRead, TestTestplanItemsRequestErrors, TestTestplanItemsNotWired, TestTestplanItemsRouteDoesNotCaptureP9000Artifacts
- internal/ledger/testplan_items_test.go: TestLoadTestplanItemsRefNilSource, TestLoadTestplanItemsRefPartidFile, TestLoadTestplanItemsRefPrefersPartidFile, TestLoadTestplanItemsRefPrcsgroupFallback, TestLoadTestplanItemsRefMissingOptional, TestLoadTestplanItemsRefMissingRequired, TestLoadTestplanItemsRefMixedPrcsgroup, TestLoadTestplanItemsRefSomePrcsgroupMissing, TestLoadTestplanItemsRefNoPrcsgroup, TestLoadTestplanItemsRefInvalidPartidFileDoesNotFallBack, TestLoadTestplanItemsRefBadPartidName
- internal/query/testplan_items_ref_test.go: TestContextBundleTestplanItemsRefOmittedWhenNil, TestContextBundleTestplanItemsRefFields
- internal/testplanitems/source_test.go: TestSourceResolvePartidFile, TestSourceResolvePrefersPartidFile, TestSourceResolvePrcsgroupFallback, TestSourceResolveNotFound, TestSourceResolveInvalidPartidDoesNotFallBack, TestSourceResolveCustomFileName, TestSourceResolveRejectsBadNames, TestSourceResolveRejectsTraversalOutsideRoot, TestSourceResolveDoesNotWriteUnderRoot
- internal/testplanitems/store_test.go: TestStorePutRead, TestStoreGoldenBundle, TestStoreReadRejectsInvalidSHA, TestStoreReadUnknownSHA, TestStorePutCancelledContext
- internal/testplanitems/validate_test.go: TestValidateRejectsInvalidShapes, TestValidateGoldenBundle, TestValidateAllowsUnknownKeys

- 실행 (repo root): `GOFLAGS=-mod=vendor go test -count=1 ./...`
- 합격 기준: rc 0, 53개 패키지 ok.
- 새 입력으로 확인: 저장소 **복사본**에서 `internal/testplanitems/testdata/golden_bundle.json`을 새 bundle로 바꾸고 testplanitems, ledger, httpapi, query, config, synapsed 패키지 테스트를 돌린다. 12-15 13:06 결과는 rc 0, PASS 159, FAIL 0. 원본 저장소는 바꾸지 않는다.

#### 4.4.2 cortex 추가/변경 테스트
- test_production_p9000_artifact.c: test_testplan_items_success_and_tplx_types, test_testplan_items_one_output_disabled, test_testplan_items_middle_item_disabled, test_testplan_items_all_outputs_disabled, test_testplan_items_validation_errors, test_testplan_items_duplicate_output_name_accepted, test_testplan_items_string_expression_is_verbatim, test_testplan_items_ref_from_response, test_testplan_items_to_build_input_text, test_testplan_items_fetch_with_fake_get, test_testplan_items_http_verify_cases (환경 변수가 있을 때만 동작)
- test_production_profile_generate.c: test_generate_with_testplan_items_bundle, test_generate_testplan_items_bad_seq_does_not_fall_back, 기본값이 꺼짐인지 확인하는 테스트
- test_production_run_orchestrator.c: test_testplan_items_fetch_failure_fails_stage

실행 순서 (cortex repo root, pinesky-lib가 ../pinesky-lib에 있어야 함):
1. `make -j8 plugins`
2. `make -j8 framework-client` (반드시 run_functional 전에. 빠뜨리면 test_cx_run_lifecycle이 라이브러리 없음으로 컴파일 실패)
3. `bash tests/functional/run_functional.sh`

합격 기준: run_functional 74/74 passed, rc 0. 그중 test_production_p9000_artifact, test_production_profile_generate, test_production_run_orchestrator는 PASS.

#### 4.4.3 golden 비교 (verify-v2)
- 시험 폴더의 verify-v2 스크립트를 경로만 바꿔 쓴 것으로, synapse의 testplan-items-serve를 띄우고 cortex 테스트를 돌린 뒤 tplx를 golden과 비교한다.
- 결과: OVERALL PASS, C1 26/26, C2 26/26, C3 25/25.
- 스크립트와 비교 도구는 repo 밖의 시험 도구라 사내 repo에는 없을 수 있다.

#### 4.4.4 v20 bundle 입력 (12-15 13:06 실행)
- 입력: testplan_items_bundle.json, 85,917 B, sha256 f756cf67…3e38, 39 items, type 16개, measurement 24개.
- synapse admin POST: HTTP 201.
- cortex 변환: 전체 bundle rc 0, tplx 39행. 항목별 변환 39/39 rc 0. 실패 0.

### 4.5 적용 순서
1. 사내 synapse/cortex의 현재 base를 확인한다. cortex는 변환기(WO-12/13)가 이미 있는지 보고, 없으면 cortex-full-from-44a2e44d.diff를 기준으로 한다.
2. synapse: 새 패키지 internal/testplanitems(validate, store, source)와 testdata를 먼저 넣고, config, httpapi, ledger/query, cmd/synapsed 순서로 연결한다. `go test ./...`로 확인한다.
3. cortex: 변환기 본체와 header, Makefile/run_functional.sh 링크를 넣고, 그다음 ref_from_response/to_build_input_text, profile_pipeline hook, test_info_gen hook 순서로 넣는다. `make plugins`, `make framework-client`, `run_functional.sh`로 확인한다.
4. diff가 깨끗이 적용되지 않으면 줄 번호가 아니라 함수 이름과 주변 코드로 위치를 찾는다. 충돌을 임의로 해결하지 말고 기록한다.
5. 통합 확인: testplan이 놓는 파일이 bundle 형식인지, type_catalog에 모든 (dut_type, meas_code)가 있는지 확인한다.
6. 운영 연결(enabled=true, 실제 경로, POST 인증)과 push는 별도 승인 사항이다.

### 4.6 알려진 제약
- drop 파일은 bundle이어야 한다. 단독 testplan_items/1 파일은 거부된다.
- 변환은 all-or-nothing이다. catalog에 (dut_type, meas_code) 하나라도 없으면 전체가 실패한다.
- catalog의 pin_keys에 있는 핀 값이 비어 있으면 전체가 실패한다.
- TG_STD_1, die, site 등은 고정값이다 (4.3.6).

---

## 5. 완료 기준

아래를 모두 만족해야 완료다.
1. synapse 테스트가 통과한다 (`GOFLAGS=-mod=vendor go test -count=1 ./...`, rc 0, 53개 패키지 ok).
2. bundle을 POST하면 201이 나오고(같은 내용이 이미 있으면 200), GET으로 받은 내용이 올린 bundle과 같다. GET 내용의 sha256은 ref의 sha256과 같아야 한다. 원본 파일의 sha256과는 다를 수 있다 (4.2.6).
3. cortex가 v20 bundle의 39항목을 tplx로 변환하고 rc 0이다. tplx 출력은 143개다. cortex 기능 테스트는 `make -j8 plugins`, `make -j8 framework-client`, `bash tests/functional/run_functional.sh` 순서로 돌려 74/74 passed, rc 0이어야 한다.
4. 기존 golden 비교가 통과한다.
5. 기능이 꺼진 기본 상태(enabled=false)에서 기존 동작이 바뀌지 않는다.

---

## 6. 하지 말 것
- 기능을 기본으로 켜지 않는다 (enabled, required 기본값은 false 유지).
- 기존 동작을 바꾸지 않는다.
- 비밀값(토큰, 키, 비밀번호)을 코드나 설정 예시에 넣지 않는다.
- root와 파일 이름을 코드에 고정하지 않는다 (설정값).
- diff 충돌을 임의로 해결하지 않는다. 기록하고 보고한다.
- 7절의 "사내 쪽에서 정할 것"을 임의로 정하지 않는다.
- 핀 미정 항목을 bundle에 넣지 않는다.

---

## 7. 사내 쪽에서 정할 것
아래 두 가지는 아직 정해지지 않았다. **LLM은 이 둘을 임의로 정하지 말고, 지금 코드의 상태를 그대로 두고 "사내 결정 필요"로 표시해 둔다.**
1. 운영에서 admin POST(`/api/v1/synapse/admin/testplan-items`)를 인증 없이 열어도 되는지. 두 route는 항상 등록되고, enabled일 때 store가 연결되면 동작한다.
2. 하드코딩된 TG_STD_1, die {"x":10,"y":20}, site "STD-1" 같은 고정값을 실제로 어디서 가져올지 (설정, design 정보, synapse context 등).

---

## 8. 함께 주는 파일
| 파일 | 크기 | sha256 | 내용 |
|---|---|---|---|
| dev_changes.md | 29,369 B | b33e46e5ab6907a4ac468aed7998ec71cceb3bd473d3061cd75765059fedfde7 | Dev 변경 명세 원문 |
| synapse.diff | 132,093 B | c744eded32cfc9ea7f2c78fa5bc1c3cb51413f20b10693cde49bdf2349e6c7ac | synapse 변경 (cf2bf4a99abd..0f2189328b2a) |
| cortex.diff | 43,780 B | d15f294a626fcb9b1cbd1e8777a001885baaa94a1c4ddca750b79cba2572ddb4 | cortex hook 변경 (b34c2b590340..90087299230c) |
| cortex-pre-b34c2b5.diff | 96,060 B | 0f90b14131aeebfd97848ee9a639ddb054a2552d9de08c666d4c163cf1c79813 | cortex 변환기 본체 (44a2e44d..b34c2b590340) |
| cortex-full-from-44a2e44d.diff | 133,876 B | 2c024d066f495612dd5e65bc339f33e0c87942d207fa3698bcf7e67d53f7bb6e | cortex 전체 변경 (44a2e44d..90087299230c) |

이 문서 자신의 sha256은 목록에 넣지 않는다 (자기 자신을 적으면 값이 바뀌기 때문).
