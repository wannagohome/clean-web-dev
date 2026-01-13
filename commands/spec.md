# 요구사항 명세서 작성

기획 문서를 분석하여 **기능별로 분할된 spec 문서**를 작성합니다.

---

## ⚠️ 필수 규칙

**절대 직접 작업하지 마세요.** 모든 작업은 반드시 `Task` tool을 사용하여 sub agent에게 위임해야 합니다.

- ❌ 직접 Confluence/Figma 분석 금지 → Task tool로 해당 agent 호출
- ❌ 직접 spec 파일 작성 금지 → Task tool로 해당 agent 호출

---

## 입력 정보

- 기능명: $ARGUMENTS
- Confluence 또는 Figma 링크가 있으면 함께 전달해주세요

## 디렉토리 구조

스펙 문서는 **기능별로 분할**되어 생성됩니다:

```
docs/requirements/{YYYY-MM-DD}-{feature}/
├── README.md                 # 전체 개요 + 문서 목차
└── spec/                     # 요구사항 명세 (기능별)
    ├── _overview.md          # 프로젝트 개요, NFR, 용어집
    ├── {feature-1}.md        # 기능1 요구사항
    ├── {feature-2}.md        # 기능2 요구사항
    ├── ...
    └── screens.md            # 화면 구성 + Figma 매핑
```

**예시**:
- 기능명: "AI 스튜디오" → `docs/requirements/2025-01-08-ai-studio/`
  - `spec/ticket.md` - 사용권 시스템
  - `spec/referral.md` - 레퍼럴 시스템
  - `spec/generation.md` - AI 이미지 생성

## 실행 순서

### Step 1: 기능 요구사항 추출 및 기능 분류

**반드시 Task tool을 사용하여** requirements-analyst agent를 호출하세요:

```
Task tool 호출:
- subagent_type: "requirements-analyst"
- prompt: "다음 기능의 요구사항을 추출하고 기능별로 분류해주세요: {기능명}
  - Confluence 링크: {있으면 전달}
  - 기능 개요, 비즈니스 정책, 수락 기준 추출
  - 관련 기능끼리 그룹화하여 기능별 파일로 분리
  - 출력 경로: docs/requirements/{YYYY-MM-DD}-{feature}/
    - README.md (전체 개요 + 목차)
    - spec/_overview.md (프로젝트 개요, NFR, 용어집)
    - spec/{sub-feature}.md (기능별 요구사항)"
```

### Step 2: 유저 시나리오 정의

**반드시 Task tool을 사용하여** ux-analyst agent를 호출하세요:

```
Task tool 호출:
- subagent_type: "ux-analyst"
- prompt: "다음 기능의 유저 시나리오를 정의하고 해당 기능 파일에 추가해주세요: {기능명}
  - spec 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - 화면 흐름, 유저 액션, 상태별 UI 정의
  - 각 시나리오를 관련 기능 파일에 추가"
```

### Step 3: Figma 매핑

**반드시 Task tool을 사용하여** figma-mapper agent를 호출하세요:

```
Task tool 호출:
- subagent_type: "figma-mapper"
- prompt: "다음 기능의 Figma 디자인을 매핑해주세요: {기능명}
  - Figma 링크: {있으면 전달}
  - spec 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - 화면별 nodeId 매핑
  - spec/screens.md에 Figma 매핑 추가"
```

### Step 4: 엣지 케이스 검출

**반드시 Task tool을 사용하여** gap-detector agent를 호출하세요:

```
Task tool 호출:
- subagent_type: "gap-detector"
- prompt: "다음 기능의 미정의 케이스를 검출해주세요: {기능명}
  - spec 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - 에러 케이스, 경계값, 네트워크 실패 등 확인
  - 누락된 케이스를 해당 기능 파일에 추가"
```

### Step 5: 화면별 스펙 문서 생성 (병렬)

**반드시 Task tool을 사용하여** screen-spec-writer agent를 **병렬로** 호출하세요:

```
# 병렬 실행: 한 번의 응답에서 여러 Task tool 호출
# 화면 목록은 Step 1~4에서 파악된 정보 기반

Task tool 호출 (병렬 1):
- subagent_type: "screen-spec-writer"
- prompt: "화면 스펙 문서 작성: {화면1}
  - spec 폴더: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - 출력: spec/screens/{화면1}.md"

Task tool 호출 (병렬 2):
- subagent_type: "screen-spec-writer"
- prompt: "화면 스펙 문서 작성: {화면2}
  - spec 폴더: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - 출력: spec/screens/{화면2}.md"

# ... 모든 화면에 대해 병렬 호출
```

**중요**: 모든 screen-spec-writer는 **단일 메시지에서 병렬로** 호출해야 합니다.

### Step 6: 문서 동기화 검증

**반드시 Task tool을 사용하여** doc-sync-verifier agent를 호출하세요:

```
Task tool 호출:
- subagent_type: "doc-sync-verifier"
- prompt: "다음 기능의 문서 동기화를 검증해주세요: {기능명}
  - spec 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - @sync 태그 값 동기화 검증
  - @related 태그 참조 유효성 검사
  - Figma nodeId 중복 검사
  - FR 커버리지 검사"
```

## 출력 구조

sub agent들이 작성한 파일:
```
docs/requirements/{YYYY-MM-DD}-{feature}/
├── README.md                 # 전체 개요 (requirements-analyst)
└── spec/
    ├── _overview.md          # 프로젝트 개요, NFR (requirements-analyst)
    ├── _screen-feature-map.md # 화면↔기능 매핑 (screen-spec-writer)
    ├── {feature-1}.md        # 기능1 요구사항 + 시나리오 + 엣지케이스
    ├── {feature-2}.md        # 기능2 요구사항 + 시나리오 + 엣지케이스
    ├── screens.md            # 화면 구성 + Figma 매핑 (figma-mapper)
    └── screens/              # 화면별 스펙 (screen-spec-writer, 병렬 생성)
        ├── main.md
        ├── generating.md
        ├── result.md
        └── ...
```

## 기능 분류 가이드라인

하나의 기능 파일에는 **밀접하게 관련된 요구사항**을 묶습니다:

| 분류 기준 | 예시 |
|----------|------|
| 핵심 리소스 | 티켓(사용권), 이미지, 사용자 |
| 비즈니스 프로세스 | 생성 흐름, 결제 흐름, 인증 흐름 |
| 사용자 여정 | 온보딩, 공유/레퍼럴, 결과 확인 |

**파일 크기 목표**: 각 파일 200~400 lines (한 번에 파악 가능한 분량)

## 다음 단계

spec 작성 완료 후 사용자에게 안내:
- `/sync-docs {기능명}` - 문서 동기화 재검증 (필요 시)
- `/system-design {기능명}` - 기술 설계로 진행
- `/implement {기능명}` - 전체 구현 워크플로우 시작
