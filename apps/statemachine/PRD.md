# NAND State Machine System Spec

## 목적/범위/비범위
### 목적
- 상태 머신 자체만 분석하여 dead end/도달성 검증과 GUI 기반 관리 체계를 제공한다.

### 범위
- 의미론 모델(A/B/C) 비교 후 A를 기본, B를 보완으로 선택한다.
- Rule/DSL 기반 명세, Streamlit GUI, 검증 엔진 설계를 포함한다.

## 문제 정의 및 요구사항 정리
### 문제 정의
- 독립 시스템으로 시간 기반 상태 머신을 모델링/시뮬레이션/검증한다.
- 기본 전이 정의는 `(current_state, operation) -> next_state`이다.
- 출력은 상태만 다루며 Mealy/Moore 출력 개념은 포함하지 않는다.

### 규모 및 입력 구성
- state/operation 수는 `config/states.txt`, `config/operations.txt`에 따라 가변이다.
- operation 카테고리는 `config/operation_op_base.csv`를 사용하며 컬럼은
  `operation,op_base`이고 one-to-one 매핑이다.

### 상태 공간 및 제약
- 상태 공간은 logic state와 독립 flag/state type의 조합으로 구성된다.
- flag는 별도 제약 레이어로 사용하며 전이 가능/불가를 결정한다.

### 시간 의미론 및 자동 전이
- 시간은 상태 진입 시점부터 누적되며 us 단위 실수 입력을 허용한다.
- 자동 전이는 operation 입력이 없는 상태에서만 발생한다.
- 시간 점프 입력 Δt로 여러 자동 전이를 연쇄 처리할 수 있다.
- 중간 상태는 관측될 수도 있고 건너뛸 수도 있다.
- operation 입력은 정의된 경우 즉시 전이하며, 자동 전이 중지/리셋은 reset/suspend 외 없다.
- 자동 전이 체인은 순환이 없다고 가정한다.
- duration은 상태별 고정값이며 필요 시 flag 조건을 포함한다.
- 시간 비교는 지정된 정밀도 스케일로 양자화한 뒤 정수 비교로 수행한다.
  기본 정밀도는 0.001us이며 구현에서 설정 가능하다.

### 검증 정의
- dead end는 operation 전이가 없는 상태로 정의한다(자동 전이만 있는 경우는 제외).
- 목표 상태 도달성은 logic state 기준이며 시간 입력은 외부 입력으로 취급한다.
- 검증 목적은 dead end 탐지 및 목표 상태 도달성의 정확한 증명이다.

### GUI 요구 개요
- 대규모 state×operation 정의를 GUI로 검토/관리한다.

## 의미론 모델 대안 비교 및 추천
### 비교 기준
- 상태 정의 방식
- 시간/자동 전이 처리 방식
- 시간 점프 처리 방법
- dead end/도달성 검증 영향
- 상태 공간 증가 특성
- 장단점 및 적합성 (우선순위: 검증 편의성 > 정확성 > 구현 난이도)

### A. Explicit Timer Event Model (기본)
- 상태 정의: `logic_state` + 독립 flag 조합, 시간은 상태에 포함하지 않음
- 시간/자동 전이 처리: 외부 입력으로 `time_advance(Δt)`를 제공하면 시뮬레이터가 내부
  `timeout_k` 이벤트를 발생시켜 `(state, timeout_k) -> next_state`로 전이
- 시간 점프 처리: Δt 동안 누적 duration을 소모하며 자동 전이 체인을 순차 처리한다.
  결과적으로 중간 상태가 관측될 수도 있고 최종 상태만 관측될 수도 있으나, 의미론상 동일하다.
- 도달성 영향: logic state 기준이며 시간 입력은 operation과 분리된 외부 입력으로 취급한다.
- 상태 공간 증가: 상태 수 증가는 없고, 자동 전이 수만큼 전이 수가 증가한다.
- 장점: 검증 친화적이며(이벤트 기반), 상태 폭발을 억제하고 구현이 단순하다.
- 단점: 특정 시점 도달성 같은 시간 정밀 성질은 별도 분석 모드가 필요하다.

### B. Extended State + Absolute Time Accumulation (보완)
- 상태 정의: `(logic_state, elapsed_time)`로 확장하여 us 정밀도를 유지한다.
- 시간/자동 전이 처리: `time_advance(Δt)`로 elapsed_time을 증가시키고,
  임계치를 넘으면 자동 전이를 연쇄로 수행한다.
- 시간 점프 처리: Δt가 여러 duration을 초과하는 경우 여러 자동 전이를 연속 통과한다.
- 도달성 영향: 판정은 logic_state 기준을 유지하되, 필요 시 시간 제약을 함께 분석한다.
- 상태 공간 증가: 시간 상한이 없으면 이론상 무한이다. 분석 목적 상한을 두면 예:
  100 states × 10,000us = 1,000,000 상태.
- 장점: “정확한 시간(us)” 기반의 정밀 분석이 가능하다.
- 단점: 상태 폭발이 크며 상한 설정이 필요하다(버킷화는 요구사항상 배제).
- 활용: A 기반 검증 결과를 보완하는 정밀 분석 모드로 제한한다.

### C. Hierarchical / Phase-based Auto-transition
- 상태 정의: 상위 logic_state 내부에 자동 전이 체인을 phase로 부착한다.
- 시간 점프 처리: phase index를 계산해 즉시 점프한다.
- 상태 공간: 명시적 증가 없음.
- 단점: 검증 엔진에서는 결국 phase를 전개해야 하므로 A 대비 이점이 제한적이다.
  시간 점프 처리와 도달성 판정이 구현 세부에 의존한다.
- 평가: 검증 편의성 우선 기준에서 비선택.

### 추천 및 결론
- 기본 의미론: A를 채택한다. (검증 편의성 최우선, 시간 입력은 외부 입력으로 처리)
- 보완 분석: B를 선택적으로 사용한다. (정확한 시간 기반 검증 필요 시)
- 비선택: C는 전개/검증 단계에서 이점이 작아 제외한다.

## 선택 모델 + 구현 전략 조합 설계
### 조합 전략 요약
- Spec 단일 소스는 Rule/DSL로 둔다. GUI/CSV는 파생 결과를 저장하며 DSL을 갱신한다.
- 규칙 우선순위는 `카테고리 규칙 < state override < 추가 override` 순서다.
  충돌 시 GUI에서 Conflict로 표시하고 컴파일 단계에서 실패 처리한다.
- flag는 별도 제약 레이어로 분리한다. 전이 정의는 유지하되 제약이 false이면
  해당 전이는 런타임/검증에서 불가로 판단한다.
- 자동 전이 duration은 `logic_state + flag 조건` 조합으로 정의 가능하게 한다.
- 컴파일 파이프라인: Spec(DSL) → Normalized Rules → Expanded Graph(A) → CSV edge list
- B 모델(시간 확장)은 선택 모드로 둔다. 기본 검증/시뮬레이션은 A만 수행한다.
- GUI 매트릭스는 전개된 state×operation 셀에 정의 출처 메타
  (Defined/Overridden/Conflict/Undefined)를 함께 표시한다.
- CSV 라운드트립은 전개된 매트릭스를 export/import하여 override로 재구성한다.
- 컴파일 단계에서 누락 state/op/op_base, override 충돌, constraint 모순을 검사한다.
- state/operation/flag 목록은 config 파일에서 로드하고 DSL은 참조만 유지한다.

## 데이터 구조 및 파일 포맷 정의
### 입력/출력 파일 표
| 구분 | 파일 | 컬럼/포맷 | 설명 | 생성 단계 |
| --- | --- | --- | --- | --- |
| 입력 | `config/operations.txt` | line-delimited | operation 목록(한 줄에 하나) | 입력 |
| 입력 | `config/states.txt` | line-delimited | logic state 목록(한 줄에 하나) | 입력 |
| 입력 | `config/operation_op_base.csv` | `operation,op_base` | operation category 목록 | 입력 |
| 입력 | `config/flags.yaml` | YAML | flag 정의(기본) | 입력 |
| 입력 | `config/spec.yaml` | YAML | Rule/DSL 본문(규칙/예외/제약/자동 전이 포함) | 입력 |
| 출력 | `<out_dir>/expanded_graph.csv` | `src_state,op,dst_state,source,op_base,duration_us` | 전개 그래프 edge list | 컴파일 |
| 출력 | `<out_dir>/transition_matrix.csv` | `state,op,next_state,source` | CSV round-trip용 전개 매트릭스 | GUI/컴파일 |
| 출력 | `<out_dir>/dead_end_report.csv` | `state` | dead end 목록 | 검증 |
| 출력 | `<out_dir>/unreachable_states.csv` | `state` | 도달 불가 상태 목록 | 검증 |
| 출력 | `<out_dir>/unreachable_evidence.csv` | `target_state,evidence_type,source_state,event_type,event_value,detail` | 도달 불가 증거 목록 | 검증 |

### 출력 디렉터리
- 출력 파일은 `<out_dir>` 하위에 생성하며 기본값은 `out/`이다.

### 입력 파일 예시(컨셉)
`config/operations.txt`:
```
OP_READ
OP_CACHE_READ
OP_PROGRAM
```

`config/states.txt`:
```
ST_IDLE
ST_READ_READY
ST_PROG_BUSY
```

### operations.txt / states.txt 파싱 규칙
- UTF-8 텍스트, 한 줄에 하나의 항목을 정의한다.
- 각 줄은 양끝 공백을 trim한다.
- 빈 줄과 `#`로 시작하는 주석 줄은 무시한다.
- 중복 항목은 오류로 처리한다.

### 상태 식별자 표현
- CSV의 `state`, `src_state`, `dst_state`, `next_state`는 expanded state id로 표현한다.
- 표기 형식: `LOGIC_STATE{flag1=value1,flag2=value2}` (flag는 정렬된 키 순서).

### transition_matrix.csv source 규칙
- `source`는 전이 출처 규칙의 고정 enum 리스트이며 쉼표로 구분한다.
- 허용 값: `category`, `state_override`, `extra_override`, `conflict`, `undefined`
- `source`는 해당 셀에서 매칭된 규칙들을 모두 포함한다.
- `next_state`는 우선순위 규칙으로 결정된 결과를 기록한다.
- 충돌로 결정할 수 없는 경우 `source`에 `conflict`를 포함하고 `next_state`는 비운다.

### config/spec.yaml 스키마(요약)
- `schema_version`: 포맷 버전
- `categories`: operation category별 기본 규칙
- `state_overrides`: state 단위 예외 규칙
- `extra_overrides`: 추가 override(최우선)
- `constraints`: 상태/operation/flag 조건 기반 제약
- `flag_transitions`: flag 전이 규칙
- `auto_transitions`: 자동 전이(duration) 규칙

예시:
```yaml
schema_version: 1
categories:
  - op_base: READ
    next_state: ST_READ_READY
  - op_base: ERASE
    next_state: ST_ERASE_READY
state_overrides:
  - state: ST_SUSPEND
    op: OP_RESUME
    next_state: ST_RESUMING
extra_overrides:
  - state: ST_ERR
    op: OP_RESET
    next_state: ST_IDLE
constraints:
  - when:
      state: ST_READ_READY
      flags:
        cache_read: false
    allow: false
flag_transitions:
  - name: cache_read
    state: ST_READ_READY
    op: OP_CACHE_READ
    from: false
    to: true
  - name: pgm
    state: "*"
    op: PROG
    from: false
    to: true
auto_transitions:
  ST_WAIT:
    - duration_us: 5.0
      next_state: ST_READY
  ST_READY:
    - duration_us: 3.0
      next_state: ST_ACTIVE
      when_flags:
        pgm: false
```

### config/flags.yaml 스키마(요약)
- `flags`: `{name, values, default, description}` 목록
- `config/flags.yaml`은 다른 입력 파일 의존성을 피하기 위해 기본 정의만 포함한다.

예시:
```yaml
flags:
  - name: cache_read
    values: [true, false]
    default: false
```

### 참조 무결성 규칙
- `config/spec.yaml`에서 참조되는 operation은 `config/operations.txt`에 존재해야 한다.
- `config/spec.yaml`에서 참조되는 op_base는 `config/operation_op_base.csv`에 존재해야 한다.
- `config/spec.yaml`에서 참조되는 state는 `config/states.txt`에 존재해야 한다.

### 자동 전이 정의 예시(컨셉)
- `auto_transitions` 아래에 `state`별 체인을 선언한다.
- duration은 us 단위 고정값이며, 필요 시 flag 조건별로 분기한다.

### 제약 레이어 표현
- 제약 레이어는 `config/spec.yaml`의 `constraints`로 정의한다.
- flag 전이 규칙은 `config/spec.yaml`의 `flag_transitions`로 정의한다.
- `config/flags.yaml`은 flag 기본 정의만 포함한다.
- 전이는 정의되어 있더라도 제약이 false이면 런타임/검증에서 불가 처리한다.

### flag_transitions 적용 규칙
- flag_transitions는 전이 전 상태(`state`) 기준으로 적용한다.
- `op`가 operation 이름이면 직접 매칭한다.
- `op`가 op_base이면 `config/operation_op_base.csv` 매핑으로 변환 후 매칭한다.
- 하나의 입력에 여러 규칙이 매칭되면 전이 전 flag 상태 스냅샷을 기준으로 평가한다.
- 충돌이 발생하면 오류로 처리하고 전개/시뮬레이션을 중단한다.

### Expanded Graph CSV edge list
- 컬럼: `src_state, op, dst_state, source, op_base, duration_us`
- `op`는 operation 이름 또는 `__AUTO__`(자동 전이)를 사용한다.
- `source`는 `category|state_override|extra_override|auto` 중 하나다.
- `op_base`는 operation 전이만 채운다(자동 전이는 비움).
- `duration_us`는 자동 전이만 채운다(작동 전이는 비움).

### CSV round-trip 규칙
- 전개된 매트릭스 export 파일은 `<out_dir>/transition_matrix.csv`를 사용한다.
- 전개된 매트릭스 import는 override로 재구성한다.
- `source`에 `conflict`가 있거나 `next_state`가 비어 있으면 import는 실패 처리한다.
- 원본 규칙 보존이 필요하면 별도 export 옵션으로 분리한다.

### conflict 처리 정책
- GUI는 conflict 상태를 표시하되, 해소 편집은 `config/spec.yaml` 직접 수정으로 안내한다.

### 도달 불가 증거 CSV
- `evidence_type`은 `blocked_transition` 또는 `no_incoming_from_reachable`이다.
- `source_state`는 `blocked_transition`인 경우에만 채운다.
- `event_type`은 `op` 또는 `time`이며 `event_value`는 operation 이름 또는 Δt(us) 실수다.
- `detail`은 원인 요약 문자열이며 비워둘 수 있다.

## 시뮬레이션/검증 엔진 아키텍처
### 엔진 개요
- 이벤트 드리븐 시뮬레이터로 `op` 입력과 `time_advance(Δt)`를 외부 입력으로 처리한다.
- 자동 전이 duration 경계에 정확히 도달하면 즉시 전이한다.
- 검증은 A 모델 기반 전개 그래프에서만 수행하며 B는 선택 모드로 둔다.

### 검증 범위
- dead end: operation 전이가 없는 상태를 탐지한다.
- 도달성: 단일 시작 state에서 목표 logic state 집합 도달 여부를 판정한다.

### 전개/검증 파이프라인
- DSL → 규칙 정규화 → 전개 그래프(A) → 검증

### 결과 출력
- CSV 리포트로 출력한다.
- dead end 목록, 도달 불가 상태 목록, 도달 불가 증거 목록을 포함한다.

### 시뮬레이션 로그
- 자동 전이 연쇄와 시간 점프 결과를 단계별로 기록한다.

### 성능/메모리
- 상한/샘플링은 구현 단계에서 실험적으로 조정한다.

## GUI(Streamlit) 설계
### 화면 구성
- Matrix / Rule / Simulation / Verification 4개 탭으로 구성한다.

### Matrix View
- 전체 100×300을 한 화면에서 스크롤로 제공한다.
- 별도 필터/검색/그룹 패널을 제공한다.
- 셀 상태 색상 범례는 고정(Defined/Undefined/Overridden/Conflict)이다.
- 셀 클릭 시 상세 패널에서 적용 규칙, override 출처, constraint 결과를 보여준다.

### Rule View
- 카테고리 규칙, state override, 추가 override를 한 화면에서 편집한다.
- 충돌 발생 시 UI에서 강조하고 우선순위 충돌 원인을 설명한다.
- conflict 해소는 `config/spec.yaml` 직접 편집으로 유도한다.

### Simulation View
- operation 선택과 시간 입력(Δt)을 동시에 제공한다.
- 자동 전이 연쇄 및 시간 점프 결과를 로그로 표시한다.

### Verification View
- dead end 목록과 도달 불가 목록을 표시한다.
- 도달 불가 증거 목록을 함께 표시한다.
- CSV 다운로드를 제공한다.

### 성능 대응
- 페이지네이션/서브셋 렌더링을 허용한다.
- 필터 결과만 렌더링하는 옵션을 둔다.

### 저장/로드
- `config/spec.yaml` 및 `config/*`를 직접 read/write 한다.

### 사전체크 워크플로우
- GUI가 `config/spec.yaml`을 로드하기 전에 `config/operations.txt`,
  `config/states.txt`, `config/operation_op_base.csv`를 먼저 로드한다.
- spec 내 참조(operation/op_base/state)를 추출하고 입력 목록과 비교한다.
- 누락 항목이 있으면 사전체크 리포트를 표시하고 편집/검증/내보내기를
  해결 전까지 차단한다. 해결 방법은 config 업데이트 또는 spec 수정이다.

## MVP 범위 및 단계별 로드맵
### 1단계 (MVP)
- Matrix View + Rule View 제공
- dead end 탐지 기능 제공
- CSV round-trip 지원
- `config/spec.yaml` 저장/로드
- 전개 그래프(Expanded Graph CSV edge list) 생성
- dead end 리포트 CSV 생성

### 2단계
- Simulation View + Verification View(도달성) 추가
- A 모델 기반 검증 엔진 고도화(도달 불가 증거 출력)
- B 모델(시간 확장) 선택 모드 제공

### 3단계
- 성능 최적화(필터 렌더링/페이지네이션 개선)
- 제약 레이어 고급 기능(복잡한 flag 조합, 정합성 검사 강화)

### 단계별 검증 기준
- 각 단계 완료 시 CSV 리포트 생성 확인

## 리스크/미결정 사항
### 리스크
- 상태 공간 폭발: flag 조합 및 B 모델 선택 시 급격한 증가 가능성
- 시간 입력 실수 처리: 부동소수 오차로 경계 판정 오류 위험
- 규칙 충돌/모순: override/constraint 충돌 시 편집 난이도 증가
- 자동 전이 체인 검증: 순환 없음 가정이 깨지면 무한 루프 위험
