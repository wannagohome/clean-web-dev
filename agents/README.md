# Claude Code Agents 사용 가이드

이 디렉토리는 **단일 책임 원칙(SRP)**에 따라 세분화된 Claude Code agent 구성 파일들을 포함합니다.

## 📋 에이전트 구조

총 **26개 에이전트**가 6개 단계로 구성됩니다:

```
.claude/agents/
├── 01-requirements/        # 요구사항 분석 (6개)
│   ├── requirements-analyst.md    → 기능 요구사항 추출 + 문서 수정
│   ├── ux-analyst.md              → 유저 시나리오/화면 흐름
│   ├── figma-mapper.md            → Figma nodeId 매핑
│   ├── gap-detector.md            → 미정의 케이스 검출
│   ├── screen-spec-writer.md      → 화면별 스펙 문서 작성 (병렬 실행 가능)
│   └── doc-sync-verifier.md       → 문서 동기화 검증
│
├── 02-design/              # 설계 (5개)
│   ├── interface-designer.md      → Domain 인터페이스 설계 + 문서 수정
│   ├── api-designer.md            → API/DTO 스키마 설계
│   ├── state-designer.md          → Store/상태 구조 설계
│   ├── view-scaffolder.md         → View 컴포넌트 분해 계획
│   └── slice-planner.md           → 구현 슬라이스 분할 (커밋 단위)
│
├── 03-implement/           # 구현 (7개, Clean Architecture 레이어별)
│   ├── domain-model-coder.md      → Domain 모델
│   ├── domain-usecase-coder.md    → Repository 인터페이스 + UseCase
│   ├── data-dto-coder.md          → DTO/Mapper
│   ├── data-repository-coder.md   → Repository 구현체
│   ├── store-coder.md             → Zustand Store
│   ├── viewmodel-coder.md         → ViewModel Hook
│   └── view-coder.md              → View 컴포넌트
│
├── 04-integrate/           # 통합 (2개)
│   ├── di-integrator.md           → DI Container 등록
│   └── route-integrator.md        → React Router 설정
│
├── 05-verify/              # 검증 (3개)
│   ├── code-reviewer.md           → 코드 품질 검증
│   ├── func-verifier.md           → 기능 요구사항 검증
│   └── ui-verifier.md             → Figma UI 일치 검증 (독립 프로세스)
│
└── 06-qa/                  # QA (3개) ← NEW
    ├── qa-analyst.md              → TC 추출 및 기능 분할
    ├── qa-planner.md              → E2E 테스트 플랜 수립
    └── e2e-tester.md              → concurrent-browser-mcp로 E2E 테스트 병렬 실행
```

---

## 📖 공통 규칙

### Figma 구조화 읽기 전략

> **상세 가이드**: `.claude/agents/00-common/figma-reading-strategy.md`

Figma를 사용하는 모든 에이전트는 다음 전략을 따릅니다:

```
┌─────────────────────────────────────────────────────────────┐
│ 1단계: 구조 파악 (페이지/섹션 레벨)                           │
├─────────────────────────────────────────────────────────────┤
│ get_metadata(nodeId)                                         │
│   └─ 크기 초과 → Bash로 section/frame 태그만 추출           │
│   └─ 최상위 섹션 목록을 표로 정리                            │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ 2단계: 섹션 선택                                             │
├─────────────────────────────────────────────────────────────┤
│ - 요구사항에 맞는 섹션 자동 선택                             │
│ - 또는 상위 에이전트/사용자에게 선택 요청                    │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ 3단계: 선택 섹션 상세 탐색                                    │
├─────────────────────────────────────────────────────────────┤
│ get_metadata(sectionNodeId)                                  │
│   └─ 하위 frame 목록 추출                                    │
│   └─ 필요한 frame만 개별 조회                               │
└─────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────┐
│ 4단계: 컴포넌트 상세 조회                                     │
├─────────────────────────────────────────────────────────────┤
│ get_design_context(componentNodeId)                          │
│   └─ 성공 → 스타일/레이아웃 정보 획득                        │
│   └─ 실패 → get_screenshot으로 시각적 참조                  │
└─────────────────────────────────────────────────────────────┘
```

**적용 대상**: figma-mapper, ux-analyst, gap-detector, view-scaffolder, view-coder, ui-verifier, qa-analyst

---

## 🚀 워크플로우

### 새 기능 구현 (전체 플로우)

```
┌─────────────────────────────────────────────────────────────────┐
│ 01-REQUIREMENTS                                                 │
│  requirements-analyst → ux-analyst → figma-mapper → gap-detector│
│                              ↓ (기능별 spec 완료 후)             │
│  screen-spec-writer x N (화면별 병렬) → doc-sync-verifier       │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 02-DESIGN (병렬 가능 - 4개)                                      │
│  interface-designer ─┬─ api-designer                            │
│                      ├─ state-designer                          │
│                      └─ view-scaffolder                         │
│                           ↓                                     │
│                      컴포넌트 분해 계획 (병렬 구현 그룹 정의)       │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 03-IMPLEMENT (레이어별 병렬)                                     │
│                                                                 │
│  Domain Layer:                                                  │
│    domain-model-coder → domain-usecase-coder                    │
│                                                                 │
│  Data Layer: (Domain 완료 후)                                    │
│    data-dto-coder ─┬─ data-repository-coder                     │
│                    └─ store-coder                               │
│                                                                 │
│  UI Layer: (Domain + Data 완료 후)                               │
│    viewmodel-coder                                              │
│         ↓                                                       │
│    ┌───────────────────────────────────────────────┐           │
│    │ view-coder x N (scaffold 기반 병렬)            │           │
│    │  Group 1: 독립 컴포넌트 (병렬 실행)             │           │
│    │  Group 2: 의존 컴포넌트 (Group 1 완료 후)       │           │
│    │  Group 3: 메인 View (마지막)                   │           │
│    │  + Chrome MCP로 실제 UI 검증 (필수)            │           │
│    │  + 불일치 시 자동 수정 루프                     │           │
│    └───────────────────────────────────────────────┘           │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 04-INTEGRATE (순차)                                             │
│  di-integrator → route-integrator                               │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 05-VERIFY (모두 병렬 + Chrome MCP)                              │
│  code-reviewer ─┬─ func-verifier x N (섹션별)                   │
│                 │    - 요구사항 섹션별 병렬 검증                  │
│                 └─ ui-verifier x N (컴포넌트별)                  │
│                      - 3중 검증: Figma ↔ 코드 ↔ Chrome 렌더링   │
│                      - Chrome MCP로 실제 브라우저 UI 확인       │
│                      - 불일치 시 자동 수정 루프 (최대 3회)       │
└─────────────────────────────────────────────────────────────────┘

📋 `/verify-ui` - UI 검증만 독립 실행 (Chrome MCP 필수)
```

### QA 워크플로우 (E2E 테스트)

```
┌─────────────────────────────────────────────────────────────────┐
│ 06-QA (E2E 테스트)                                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  /qa-plan {기능명}  ← TC 추출 및 플랜만 수립                     │
│       ↓                                                         │
│  ┌─────────────────────────────────────────────┐               │
│  │ qa-analyst                                   │               │
│  │   - spec/ 폴더 분석                          │               │
│  │   - Figma 디자인 분석                        │               │
│  │   - 기능 분할 및 TC 추출                     │               │
│  │   → qa/test-cases.md                        │               │
│  └─────────────────────────────────────────────┘               │
│       ↓                                                         │
│  ┌─────────────────────────────────────────────┐               │
│  │ qa-planner                                   │               │
│  │   - 세션별 분할 + 병렬 그룹 분류             │               │
│  │   - concurrent-browser-mcp 액션 매핑        │               │
│  │   - UI 검증 플랜 (Figma nodeId 포함)        │               │
│  │   → qa/test-plan.md                         │               │
│  └─────────────────────────────────────────────┘               │
│                                                                  │
│  /qa-run {기능명}  ← 플랜 기반 테스트 실행 (병렬)               │
│       ↓                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │ e2e-tester (Group A: 병렬 실행, 독립 인스턴스)           │   │
│  │   ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐       │   │
│  │   │Instance1│ │Instance2│ │Instance3│ │Instance4│       │   │
│  │   │ S-01    │ │ S-02    │ │ S-03    │ │ S-UI    │       │   │
│  │   │독립 세션│ │독립 세션│ │독립 세션│ │독립 세션│       │   │
│  │   └─────────┘ └─────────┘ └─────────┘ └─────────┘       │   │
│  │        ↓ 진정한 동시 실행 (읽기 전용 테스트)             │   │
│  └─────────────────────────────────────────────────────────┘   │
│       ↓ Group A 완료 후                                         │
│  ┌─────────────────────────────────────────────┐               │
│  │ e2e-tester (Group B: 순차 실행)              │               │
│  │   S-MUT-01 → S-MUT-02 (상태 변경 테스트)    │               │
│  └─────────────────────────────────────────────┘               │
│       ↓                                                         │
│  → qa/test-results.md, qa/screenshots/                          │
│                                                                  │
│  /qa {기능명}  ← 전체 QA 워크플로우 (분석 + 플랜 + 실행)        │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘

📋 `/qa` - 전체 QA 워크플로우 (병렬 실행 포함)
📋 `/qa-plan` - TC 추출 및 플랜만 수립
📋 `/qa-run` - 플랜 기반 테스트 실행 (병렬)
📋 `/qa-run --retry` - 실패 TC만 재실행
```

### 작업 유형별 호출

| 작업 유형          | 호출 에이전트                                     |
| ------------------ | ------------------------------------------------- |
| 요구사항만 분석    | 01-requirements 전체                              |
| 설계만             | 02-design 전체                                    |
| UI 변경만          | viewmodel-coder → view-coder → route-integrator   |
| 버그 수정          | 해당 레이어 coder → verify                        |
| Domain 로직 변경   | domain-usecase-coder → di-integrator              |
| API 변경           | data-dto-coder → data-repository-coder            |
| **UI 디자인 검증** | `/implement`에 포함 또는 `/verify-ui`로 독립 실행 |
| **E2E 테스트**     | `/qa` 전체 또는 `/qa-plan` + `/qa-run` 분리 실행  |
| **TC만 추출**      | `/qa-plan` (테스트 플랜까지 수립)                 |
| **테스트만 실행**  | `/qa-run` (기존 플랜 기반)                        |

---

## 📁 산출물 구조

### 개별 기능 스펙 (원본)

```
docs/requirements/{YYYY-MM-DD}-{feature}/
├── spec/              # 01-requirements 단계 산출물
│   ├── _overview.md       # 기능 개요 (requirements-analyst)
│   ├── _screen-feature-map.md  # 화면↔기능 매핑 (screen-spec-writer)
│   ├── {sub-feature}.md   # 기능별 요구사항 + 시나리오
│   │   ├── 요구사항 (requirements-analyst)
│   │   ├── 유저 시나리오 (ux-analyst)
│   │   └── 엣지 케이스 (gap-detector)
│   └── screens/           # 화면별 스펙 (screen-spec-writer, 병렬 생성)
│       ├── main.md            # 메인 화면
│       ├── generating.md      # 생성 중 화면
│       ├── result.md          # 결과 화면
│       └── ...                # 기타 화면별 파일
│
├── design/            # 02-design 단계 산출물
│   └── {sub-feature}.md   # 기능별 통합 설계
│       ├── Domain Layer (interface-designer)
│       ├── API/DTO (api-designer)
│       ├── State (state-designer)
│       └── UI Components (view-scaffolder)
│           ├── 컴포넌트 구조
│           ├── 컴포넌트별 상세 (nodeId, Props)
│           └── 병렬 구현 그룹
│
├── slices/            # 구현 슬라이스 (선택)
│
└── qa/                # 06-qa 단계 산출물
    ├── test-cases.md      # TC 목록 (qa-analyst)
    ├── test-plan.md       # 실행 플랜 (qa-planner)
    ├── test-results.md    # 실행 결과 (e2e-tester)
    └── screenshots/       # 테스트 스크린샷 (e2e-tester)
```

---

## 🎯 단일 책임 원칙

### 각 에이전트의 역할

| 단계 | 에이전트              | 단일 책임                                  |
| ---- | --------------------- | ------------------------------------------ |
| 01   | requirements-analyst  | 기능 요구사항 추출 + spec 문서 수정        |
| 01   | ux-analyst            | 유저 시나리오/화면 흐름 정의               |
| 01   | figma-mapper          | Figma nodeId 매핑만                        |
| 01   | gap-detector          | 미정의 케이스 검출만                       |
| 01   | screen-spec-writer    | 단일 화면 스펙 문서 작성만 (병렬 실행)     |
| 01   | doc-sync-verifier     | 문서 간 일관성 검증 및 동기화만            |
| 02   | interface-designer    | Domain 인터페이스 설계 + design 문서 수정  |
| 02   | api-designer          | API/DTO 스키마 설계만                      |
| 02   | state-designer        | Store/ViewModel 상태 설계만                |
| 02   | view-scaffolder       | View 컴포넌트 분해 계획만 (병렬 그룹 정의) |
| 02   | slice-planner         | 구현 슬라이스 분할만 (커밋 단위 계획)      |
| 03   | domain-model-coder    | Domain 모델 타입만                         |
| 03   | domain-usecase-coder  | Repository 인터페이스 + UseCase만          |
| 03   | data-dto-coder        | DTO + Mapper만                             |
| 03   | data-repository-coder | Repository 구현체만                        |
| 03   | store-coder           | Zustand Store만                            |
| 03   | viewmodel-coder       | ViewModel Hook만                           |
| 03   | view-coder            | 지정된 단일 View 컴포넌트만 (병렬 실행)    |
| 04   | di-integrator         | DI Container 등록만                        |
| 04   | route-integrator      | 라우팅 설정만                              |
| 05   | code-reviewer         | 코드 품질 검증만                           |
| 05   | func-verifier         | 지정된 단일 섹션 요구사항 검증만 (병렬 실행) |
| 05   | ui-verifier           | 지정된 단일 컴포넌트 UI 검증만 (병렬 실행) |
| 06   | qa-analyst            | spec/ 폴더 분석 및 TC 추출만               |
| 06   | qa-planner            | concurrent-browser-mcp 액션 매핑 및 플랜 수립만 |
| 06   | e2e-tester            | 테스트 플랜 기반 E2E 테스트 실행만         |

### 금지 사항 (에이전트 간 경계)

- **requirements-analyst**: Figma 매핑 금지 (figma-mapper 담당), 화면별 문서 작성 금지 (screen-spec-writer 담당)
- **figma-mapper**: 유저 시나리오 작성 금지 (ux-analyst 담당)
- **screen-spec-writer**: 기능별 요구사항 정의 금지 (requirements-analyst 담당), design 문서 작성 금지
- **doc-sync-verifier**: 문서 내용 작성/수정 금지 (값 동기화만), 새 태그 추가 금지 (기존 태그 검증만)
- **interface-designer**: API/DTO 설계 금지 (api-designer 담당)
- **data-dto-coder**: Repository 구현 금지 (data-repository-coder 담당)
- **viewmodel-coder**: View 구현 금지 (view-coder 담당)
- **code-reviewer**: 기능 검증 금지 (func-verifier 담당)
- **qa-analyst**: 테스트 플랜 수립 금지 (qa-planner 담당)
- **qa-planner**: 테스트 실행 금지 (e2e-tester 담당)
- **e2e-tester**: TC/플랜 수정 금지, 코드 수정 금지 (리포트만)

---

## 💡 핵심 원칙

### 1. Clean Architecture

```
UI Layer (ui/features, ui/components)
    ↓ depends on
Domain Layer (domain/models, domain/usecases)
    ↑ implements
Data Layer (data/repositories, data/infrastructures, data/stores)
```

### 2. 프로젝트 규칙

모든 에이전트가 준수해야 하는 규칙:

- ✅ `type` 사용 (`interface` 금지)
- ✅ StyleX 스타일링 (`stylex.create()`, `stylex.props()`)
- ✅ RDS/KPDS 컴포넌트 활용
- ✅ `useNavigate()` from react-router-dom
- ✅ `useInjection()` for DI
- ✅ EventPublisher로 ViewModel → View 이벤트 전달
- ✅ **Figma 디자인 가이드 100% 준수** (nodeId가 있으면 반드시 조회)
- ✅ **Chrome MCP로 실제 UI 검증** (view-coder, ui-verifier 필수)

### 3. 병렬 실행 가능 에이전트

```
# 같은 단계 내에서 병렬 실행 가능한 조합
01-requirements:
  - screen-spec-writer x N (화면별 병렬)
    - main.md, generating.md, result.md 등 화면별 동시 실행
    - gap-detector 완료 후 실행
    - 모든 화면 완료 후 doc-sync-verifier 실행

02-design:
  - interface-designer + api-designer + state-designer + view-scaffolder (모두 병렬)

03-implement:
  - data-dto-coder + store-coder (병렬)
  - data-repository-coder + store-coder (병렬)
  - view-coder x N (scaffold 기반 병렬, 그룹별)
    - Group 1: 독립 컴포넌트들 동시 실행
    - Group 2: Group 1 완료 후 의존 컴포넌트
    - Group 3: 메인 View (마지막)
    - 각 view-coder: Chrome MCP로 실제 UI 검증 필수

05-verify:
  - code-reviewer + func-verifier x N + ui-verifier x N (모두 병렬)
  - func-verifier는 섹션별로 병렬 실행
  - ui-verifier는 컴포넌트별로 병렬 실행
    - 3중 검증: Figma ↔ 코드 ↔ Chrome 렌더링
    - 불일치 시 자동 수정 루프 (최대 3회)

06-qa: (병렬 + 순차 혼합, concurrent-browser-mcp)
  - qa-analyst → qa-planner (순차)
  - e2e-tester 병렬 실행:
    - Group A (읽기 전용): 세션별 병렬 실행 (독립 브라우저 인스턴스)
    - Group B (상태 변경): 순차 실행 (충돌 방지)
    - 각 세션: browser_create_instance()로 완전 격리된 브라우저 생성
    - 최대 20개 인스턴스 지원 (권장 10개)
```

---

## 🔀 슬라이스 기반 워크플로우 (대안)

기존 `/implement`의 대안으로, **커밋 단위 점진적 구현**이 필요할 때 사용합니다.

### 언제 사용하나요?

| 상황 | 권장 워크플로우 |
|------|----------------|
| 빠른 전체 구현 | `/implement` (기존) |
| 리뷰 용이한 커밋 분리 | `/slice-plan` + `/slice-implement` |
| 중간 중단 후 재개 가능 | `/slice-plan` + `/slice-implement` |

### 슬라이스 워크플로우

```
┌─────────────────────────────────────────────────────────────────┐
│ 01-REQUIREMENTS                                                 │
│  /spec {기능명}                                                 │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 02-DESIGN                                                       │
│  /system-design {기능명}                                        │
│  /slice-plan {기능명}  ← 슬라이스 분할                          │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 03-IMPLEMENT + 04-INTEGRATE + 05-VERIFY (슬라이스 단위)         │
│                                                                 │
│  /slice-implement {기능명}                                      │
│       ↓                                                         │
│  ┌─────────────────────────────────────────────┐               │
│  │ Slice 01: Domain Models       → 커밋 1     │               │
│  │ Slice 02: Domain UseCase      → 커밋 2     │               │
│  │ Slice 03: Data Layer          → 커밋 3     │               │
│  │ Slice 04: Store               → 커밋 4     │               │
│  │ Slice 05: ViewModel           → 커밋 5     │               │
│  │ Slice 06: View Components     → 커밋 6     │               │
│  │ Slice 07: Integration         → 커밋 7     │               │
│  └─────────────────────────────────────────────┘               │
│                                                                 │
│  각 슬라이스: 구현 → 검증 → 커밋 → 상태 업데이트               │
└─────────────────────────────────────────────────────────────────┘
```

### 슬라이스 커맨드

| 커맨드 | 설명 |
|--------|------|
| `/slice-plan {기능명}` | spec/ + design/ → 슬라이스 분할 |
| `/slice-implement {기능명}` | 다음 대기 슬라이스 구현 (기본) |
| `/slice-implement {기능명} --slice=N` | 특정 슬라이스만 구현 |
| `/slice-implement {기능명} --all` | 모든 대기 슬라이스 순차 구현 |

### 슬라이스 산출물

```
docs/requirements/{YYYY-MM-DD}-{feature}/
├── spec/                # 요구사항 명세
├── design/              # 기술 설계
└── slices/              # 슬라이스 계획
    ├── _index.md        # 진행 상태 추적
    ├── slice-01-domain-models.md
    ├── slice-02-domain-usecase.md
    ├── slice-03-data-layer.md
    ├── slice-04-store.md
    ├── slice-05-viewmodel.md
    ├── slice-06-view-*.md
    └── slice-07-integration.md
```

### 장단점 비교

| 항목 | /implement | /slice-implement |
|------|------------|------------------|
| 커밋 | 한 번에 전체 | 슬라이스별 개별 |
| 리뷰 용이성 | 대규모 변경 | 작은 단위 리뷰 |
| 중단/재개 | 어려움 | 슬라이스 단위 재개 |
| 속도 | 빠름 (병렬) | 약간 느림 (순차) |
| 컨텍스트 관리 | 암묵적 | 파일 기반 (명시적) |

---

## 🤔 FAQ

### Q: 에이전트가 너무 많지 않나요?

A: 단일 책임으로 분리하면:

- 각 에이전트의 역할이 명확해져 실수 감소
- 병렬 실행으로 전체 작업 속도 향상
- 특정 부분만 재실행 가능

### Q: 인터페이스를 수정하고 싶습니다

A: 해당 coder가 직접 수정하면 안 됩니다.

1. Orchestrator에게 인터페이스 변경 필요 보고
2. interface-designer (또는 api-designer) 재호출
3. 영향받는 coder들 재호출

### Q: 버그 수정에도 모든 에이전트를 호출해야 하나요?

A: 아니요. 버그 위치에 따라 해당 coder만 호출:

- UI 버그 → view-coder 또는 viewmodel-coder
- 비즈니스 로직 → domain-usecase-coder
- 데이터 변환 → data-dto-coder 또는 data-repository-coder

---

## 🔗 문서 Cross-reference 링크

문서가 여러 파일로 분할되면서 **동일 정보가 중복**될 수 있습니다.
이를 관리하기 위해 **Cross-reference 링크** 시스템을 사용합니다.

### 링크 형식

```markdown
<!-- 동일 정보가 있는 다른 위치를 표시 -->
최대 100장까지 보유 가능 <!-- @sync: design/ticket.md#max-count -->
```

또는 섹션 상단에 관련 문서 목록:

```markdown
## 3. UI 텍스트

<!-- @related: spec/ticket.md#ui-text, design/_shared.md#messages -->
```

### 링크 활용

1. **수정 시**: 에이전트가 `@sync`, `@related` 태그를 파싱해서 관련 문서 자동 탐색
2. **검증 시**: 링크된 문서 간 값 비교로 불일치 감지
3. **가독성**: 개발자가 관련 문서를 쉽게 찾을 수 있음

### 문서 수정 담당 에이전트

| 문서 유형 | 담당 에이전트 |
|----------|--------------|
| spec/ 폴더 | `requirements-analyst` |
| design/ 폴더 | `interface-designer` |

수정 시 에이전트가 `@sync`, `@related` 태그를 따라가서 관련 문서도 함께 수정합니다.

---

## 📚 참고 자료

- 프로젝트 규칙: `CLAUDE.md`
- 개별 기능 스펙: `docs/requirements/{YYYY-MM-DD}-{feature}/spec/`, `design/`
