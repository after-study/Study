# CHAPTER 09 MoAI-ADK 워크플로

요구 사항 설계(plan)-코드 구현(run)-문서 동기화(sync)로 이어지는 3단계 자율 개발 파이프라인, 에이전트 팀 병렬 협업, 스킬·훅·MCP 확장 시스템을 다룬다.

## /moai project: 프로젝트 문서 생성 (297)

plan-run-sync 이전 필수 사전 단계. 코드베이스를 분석해 AI가 프로젝트를 이해하는 데 필요한 기초 문서 3종을 `.moai/project/`에 생성한다: product.md(개요)·structure.md(구조)·tech.md(기술 스택). 구조나 스택이 크게 바뀔 때만 재실행한다.

- **신규 프로젝트**: `moai init` → `/moai project`에서 목적·언어·설명 입력 → 문서 자동 생성 → `/moai plan` 안내
- **기존 프로젝트**: Explore 에이전트가 코드베이스(언어·프레임워크·아키텍처·의존성)를 자동 분석 → 사용자 승인 → manager-docs가 문서 생성. 모노레포는 루트에서 한 번에 분석. 재실행 시 기존 문서를 덮어쓰므로 수동 수정 내용은 미리 백업해야 한다.

## 9-1 plan-run-sync 핵심 워크플로 (299)

세 단계는 독립 실행도, `/moai` 한 명령으로 자동 연결도 가능하다.

```mermaid
flowchart LR
    A["/moai plan<br/>SPEC 명세 생성"] -->|SPEC 승인| B["/moai run<br/>DDD/TDD 구현"]
    B -->|테스트 통과+커버리지 달성| C["/moai sync<br/>코드-SPEC-문서 동기화"]
    C -->|문서 동기화 완료| D[PR 생성/완료]
```

**`/moai plan`**: 자연어를 EARS 형식 SPEC으로 변환(맥락 유실 문제 해결). manager-spec이 요청 명확성을 평가하고, 모호하면 Explore 에이전트 분석 후 AskUserQuestion으로 세부사항을 확인한다. `.moai/specs/SPEC-XXX/`에 spec.md(요구사항)·plan.md(구현계획)·acceptance.md(Given-When-Then 수용기준) 3종을 생성한다. `--worktree`는 병렬 개발용 작업 트리, `--branch`는 전통적 feature 브랜치를 만든다.

**`/moai run`**: SPEC을 코드로 구현. manager-strategy가 실행 전략을 수립하면 manager-ddd/tdd가 ANALYZE-PRESERVE-IMPROVE(또는 RED-GREEN-REFACTOR) 사이클로 구현한다. SPEC당 최대 10개 태스크(초과 시 SPEC 분할 권장). 완료 후 manager-quality가 TRUST-5 검증, 실패 시 IMPROVE로 복귀.

**`/moai sync`**: 코드·SPEC·문서 간 일관성 동기화. Phase 0.5 사전 품질 검증(테스트·린트·타입 병렬 실행) → Phase 1 manager-docs가 동기화 전략 수립(사용자 승인) → Phase 2 백업 후 세 방향 동기화(코드→문서 API/README/CHANGELOG 갱신, 코드→SPEC 상태 전환, 일관성 검증) → Phase 3 manager-quality 재검증 통과 시 manager-git이 Conventional Commits 커밋과 PR 생성(`--merge`로 자동 병합까지 가능).

**`/moai` 자율 자동화 모드**: 세 단계를 한 줄로 통합 실행한다. 실행 전 Explore(코드 분석)·Research(외부 문서)·Quality(품질 기준) 3에이전트가 병렬 탐색해 순차 대비 2~3배 빠르다. `--loop`(완료 후 자동 반복 수정, 기본 최대 100회)·`--branch`(자동 브랜치)·`--team`/`--solo`(팀·서브에이전트 모드 강제) 플래그를 조합할 수 있다. 실무에는 `/moai "기능 설명" --branch --loop` 조합이 실용적이다.

**단계 전환 조건(게이트)**: plan→run은 SPEC 승인(DRAFT→ACTIVE), run→sync는 테스트 전체 통과+커버리지 85%+TRUST-5 통과, sync→Complete는 품질 게이트+PR 생성+일관성 검증.

## 9-2 서브에이전트 심층 활용 (303)

**Agent 도구 5개 매개변수**: subagent_type(호출할 에이전트)·prompt(작업 지시)·model(haiku/sonnet/opus/inherit)·max_turns(최대 턴, 무한루프 방지)·run_in_background(백그라운드 실행, 허용 도구는 자동 승인·비허용은 자동 거부).

```mermaid
sequenceDiagram
    participant U as 사용자
    participant M as MoAI(오케스트레이터)
    participant A as Agent 도구
    participant S as 서브에이전트
    U->>M: 작업 요청
    M->>M: 요청 분석 후 에이전트 선택
    M->>A: Agent(subagent_type, prompt, model)
    A->>S: 독립 컨텍스트 생성 + 시스템 프롬프트 주입
    S->>S: 작업 수행(읽기/쓰기/실행)
    S->>A: 실행 결과 반환
    A->>M: 요약된 결과 전달
    M->>U: 최종 응답 보고
```

- **호출 패턴**: 명시적 호출(이름 지정) / 자동 위임(description 키워드 매칭). 서브에이전트는 다른 서브에이전트를 생성할 수 없다(무한 재귀 방지) — 모든 위임은 MoAI를 경유해야 하며, 복잡한 작업은 MoAI가 순차적으로 체이닝한다.
- **병렬/순차 실행**: 단일 메시지에서 여러 Agent 호출을 동시 발행하면 병렬 실행된다. 독립 작업은 병렬로(예: expert-backend·frontend·testing 동시), 의존 작업은 파이프라인으로(예: manager-spec→ddd→docs 순차) 실행한다. 파일 접근이 겹치면 자동으로 순차 전환하며, 최대 10개까지 동시 실행 가능하다.
- **통신과 컨텍스트 격리**: 서브에이전트끼리 직접 통신은 불가능하고 모든 정보는 MoAI를 경유한다(단방향). 그래서 위임 전 필요한 정보를 미리 수집해 prompt에 담는 "선수집 후위임(Collect-Then-Delegate)" 패턴을 쓴다(양방향 통신은 9-3의 에이전트 팀 SendMessage로 해소).
- **에이전트 재개**: agentId로 재개하면 이전 컨텍스트가 남아 40~60% 토큰을 절약한다. 컨텍스트가 약 95%에 도달하면 자동 컴팩션(요약)이 수행되므로 핵심 결정 사항은 파일로 저장해 두는 것이 안전하다.

## 9-3 에이전트 팀, 팀 기반 병렬 개발 (307)

서브에이전트 모델은 MoAI가 하나씩 순차 위임하는 구조라 동시 협업이 불가능하다. **에이전트 팀(Agent Teams)**은 여러 에이전트가 SendMessage로 직접 소통하며 병렬 협업하는 모델이다.

**활성화**: ① `.claude/settings.json`의 env에 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS: "1"` ② `.moai/config/sections/workflow.yaml`의 `workflow.team.enabled: true`. 둘 다 켜면 `--team` 플래그를 쓸 수 있고, 플래그 없이도 MoAI가 복잡도를 보고 자동 선택할 수 있다.

**실행 모드 조합**: `moai cc`(리더·워커 모두 클로드, 고품질 작업)·`moai glm`(모두 GLM, 비용 효율)·`moai cg`(리더 클로드+워커 GLM, 균형).

**디스플레이 모드**: in-process(기본, 모든 에이전트 동일 프로세스)·tmux(팀원별 분할 패인, 세션 환경변수 격리 — CG 모드에서 API 키 분리에 필수, tmux 사전 설치 필요, 윈도우는 WSL 필요).

**팀 생성**: 팀원은 `.claude/agents/*.md` 같은 정적 파일이 아니라 `workflow.yaml`의 `role_profiles`(권한 모드·모델·격리 수준)를 런타임에 읽어 동적으로 생성되고 세션 종료 시 소멸한다. 설계 원칙 두 가지: ① plan/검토 역할(researcher·analyst·architect·reviewer)은 `mode: plan`으로 읽기 전용, 구현 역할만 `acceptEdits` ② 추론 복잡도가 낮은 역할(researcher·reviewer)은 haiku, 깊은 분석(analyst·architect)은 sonnet.

```mermaid
flowchart TD
    A[MoAI 팀 리더] --> B["TeamCreate<br/>팀 생성 + 태스크 목록 초기화"]
    B --> C["TaskCreate<br/>태스크 분배"]
    C --> D[팀원 병렬 실행]
    D --> E1[팀원 A 태스크 수행]
    D --> E2[팀원 B 태스크 수행]
    D --> E3[팀원 C 태스크 수행]
    E1 --> F[품질 검증]
    E2 --> F
    E3 --> F
    F --> G["shutdown_request<br/>팀 종료"]
```

**팀 커뮤니케이션**: SendMessage로 직접 메시지(`{type, recipient, content, summary}`)를 전송한다. 비용이 팀 규모에 비례해 늘어나므로 브로드캐스트는 긴급·중대 공지에만 사용한다. 태스크가 없으면 유휴 상태(Idle)에 진입하되, TeammateIdle 훅이 미해결 이슈를 감지하면 자동으로 수정 작업을 이어간다.

**plan 단계 팀 워크플로**: `plan_research` 패턴 — researcher(haiku, 코드베이스 탐색)·analyst(sonnet, EARS 요구사항 분석)·architect(sonnet, 기술 설계) 3역할이 모두 읽기 전용으로 동시 분석 → MoAI가 결과 통합 → SPEC 문서 생성 → 팀 해산.

**run 단계 팀 워크플로**: `implementation`/`design_implementation` 패턴, 최대 5개 역할이 **파일 소유권**을 명확히 나눠 `isolation: worktree`로 물리적 격리하며 병렬 작업한다 — backend-dev(서버 코드)·frontend-dev(클라이언트 코드)·tester(테스트 코드 독점)·designer(디자인 파일, Pencil/Figma MCP)·reviewer(품질 검증 전용, 읽기 전용).

**서브에이전트 vs 에이전트 팀**: 정의 방식(정적 md vs 동적 workflow.yaml)·실행(순차 vs 병렬)·통신(불가 vs 실시간)·적합 규모(파일 10개 미만 vs 이상)가 다르다. `workflow.yaml`의 `auto_selection` 임곗값에 따라 자동 선택되며, 도메인 3개 이상 또는 파일 10개 이상이고 복잡도 점수 7점 이상이면 팀 모드가 선택되고, 실패 시 서브에이전트 모드로 자동 폴백한다. sync 단계는 일관성을 위해 항상 서브에이전트 모드로 고정된다.

## 9-4 스킬 생태계와 점진적 공개 (319)

스킬은 특정 도메인의 지식을 구조화한 모듈로, "에이전트가 전문가라면 스킬은 그 전문가의 교과서"에 해당한다. 9개 카테고리, 명명 규칙 `moai-{category}-{name}`, 집필 시점 총 48개다.

| 카테고리 | 개수 | 역할 |
|---|---|---|
| Foundation | 5 | 프레임워크 핵심 원칙·품질 기준 |
| Workflow | 11 | SPEC 기반 개발 사이클 자동화 |
| Domain | 4 | 백엔드·프런트엔드·DB·UI 전문성 |
| Language | 16 | 16개 언어별 모범 사례 |
| Platform | 4 | 클라우드·배포 플랫폼 통합 |
| Library | 4 | 특수 라이브러리 통합 가이드 |
| Tool | 2 | AST 검색·SVG 생성 등 |
| Design | 1 | Figma·Pencil 디자인 도구 |
| Framework | 1 | Electron 데스크톱 앱 |

**YAML 프론트매터 확장 필드**: `progressive_disclosure`(단계별 토큰 예산)와 `triggers`(자동 로딩 조건)가 MoAI-ADK 고유 확장이다. `allowed-tools`는 공백 구분 문자열(`Read Grep Glob Bash`)이어야 하며 배열 형식은 허용되지 않는다.

**점진적 공개 3단계**: 48개를 한 번에 로드하면 약 24만 토큰(컨텍스트 한도 초과)이 필요해, 3단계로 나눠 로드한다.

```mermaid
flowchart TD
    A["세션 시작<br/>1단계: 메타데이터 48개 × 약 100토큰 ≈ 4,800토큰"] --> B{트리거 조건 매칭?}
    B -->|아니오| A
    B -->|예| C["2단계: 본문 로드(매칭된 2~3개) 각 약 5,000토큰"]
    C --> D{심층 정보 필요?}
    D -->|아니오| E[작업 실행]
    D -->|예| F["3단계: 번들 modules/·references/ 로드(가변)"]
    F --> E
```

전체 로드 대비 초기 토큰 소모를 약 97% 절감한다.

**트리거 4조건**(OR 관계, 하나만 만족해도 로드): keywords(메시지 속 키워드)·agents(특정 에이전트 호출 시)·phases(plan/run/sync 단계)·languages(파일 확장자). 예: "FastAPI로 인증 API 만들어 줘" → keywords "fastapi"/"api" 감지 → moai-lang-python·moai-domain-backend가 2단계로 활성화.

**스킬-에이전트 연동**: 에이전트 프론트매터의 `skills` 필드에 등록하면 에이전트 생성 시점에 스킬 전체 콘텐츠가 컨텍스트에 확정적으로 주입된다(런타임 트리거보다 안정적). 이 덕분에 병렬로 작업하는 두 에이전트의 스킬이 서로 간섭하지 않는다.

**슬래시 명령어 연동**: `user-invocable: true`(기본값)면 `/` 메뉴에 노출된다. `argument-hint`로 사용법 힌트, `aliases`로 짧은 별칭을 등록할 수 있다. 내부 전용 스킬은 `false`로 숨긴다.

## 9-5 빌더 에이전트와 스킬 만들기 (325)

**builder-agent**: 대화형으로 이름·역할 설명·도구 권한·모델·권한 모드·주입 스킬을 질문받아 `.claude/agents/`에 새 에이전트 정의 파일을 생성한다. `description`을 구체적으로(역할+위임 트리거) 써야 자동 위임이 정확해진다. 시스템 에이전트는 `.claude/agents/moai/`, 커스텀은 루트에 저장된다.

**builder-skill**: 에이전트 스킬 오픈 표준(agentskills.io)과 MoAI 확장 필드로 `.claude/skills/my-skills/`에 새 스킬을 생성한다. `name`(kebab-case, 64자 이내)·`description`(folded scalar, 1024자 이내)이 필수다.

**도구 권한 최소 원칙**: Foundation 스킬은 Read/Grep/Glob만, Workflow 스킬은 여기에 Write/Edit/Bash 추가, Domain 스킬은 Read/Grep/Glob/Bash(구현 시 조건부 Write/Edit), Language 스킬은 여기에 Context7 MCP 추가.

**실전 예시**: "보안 취약점 검사 에이전트"를 만들면 `permissionMode: plan`(읽기 전용)·`tools: Read Grep Glob Bash`·`skills: [moai-foundation-quality, moai-domain-backend]`·`maxTurns: 30`으로 자동 생성된다. 에이전트(역할·권한 정의)와 스킬(도메인 지식)은 상호 보완 관계로, builder-agent가 틀을 만들고 builder-skill이 지식을 채운다.

## 9-6 훅 시스템과 MCP 통합 (331)

훅이 내부 품질·보안을 담당한다면 MCP는 외부 세계와의 연결을 확장한다.

**훅 이벤트 체계**: 클로드 코드 14종 훅 중 실전에서 가장 빈번한 6종을 사용한다 — SessionStart(프로젝트 정보 표시·환경 초기화)·PreToolUse(보안 검증·위험 차단)·PostToolUse(포맷팅·린트·AST-grep·LSP 진단)·Stop(루프 제어·완료 조건)·SessionEnd(정리·상태 저장)·Agent 이벤트(에이전트별 모니터링).

```mermaid
flowchart TD
    A["SessionStart<br/>프로젝트 정보·환경 초기화"] --> B[사용자 요청 처리]
    B --> C{PreToolUse<br/>보안 검증}
    C -->|허용| D["도구 실행(Write/Edit/Bash)"]
    C -->|차단| E[작업 중단: 위험 파일 보호]
    D --> F["PostToolUse<br/>포맷팅·린트·AST-grep·LSP"]
    F --> G{추가 작업?}
    G -->|예| B
    G -->|아니오| H[Stop: 완료 조건 확인]
    H --> I[SessionEnd: 상태 저장]
```

PreToolUse는 SSH 키·자격 증명 수정이나 `rm -rf /` 같은 위험한 명령을 차단하는 방어선이다.

**종료 코드 규약**: 0(정상 통과)·1(PreToolUse 작업 차단)·2(팀 환경에서 TeammateIdle에는 "작업 계속" 지시, TaskCompleted에는 "완료 거부" 의미). 훅은 stdin으로 JSON(tool_name·tool_input·tool_output)을 받고, PreToolUse는 `permissionDecision`(allow/deny/ask)으로 응답한다.

**에이전트 스코프 훅**: `.claude/settings.json`의 훅은 전역 적용, 에이전트 정의 파일의 `hooks` 필드는 해당 에이전트에만 적용된다(PreToolUse·PostToolUse·SubagentStop 지원) — 예: expert-backend에만 Go 린터 연결. 스킬·명령어 프론트매터의 `once: true`는 세션당 1회만 실행한다.

**MCP 서버 4종**(`.mcp.json` 등록 + `settings.json`의 `permissions.allow`로 권한 부여):

- **Context7**: 라이브러리 최신 공식 문서를 실시간 조회한다. `resolve-library-id`(이름→식별자) → `get-library-docs`(식별자+주제→문서) 2단계로 동작하며, expert-backend/frontend가 스킬의 `allowed-tools`를 통해 선택적으로 사용한다.
- **Sequential Thinking**: 복잡한 문제를 단계적으로 분해·분석한다. `--deepthink` 플래그로 활성화하며, manager-strategy가 아키텍처 결정 등에 활용한다.
- **Pencil**: `.pen` 파일 기반 UI/UX 디자인을 편집한다(DNA 코드 형식). expert-frontend·team-designer가 활용한다.
- **claude-in-chrome**: 브라우저 자동화(navigate/find/form_input/computer/gif_creator)를 제공하며, 프런트엔드 시각적 검증과 E2E 테스트에 활용한다.

## 9-7 깃 작업 트리: 병렬 SPEC 개발 (335)

하나의 `.git`을 공유하면서 여러 개의 독립 작업 디렉터리(작업 트리)를 만드는 깃 기능이다. SPEC을 여러 개 동시 진행할 때 브랜치 전환·stash의 정신적 비용을 없앤다.

```mermaid
flowchart TD
    G[".git 디렉터리<br/>단일 저장소"] --> M["Main Worktree<br/>main 브랜치"]
    G --> W1["Worktree 1<br/>feature/SPEC-AUTH-001"]
    G --> W2["Worktree 2<br/>feature/SPEC-LOG-002"]
    G --> W3["Worktree 3<br/>feature/SPEC-API-003"]
```

`/moai plan --worktree`로 SPEC 생성과 동시에 작업 트리를 준비하고, `cd $(moai wt go feature/SPEC-XXX)`로 이동해 `/moai run`을 시작한다.

**작업 트리 명령어**(11개, `moai wt` 또는 `moai worktree`): `new`(생성)·`list`(목록)·`switch`(경로 안내)·`go`(경로 출력, 셸 치환용)·`sync`(main과 동기화)·`remove`(제거만)·`clean`(병합 완료분 일괄 정리)·`recover`(손상 복구)·`done --delete-branch`(제거+브랜치 정리)·`config`·`status --all`. 정상 마무리는 `done`, 실험 폐기는 `remove`를 쓰며, main 병합은 별도 `git merge`/PR로 처리한다.

**병렬 개발 패턴**: 여러 SPEC의 plan을 한 터미널에서 순차 실행 → 터미널을 SPEC 수만큼 늘려 각 작업 트리에서 `run`을 병렬 실행한다(plan은 Opus, run은 비용 효율 모델 권장). 각 작업 트리는 `node_modules`·가상환경까지 독립적이며, 동시 운영은 3~4개가 적정선이다.

**에이전트 작업 트리 격리 규칙**(v2.6.15+, HARD 규칙): 구현 에이전트(team-backend/frontend/tester-designer-dev)와 깃허브 워크플로 에이전트는 `isolation: worktree` **필수**, 읽기 전용 에이전트(team-researcher/analyst/architect/quality)는 **금지**, 크로스파일 변경 서브에이전트는 권장이다.

## 9-8 슬래시 명령어와 CLI 유틸리티 (341)

plan-run-sync가 골격이라면 이 절의 명령어들은 근육과 인대다.

**`/moai fix`: 일회성 자동 수정** — LSP·AST-grep·Linter 3도구가 병렬 스캔하고 4단계 심각도로 분류해 처리한다.

```mermaid
flowchart TD
    A[발견된 이슈] --> B{1레벨: 포매팅?}
    B -->|해당| B1[자동 수정, 승인 불필요]
    B -->|아니오| C{2레벨: 린트 경고?}
    C -->|해당| C1[자동 수정, 로그 기록]
    C -->|아니오| D{3레벨: 로직 오류?}
    D -->|해당| D1[사용자 승인 후 수정]
    D -->|아니오| E1["4레벨: 보안 취약점<br/>수동 검토 권장"]
```

`--dry`(미리보기)·`--level N`(레벨 제한)·`--sequential`(순차 스캔)·`--security`(보안 점검 포함).

**`/moai loop`: 반복 수정 루프** — LoopEngine이 진단→TODO 생성→순차 수정→검증을 완료 조건(LSP 오류 0, 테스트 전체 통과, 커버리지 85%+)까지 반복한다. 기본 최대 100회, 5회 연속 무진전 시 강제 종료 후 개입을 요청한다. 빠른 정리는 `/moai fix`, DDD/TDD 후 다수 오류 정리는 `/moai loop`를 쓴다.

**`/moai feedback`**: MoAI-ADK 자체에 대한 버그·개선 제안을 깃허브 이슈로 직접 제출한다. 버전·OS·SPEC ID·오류 로그 등 환경 정보를 자동 수집해 첨부한다.

**CLI 유틸리티**: `moai statusline`(상태 표시줄 렌더링, 활성 에이전트·SPEC ID·품질 게이트 상태 표시)·`moai init`(프로젝트 초기화, 깃허브/깃랩 토큰 입력 지원)·`moai update`(프레임워크 갱신, `--templates-only`로 템플릿만 동기화)·`moai cc`(클로드로 실행)·`moai glm`(GLM-5.1로 실행)·`moai cg`(리더=클로드/워커=GLM 하이브리드)·`moai rank`(개발 활동 추적).
