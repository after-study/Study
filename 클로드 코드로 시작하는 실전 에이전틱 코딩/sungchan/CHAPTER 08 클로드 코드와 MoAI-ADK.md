# CHAPTER 08 클로드 코드와 MoAI-ADK

AI 코딩의 구조적 문제(맥락 유실, 품질 비결정성, 기존 코드 파괴, 유지보수 불가능)를 해결하기 위해 설계된 MoAI-ADK를 소개한다. 설치·초기화 방법, CLAUDE.md와 에이전트 시스템의 자동화, TDD/DDD 자동 적용, 에이전트 간 협업 방식을 순서대로 다룬다.

## 8-1 하네스 엔지니어링과 MoAI-ADK (257)

### 바이브 코딩의 구조적 문제 (257)

바이브 코딩(안드레이 카파시, 2025년 2월)은 AI가 생성한 코드를 검토·편집 없이 실행 결과만으로 평가하는 방식이다. 설계도 없이 집을 짓는 것과 같아서, 규모가 커지면 다음 문제가 드러난다.

- **맥락 유실**: 세션 기반 기억이라 새 세션에서 이전 결정을 잊는다.
- **품질 비결정성**: 같은 요청도 매번 다른 코드가 나온다. (LLM 5종 대상 연구에서 생성 코드 절반가량이 보안 취약점 포함)
- **기존 코드 파괴**: 부분 수정 요청이 관련 없는 코드까지 건드려 다른 기능을 깨뜨린다.
- **유지보수 불가능**: AI가 재사용 대신 매번 새 코드를 생성해 중복·기술 부채가 누적된다. (GitClear 연구)

카파시 본인도 2025년 10월 "AI 에이전트가 잘 작동하지 않았다"며 최신 프로젝트 nanochat을 전부 손으로 작성했다고 밝혔다. 바이브 코딩은 프로토타이핑엔 유용하지만 프로덕션 방법론은 아니라는 뜻이다.

```mermaid
flowchart TD
    A[모호한 자연어 요청] --> B[AI가 코드 생성]
    B --> C[검토 없이 수락]
    C --> D[기술 부채 축적]
    D --> E[맥락 유실로 재현 불가]
    D --> F[버그 및 취약점 발생]
    F --> G[품질 비결정성]
    F --> H[급한 패치 작업]
    H --> I[유지보수 비용 급증]
    H -.반복.-> A
```

### 에이전트 하네스, MoAI-ADK 3대 원칙 (259)

MoAI-ADK는 클로드 코드 위에서 에이전트 군단을 운용하는 Agent Development Kit로, 세 가지 원칙으로 위 문제를 해결하는 **에이전트 하네스**다.

- **SDD**(Spec-Driven Development): 코드 작성 전 SPEC 문서(EARS 형식)를 먼저 완성. 세션이 끊겨도 SPEC만 있으면 이어서 작업 가능 → **맥락 유실** 해결
- **TDD/DDD 이진 방법론**: 신규 프로젝트는 TDD, 기존 프로젝트는 DDD 적용 → **기존 코드 파괴·유지보수 불가** 해결
- **TRUST-5 품질 프레임워크**: Tested·Readable·Unified·Secured·Trackable 다섯 기준 → **품질 비결정성** 해결

```mermaid
flowchart LR
    subgraph P[바이브 코딩의 문제]
        P1[맥락 유실]
        P2[기존 코드 파괴]
        P3[유지보수 불가]
        P4[품질 비결정성]
    end
    subgraph S[MoAI-ADK 원칙]
        S1[SDD 명세 기반 개발]
        S2[TDD/DDD 이진 선택]
        S3["TRUST-5 품질 프레임워크"]
    end
    P1 -->|SPEC으로 맥락 영구 보존| S1
    P2 -->|특성화 테스트로 기존 동작 보호| S2
    P3 -->|점진적 개선·테스트 우선| S2
    P4 -->|품질 게이트 자동 검증| S3
```

세 원칙은 결합할 때 시너지를 낸다: SPEC이 명확해야 테스트를 설계하고, 테스트가 있어야 안전하게 리팩터링하며, TRUST-5가 전 과정 품질을 보장한다.

### 하네스 엔지니어링 (261)

AI가 직접 코드를 쓰게 하는 대신, **올바르게 작동할 수밖에 없는 환경**을 설계하는 것이 하네스 엔지니어링이다. 핵심은 실수의 재발을 구조적으로 차단하는 것이며, 두 가지로 구현된다.

- **알고리즘적 프롬프팅 정형화**: CLAUDE.md·.claude/rules에 실제 오작동 사례 기반 규칙 명시
- **검증 도구 직접 제작**: 스크립트·린터 등으로 작업 완료 여부를 명확히 판별

개발자는 "무엇을 할지 지시"하는 역할에서 "AI가 스스로 검증하는 환경을 설계"하는 역할로 바뀐다. 하네스 엔지니어링은 7개 구성 요소로 이뤄진다.

| 구성 요소    | 설명                          | 명령어                  |
| -------- | --------------------------- | -------------------- |
| 자기 검증 루프 | 작성→테스트→실패 확인→수정→통과 자동 반복    | `/moai loop`         |
| 컨텍스트 맵   | 아키텍처 맵을 항상 제공해 맥락 단절 방지     | `/moai codemaps`     |
| 세션 지속성   | progress.md로 중단 작업 자동 재개    | `/moai run SPEC-XXX` |
| 실패 체크리스트 | 인수 조건을 대기 작업으로 등록·순차 완료     | `/moai run SPEC-XXX` |
| 언어 독립성   | 16개 언어의 LSP·린터·테스트 자동 감지    | 모든 워크플로              |
| 가비지 컬렉션  | 죽은 코드·AI Slop·미사용 임포트 자동 제거 | `/moai clean`        |
| 스캐폴딩 우선  | 빈 스텁 선생성으로 코드 엔트로피 차단       | `/moai run SPEC-XXX` |

### MoAI-ADK가 해결하는 문제, 실행 파이프라인과 엔진 (262)

원칙은 **plan → run → sync** 파이프라인으로 자동화된다.

```mermaid
flowchart LR
    A["/moai plan<br/>(manager-spec)"] -->|자연어→SPEC 문서| B["/moai run SPEC-XXX<br/>(manager-tdd/ddd)"]
    B -->|TDD/DDD로 구현| C["/moai sync SPEC-XXX<br/>(manager-docs)"]
    C -->|문서·CHANGELOG·PR 생성| D[완료]
```

- **자동 위임**: moai가 오케스트레이터로서 요청을 분석해 Manager·Expert·Builder 에이전트 중 최적을 자동 선택
- **품질 게이트**: run 단계에서 TRUST-5 자동 검증, 테스트 커버리지 85% 미만이면 통과 불가
### MoAI-ADK 실행 엔진
- **런타임**: 모든 기능은 Go로 작성된 CLI 바이너리 **moai**가 실행. 단일 바이너리 배포 편의성과 Go의 동시성 모델(여러 에이전트 병렬 실행)이 채택 이유

```
my-project/
├── CLAUDE.md        # 오케스트레이터 실행 지침서
├── .claude/          # agents, commands, skills, hooks, settings.json
├── .moai/            # specs, config, project 문서
└── src/              # 소스 코드
```

`moai init my-project` 실행 시 기술 스택을 분석해 451개 내장 템플릿 중 필요한 것만 선별 배포한다.

## 8-2 설치와 초기 설정 (264)

### 설치 방법 (264)

공식 설치 스크립트로 설치한다. macOS·리눅스·WSL·Git Bash는 curl 스크립트, 윈도우는 파워셸 스크립트를 사용한다. `--version`으로 특정 버전, `--install-dir`로 커스텀 경로 설치도 가능하며, Go 1.26 이상 환경이면 소스 빌드도 지원한다. 설치 후 `moai version`으로 확인한다.

- 자주 발생하는 오류: PATH 미등록, 실행 권한 누락(`chmod +x`)
- 한국 윈도우 사용자 특유 문제: 한글 경로에서 `EINVAL` 오류 → `MOAI_TEMP_DIR` 환경변수 지정, 짧은 파일명 생성 활성화, 영문 계정 사용 중 한 가지로 해결

### 프로젝트 초기화와 설정 (267)

`moai init` 마법사는 9단계로 진행된다: 대화 언어 → 개발자 이름 → 프로젝트 이름 → 깃 전략(manual/personal/team) → 깃허브 인증 상태 → 커밋 메시지 언어 → 코드 주석 언어 → 문서 생성 언어 → 개발 방법론(TDD/DDD) 선택.

#### 생성되는 파일 구조
`.claude/`는 클로드 코드의 공식 확장 영역, `.moai/`는 MoAI-ADK 고유 런타임 데이터 영역이다.

```
project-root/
├── CLAUDE.md              # 핵심 지시 파일
├── .mcp.json               # MCP 서버 설정
├── .claude/
│   ├── commands/            # 슬래시 명령어
│   ├── agents/moai/          # 에이전트 20여 개
│   ├── skills/moai-*/         # 스킬 52여 개
│   ├── output-styles/moai/     # 출력 스타일
│   ├── hooks/moai/              # 훅 스크립트
│   └── settings.json              # 권한·환경변수·MCP 설정
└── .moai/
    ├── config/sections/          # YAML 설정 약 10개
    ├── specs/                      # SPEC 문서
    ├── project/                      # 프로젝트 문서
    └── logs/                           # 실행 로그
```

#### 설정 상세

`config/sections/`의 주요 YAML 파일: project(기본 정보), quality(TRUST-5·커버리지·LSP 게이트), system(시스템 설정), language(다국어), git-strategy(깃 전략), workflow(SPEC 워크플로 실행 모드), user(개인정보), llm(LLM 모델 매핑), ralph(자율 품질 루프 Ralph Loop 설정) 등. 파일을 분리해 **설정 변경의 영향 범위를 최소화**한다.

### 환경 진단과 업데이트 (270)

- **환경 진단**: `moai doctor`로 깃 설치 여부, 클로드 코드 CLI 버전, 프로젝트 구조, 설정 파일 유효성, MCP 서버 연결 상태를 점검하고 항목별로 pass/fail을 표시한다.
- **업데이트**: `moai update`가 바이너리 → 설정 스키마 → 템플릿 순서로 갱신한다. `--check-only`로 업데이트 여부만 확인, `--binary`/`--templates-only`로 선택적 갱신도 가능하다. `CLAUDE.local.md`·`settings.local.json` 등 사용자 작성 파일은 영향받지 않는다.

## 8-3 아키텍처 (271)

MoAI-ADK는 스킬·에이전트·언어별 규칙을 하나의 통합 체계로 작동시키는 프레임워크다. 4계층 구조로 설계되어 있으며, 계층별 책임이 명확하고 하위 계층이 상위 계층에 서비스를 제공한다.
### 4계층 구조

```mermaid
flowchart BT
    F["Foundation 계층<br/>TRUST-5 품질 프레임워크 · 클로드 코드 통합 패턴 · 에이전트 위임 실행 규칙"]
    W["Workflow 계층<br/>SPEC 기반 개발(plan-run-sync) · TDD/DDD 이진 방법론 · 문서화·워크트리 자동화"]
    D["Domain 계층<br/>백엔드/프런트엔드 스킬 · 18개 언어 코딩 규칙 · 플랫폼·라이브러리 통합 스킬"]
    A["Application 계층<br/>슬래시 명령어(/moai plan,run,sync) · 에이전트 정의 27개 · CLAUDE.md·.moai/config"]
    F --> W --> D --> A
```

하위 계층 원칙을 바꾸지 않고도 상위 계층을 확장할 수 있다는 점이 장점이다. Foundation을 건드리지 않고 Domain에 새 언어를 추가하거나, Workflow 수정 없이 Application에서 새 명령어를 정의할 수 있다.

### MoAI의 지침, CLAUDE.md
MoAI-ADK에서 가장 중요한 파일로, 핵심 정체성·요청 처리 파이프라인(분석→라우팅→실행→보고)·명령어 참조·에이전트 카탈로그(Manager 8·Expert 8·Builder 3)·병렬 실행 안전장치 등 **15개 섹션**으로 구성된다. `CLAUDE.local.md`는 깃 추적에서 제외되는 개인용 지침 파일로, 팀과 공유하지 않을 개인 취향이나 메모를 담는다.

### Rules 시스템
 `.claude/rules/moai/`에 4개 카테고리로 규칙 파일이 배치된다.

- Core(5개): 핵심 원칙(TRUST-5 등), Hook 이벤트 체계, 에이전트별 Hook 구성, MCP 통합 규칙, 설정 파일 관리 정책
- Development(3개): 에이전트 작성 가이드, 스킬 작성(YAML 프론트매터) 가이드, 코딩 표준
- Workflow(2개): plan-run-sync 워크플로 정의, 파일 읽기 최적화
- Languages(16개 언어별): `paths` 필드로 조건부 로딩 — 해당 언어 파일 작업 시에만 규칙이 로드된다

### settings.json 네 단계 스코프 시스템
Managed > Local(`.claude/settings.local.json`) > Project > User 순으로 우선순위가 있다.

```mermaid
flowchart TD
    A[설정 요청] --> B{Managed 설정 존재?}
    B -->|예| B1[Managed 적용<br/>오버라이드 불가]
    B -->|아니오| C{Local 설정 존재?}
    C -->|예| C1[Local 적용<br/>개인 프로젝트 설정]
    C -->|아니오| D{Project 설정 존재?}
    D -->|예| D1[Project 적용<br/>팀 공유 설정]
    D -->|아니오| E1[User 적용<br/>개인 전역 설정]
```

권한 설정(`permissions.allow/ask/deny`)은 deny > ask > allow 순으로 우선하며, MCP 서버 도구는 `mcp__서버명__도구명` 형식으로 등록한다.

### .mcp.json: MCP 서버 구성
기본 제공되는 4개 서버 — Context7(라이브러리 공식 문서 실시간 조회), Sequential Thinking(복잡한 문제 단계적 분석, `--deepthink` 플래그), Pencil(`.pen` 파일 기반 UI/UX 디자인), claude-in-chrome(Chrome 브라우저 자동화). 각 서버 도구는 `settings.json`의 `permissions.allow`에 등록해야 사용할 수 있다.

### 응답 스타일 시스템
`.claude/output-styles/moai/`에 전용 스타일을 제공한다. MoAI 스타일(페어 프로그래밍 파트너 정체성, 단계별 체크포인트)과 Einstein 스타일(기술 교육자 정체성, '왜'·'어떻게'에 초점) 등이 있으며 `settings.json`의 `outputStyle` 필드로 지정한다.

## 8-4 개발 방법론, TDD와 DDD (277)

8-1절에서 소개한 이진 방법론(신규 프로젝트=TDD, 기존 프로젝트=DDD)을 구체적으로 다룬다.

### SPEC과 EARS 형식
모든 개발은 SPEC 문서에서 시작한다. `/moai plan "기능 설명"`을 실행하면 manager-spec 에이전트가 자연어 요청을 분석해 SPEC 문서를 자동 생성한다. 요구 사항은 EARS(Easy Approach to Requirements Syntax) 형식의 다섯 가지 유형으로 작성된다.

- **Ubiquitous**(상시): "시스템은 모든 입력을 검증해야 한다"
- **Event-driven**(이벤트 기반): "WHEN 로그인하면 THEN JWT를 발급해야 한다"
- **State-driven**(상태 기반): "WHILE 세션이 활성화되는 동안 토큰을 갱신한다"
- **Unwanted**(금지사항): "비밀번호를 평문으로 저장하면 안 된다"
- **Optional**(선택적): 구현 여부가 선택적인 기능

에이전트가 자연어를 EARS로 자동 변환하므로 개발자가 문법을 직접 익힐 필요는 없다.

### DDD
기존 코드를 안전하게 개선하는 MoAI-ADK 고유 방법론이다(마틴 파울러의 Domain-Driven Design과는 다른 개념). 집 리모델링에 비유하면, 기존 동작을 부수지 않으면서 개선한다는 철학이다.

```mermaid
flowchart TD
    A["ANALYZE<br/>기존 코드 구조 분석·의존성 매핑·문제점 파악"] --> B["PRESERVE<br/>특성화 테스트 작성·현재 동작 기록·안전망 구축"]
    B --> C["IMPROVE<br/>작은 단위로 변경·테스트 통과 확인·점진적 개선"]
    C --> D{모든 테스트 통과?}
    D -->|실패| E[마지막 변경 되돌리기] --> C
    D -->|통과| F[커밋: 안전한 상태 저장]
    F --> G{모든 요구 사항 구현 완료?}
    G -->|아니오| A
    G -->|완료| H[구현 완료: 커버리지 85%+]
```

특성화 테스트는 "이것이 올바른가"가 아니라 "이것이 현재 어떻게 동작하는가"를 있는 그대로 기록한다. 버그가 있어도 그대로 기록하며, 버그 수정은 IMPROVE 단계에서 별도로 의도적으로 수행한다.

### 이진 방법론 자동 선택
v2.5.0부터 프로젝트 상태를 자동 분석해 테스트 커버리지 10% 이상이면 TDD, 미만이면 DDD를 적용한다. `/moai run SPEC-XXX` 실행 시 manager-tdd 또는 manager-ddd가 자동 선택되며, `.moai/config/sections/quality.yaml`의 `development_mode` 값이나 환경변수 `MOAI_DEVELOPMENT_MODE`로 **수동 지정도 가능**하다. 방법론과 무관하게 테스트 커버리지 85% 이상이라는 품질 기준은 동일하게 적용된다.

## 8-5 TRUST-5 품질 프레임워크 (283)

건물 준공 검사처럼, 모든 코드가 통과해야 하는 다섯 가지 품질 관문을 정의한다. TRUST는 다섯 원칙의 첫 글자를 딴 이름이다.

### 다섯 가지 원칙

| 원칙        | 검증 내용                                                                                         |
| --------- | --------------------------------------------------------------------------------------------- |
| Tested    | 테스트 커버리지 85%+, 단위 테스트 전체 통과, LSP`Language Server Protocol` 타입·오류 0개                           |
| Readable  | 명명 규칙 준수, 린트 오류 0개                                                                            |
| Unified   | 코딩 스타일·에러 처리 패턴의 프로젝트 전체 일관성, LSP 경고 10개 미만                                                   |
| Secured   | OWASP`Open Web Application Security Project` Top 10 준수, 파라미터화 쿼리·bcrypt 등 보안 관례, LSP 보안 경고 0개 |
| Trackable | Conventional Commits 형식 커밋, CHANGELOG 자동 관리, LSP 진단 이력 추적                                     |

### LSP 품질 게이트
TRUST-5를 자동 검증하는 핵심 메커니즘으로, LSP(Language Server Protocol) 진단 결과에 plan-run-sync 단계별 임곗값을 다르게 적용한다.

- **plan**: 현재 코드베이스를 베이스라인으로 캡처(기존 문제와 신규 문제를 구분하기 위함)
- **run**: 가장 엄격 — LSP 오류·타입 오류·린트 오류 모두 0개, 베이스라인 대비 회귀 불허
- **sync**: 오류 0개, 경고는 최대 10개까지 허용(문서화 과정의 경미한 경고는 수용)

임곗값은 `quality.yaml`의 `lsp_quality_gates`에서 조정할 수 있고, 레거시 코드가 많은 프로젝트 초기에는 `allow_regression`을 일시적으로 허용할 수 있다.

### Loop Engine: 자율 품질 루프
오픈소스 Ralph Loop에서 영감받은 자동 수정 엔진으로 `/moai loop`로 실행한다.

```mermaid
flowchart LR
    A["1 LSP 진단 + AST-grep / 구조 검사 병렬 수행"] --> B["2 이슈 목록화"]
    B --> C["3 심각도 순 정렬 / 수정 작업 목록 생성"]
    C --> D["4 수정 순차 적용"]
    D --> E{5 해결 검증}
    E -->|미해결| A
    E -->|해결| F[완료]
```

`ralph.yaml`의 `loop.max_iterations`로 최대 반복을 제한하며(기본 100회), 5회 연속 동일 오류가 반복되면 교착 상태로 판단해 개발자 개입을 요청하는 안전장치도 있다.

### 품질 리포트 생성
`quality.yaml`의 `report_generation` 설정에 따라 sync 단계마다 자동 생성할 수 있다. 상세도는 Minimal(기본값, 통과 여부·핵심 수치)·Standard(원칙별 세부 결과)·Full(회귀 분석·파일별 상세) 세 단계이며, Full은 토큰 소비가 크므로 릴리스 전 최종 점검 등에만 권장된다.

### TRUST-5와 LSP 매핑
TRUST-5의 각 원칙은 `quality.yaml`의 `lsp_integration.trust5_integration`섹션에서 LSP 진단 항목과 직접 매핑된다.
"가독성을 개선하라"는 모호한 지시 대신 "린트 오류 3건을 해결하라"는 구체적인 작업으로 변환할 수 있다.
### 품질 리포트 생성
TRUST-5 검증 결과는 품질 리포트로 생성된다. `quality.yaml`의 report_generation 섹션이 이를 관리한다.

## 8-6 에이전트 생태계 (289)

MoAI-ADK의 에이전트 조직은 회사 구조와 비슷하다. MoAI가 최상위 오케스트레이터(CEO)로서 Manager·Expert·Builder 세 범주, 총 19개 에이전트를 지휘한다. 하위 에이전트(위임 모드)는 독립된 컨텍스트 창에서 작업 후 결과만 반환하며, 선택적인 Team 모드(9장에서 다룸)는 여러 에이전트가 SendMessage로 직접 소통하며 병렬 협업하는 별도의 운용 방식이다.

### Manager 그룹(8개) 
워크플로 각 단계를 책임지는 조율자.

| 에이전트             | 역할               | 연결 명령어          |
| ---------------- | ---------------- | --------------- |
| manager-spec     | SPEC 문서 생성(EARS) | `/moai plan`    |
| manager-ddd      | DDD 구현           | `/moai run`     |
| manager-tdd      | TDD 구현           | `/moai run`     |
| manager-docs     | 문서 생성·동기화        | `/moai sync`    |
| manager-quality  | TRUST-5 품질 검증    | 자동 실행           |
| manager-project  | 프로젝트 구성·초기화      | `/moai project` |
| manager-strategy | 아키텍처 설계          | 자동 위임           |
| manager-git      | 브랜치·PR·머지 전략     | 자동 위임           |

### Expert 그룹(8개)
도메인별 **구현**을 맡는 실행자로, 도메인 특화 스킬을 사전 로드한다: expert-backend(API·DB), expert-frontend(UI·상태 관리), expert-security(OWASP 취약점 분석), expert-devops(CI/CD·인프라), expert-performance(프로파일링), expert-debug(원인 추적), expert-testing(단위·통합·E2E), expert-refactoring(구조 개선).

### Builder 에이전트 그룹(3개)
MoAI-ADK 생태계 자체를 확장하는 메타 에이전트: builder-agent(에이전트 정의 파일 생성), builder-skill(스킬 생성), builder-plugin(스킬·에이전트·명령어·훅을 묶은 플러그인 생성). 셋 다 Read·Write·Edit·Grep·Glob만 사용하고 Bash 권한은 없다.

### 에이전트 선택 의사결정 트리
MoAI가 요청의 기술 키워드와 작업 유형을 분석해 자동으로 에이전트를 선택한다.

```mermaid
flowchart TD
    A[사용자 요청] --> B{읽기 전용 코드 탐색?}
    B -->|예| B1["Explore 에이전트<br/>(haiku, 읽기 전용)"]
    B -->|아니오| C{외부 문서·API 조사 필요?}
    C -->|예| C1["WebSearch/Context7<br/>(MoAI 직접 처리)"]
    C -->|아니오| D{특정 도메인 전문성 필요?}
    D -->|예| E{어떤 도메인?}
    E --> E1[UI/화면 → expert-frontend]
    E --> E2[보안 → expert-security]
    E --> E3[배포/인프라 → expert-devops]
    E --> E4[성능 → expert-performance]
    E --> E5[버그/오류 → expert-debug]
    E --> E6[테스트 → expert-testing]
    E --> E7[구조 개선 → expert-refactoring]
    D -->|아니오| F{워크플로 조정 필요?}
    F -->|예| G{어떤 워크플로?}
    G --> G1[요구사항 정의 → manager-spec]
    G --> G2[DDD/TDD 구현 → manager-ddd/tdd]
    G --> G3[문서 생성 → manager-docs]
    G --> G4[품질 검증 → manager-quality]
    G --> G5[Git 관리 → manager-git]
    F -->|아니오| H{복잡한 다단계 작업?}
    H -->|예| H1["manager-strategy<br/>(전략 수립 후 분배)"]
    H -->|아니오| H2["MoAI 직접 처리<br/>(간단한 작업)"]
```

### 에이전트 정의 파일 구조
모든 에이전트는 `.claude/agents/`(시스템 에이전트는 `moai/` 하위)에 마크다운으로 정의된다. 프론트매터 11개 필드 중 `name`·`description`은 필수다.

| 필드 | 필수 | 기본값 | 설명 |
|---|---|---|---|
| name | 필수 | – | 소문자·하이픈 고유 식별자 |
| description | 필수 | – | 위임 판단 근거가 되는 역할 설명 |
| tools | 선택 | 모든 도구 상속 | 허용 도구 목록 |
| disallowedTools | 선택 | 없음 | 제외 도구 목록 |
| model | 선택 | inherit | sonnet/opus/haiku/inherit |
| permissionMode | 선택 | default | 권한 동작 모드(6종) |
| maxTurns | 선택 | 무제한 | 최대 실행 턴 수 |
| skills | 선택 | 없음 | 시작 시 주입되는 스킬 목록 |
| mcpServers | 선택 | 없음 | 사용 가능 MCP 서버 |
| hooks | 선택 | 없음 | 생애 주기 훅 |
| memory | 선택 | 없음 | 영구 메모리 범위(user/project/local) |

본문은 시스템 프롬프트 역할을 하며 역할 정의, 핵심 역량, 범위 경계(IN SCOPE/OUT OF SCOPE), 위임 규칙, 품질 기준을 기술한다. 범위 경계를 명확히 하면 에이전트가 전문 영역을 벗어난 작업을 하지 않고 적절한 에이전트에게 재위임하도록 유도할 수 있다.
