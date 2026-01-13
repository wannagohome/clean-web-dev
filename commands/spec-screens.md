# 화면별 스펙 문서 생성

기능별 spec 문서를 기반으로 **화면별로 분할된 스펙 문서**를 병렬로 생성합니다.

---

## ⚠️ 필수 규칙

**절대 직접 작업하지 마세요.** 모든 작업은 반드시 `Task` tool을 사용하여 sub agent에게 위임해야 합니다.

- ❌ 직접 화면 문서 작성 금지 → Task tool로 screen-spec-writer 호출
- ❌ 직접 동기화 검증 금지 → Task tool로 doc-sync-verifier 호출

---

## 입력 정보

- 기능명: $ARGUMENTS
- 옵션: `--screen={화면명}` (특정 화면만 생성)
- 옵션: `--no-sync` (동기화 검증 생략)

## 전제 조건

이 커맨드 실행 전에 다음이 완료되어야 합니다:

- `/spec {기능명}` 완료 → 기능별 spec 파일 존재
- `spec/*.md` 파일에 FR-XXX, EC-XXX 정의
- `spec/screens.md` 또는 Figma nodeId 매핑 정보

## 디렉토리 구조

화면별 문서는 **spec/screens/** 폴더에 생성됩니다:

```
docs/requirements/{YYYY-MM-DD}-{feature}/
└── spec/
    ├── _overview.md              # 프로젝트 개요 (기존)
    ├── _screen-feature-map.md    # 화면↔기능 매핑 (신규)
    ├── {feature-1}.md            # 기능별 요구사항 (기존)
    └── screens/                  # 화면별 스펙 (신규)
        ├── main.md               # 메인 화면
        ├── generating.md         # 생성 중 화면
        ├── result.md             # 결과 화면
        └── ...
```

## 실행 순서

### Step 1: 화면 목록 확인

spec 폴더에서 화면 정보를 수집합니다:

```
1. spec/screens.md 읽기 → 화면 목록 추출
2. 또는 기능별 spec 파일에서 화면 관련 정보 추출
3. Figma nodeId 매핑 정보 확인
```

**화면 예시**:
- main: 메인 화면 (테마 선택, 사용권 표시)
- generating: 생성 중 화면
- result: 결과 화면
- share-landing: 공유 랜딩 페이지
- terms: 약관 상세 페이지
- modals: 모달/바텀시트 모음

### Step 2: 화면별 문서 병렬 생성

**반드시 Task tool을 사용하여** screen-spec-writer agent를 **병렬로** 호출하세요:

```
# 병렬 실행: 한 번의 응답에서 여러 Task tool 호출
Task tool 호출 (병렬 1):
- subagent_type: "screen-spec-writer"
- prompt: "다음 화면의 스펙 문서를 작성해주세요: main
  - spec 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - Figma nodeId: {nodeId}
  - 출력: spec/screens/main.md"

Task tool 호출 (병렬 2):
- subagent_type: "screen-spec-writer"
- prompt: "다음 화면의 스펙 문서를 작성해주세요: generating
  - spec 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - Figma nodeId: {nodeId}
  - 출력: spec/screens/generating.md"

Task tool 호출 (병렬 3):
- subagent_type: "screen-spec-writer"
- prompt: "다음 화면의 스펙 문서를 작성해주세요: result
  - spec 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - Figma nodeId: {nodeId}
  - 출력: spec/screens/result.md"

# ... 모든 화면에 대해 병렬 호출
```

**중요**: 모든 screen-spec-writer는 **단일 메시지에서 병렬로** 호출해야 합니다.

### Step 3: 화면-기능 매핑 테이블 생성

화면별 문서 생성 후, 매핑 테이블을 생성합니다:

```
파일: spec/_screen-feature-map.md

내용:
| 화면 | 파일 | 관련 기능 (FR) | Figma nodeId |
|------|------|---------------|--------------|
| 메인 | screens/main.md | FR-001, FR-002 | 6352:7027 |
| 생성 중 | screens/generating.md | FR-005 | 6352:7123 |
| 결과 | screens/result.md | FR-006, FR-007 | 6352:7234 |
```

### Step 4: 문서 동기화 검증

**반드시 Task tool을 사용하여** doc-sync-verifier agent를 호출하세요:

```
Task tool 호출:
- subagent_type: "doc-sync-verifier"
- prompt: "다음 기능의 문서 동기화를 검증해주세요: {기능명}
  - spec 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - design 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/design/
  - @sync 태그 값 동기화 검증
  - @related 태그 참조 유효성 검사
  - Figma nodeId 중복 검사
  - FR 커버리지 검사"
```

**참고**: `--no-sync` 옵션 지정 시 이 단계를 생략합니다.

## 출력 구조

sub agent들이 작성한 파일:

```
docs/requirements/{YYYY-MM-DD}-{feature}/
└── spec/
    ├── _screen-feature-map.md    # 화면↔기능 매핑 테이블 (신규)
    └── screens/                  # 화면별 스펙 (신규, 병렬 생성)
        ├── main.md               # 메인 화면 (screen-spec-writer)
        ├── generating.md         # 생성 중 화면 (screen-spec-writer)
        ├── result.md             # 결과 화면 (screen-spec-writer)
        ├── share-landing.md      # 공유 랜딩 (screen-spec-writer)
        ├── terms.md              # 약관 상세 (screen-spec-writer)
        └── modals.md             # 모달/바텀시트 (screen-spec-writer)
```

## 화면 분류 가이드라인

화면 파일 분할 기준:

| 분류 기준 | 예시 |
|----------|------|
| 독립된 라우트 | /ai-studio, /ai-studio/share/:id |
| 페이지 내 상태 변화 | main → generating → result |
| 오버레이 UI | 모달, 바텀시트, 토스트 묶음 |

**파일 크기 목표**: 각 파일 100~200 lines

## 옵션 사용 예시

```bash
# 전체 화면 문서 생성
/spec-screens ai-studio

# 특정 화면만 생성
/spec-screens ai-studio --screen=main

# 동기화 검증 생략 (빠른 생성만)
/spec-screens ai-studio --no-sync
```

## 다음 단계

화면별 스펙 작성 완료 후 사용자에게 안내:
- `/sync-docs {기능명}` - 동기화 재검증 (필요 시)
- `/system-design {기능명}` - 기술 설계로 진행
