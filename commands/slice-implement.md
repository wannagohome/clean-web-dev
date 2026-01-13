# 슬라이스 단위 구현

슬라이스 계획에 따라 **한 슬라이스씩 구현하고 커밋**합니다.

---

## 개요

이 커맨드는 `/slice-plan`으로 생성된 슬라이스를 순차적으로 구현합니다.
각 슬라이스 완료 시 **자동으로 커밋**되어 리뷰 친화적인 히스토리를 만듭니다.

---

## ⚠️ 필수 규칙

**절대 직접 작업하지 마세요.** 모든 작업은 반드시 `Task` tool을 사용하여 sub agent에게 위임해야 합니다.

---

## 입력 정보

- 기능명: $ARGUMENTS의 첫 번째 값
- 옵션:
  - (기본값): 다음 대기 슬라이스부터 이어서 구현
  - `--slice={N}`: 특정 슬라이스만 구현 (예: --slice=01)
  - `--all`: 모든 대기 슬라이스 순차 구현

---

## 사전 조건 확인

### Step 0: 슬라이스 계획 확인

```
Task tool 호출:
- subagent_type: "Explore"
- prompt: "다음 기능의 슬라이스 계획을 확인해주세요: {기능명}
  - docs/requirements/{날짜}-{feature}/slices/_index.md 읽기
  - 현재 진행 상태 파악
  - 다음 실행할 슬라이스 결정:
    - 기본값: 첫 번째 '⏳ 대기' 슬라이스 (이어서 구현)
    - --slice=N 옵션: 해당 슬라이스
    - --all 옵션: 모든 '⏳ 대기' 슬라이스"
```

슬라이스 계획이 없으면:
- `/slice-plan {기능명}` 먼저 실행 안내

---

## 실행 순서 (슬라이스당)

### Phase 1: 슬라이스 문서 확인

```
Task tool 호출:
- subagent_type: "Explore"
- prompt: "다음 슬라이스의 구현 범위를 확인해주세요:
  - 슬라이스 파일: docs/requirements/{날짜}-{feature}/slices/slice-{N}-*.md
  - design 폴더: docs/requirements/{날짜}-{feature}/design/
  - 구현할 파일 목록
  - 참조할 인터페이스
  - 의존하는 이전 슬라이스 확인"
```

### Phase 2: _index.md 상태 업데이트 (진행중)

```
Task tool 호출:
- subagent_type: "Explore"
- prompt: "슬라이스 상태를 '🔄 진행중'으로 업데이트:
  - 파일: docs/requirements/{날짜}-{feature}/slices/_index.md
  - 슬라이스 {N}의 상태를 ⏳ → 🔄 로 변경"
```

### Phase 3: 슬라이스 유형별 구현

슬라이스 유형에 따라 적절한 coder agent 호출:

#### Domain Models 슬라이스

```
Task tool 호출:
- subagent_type: "domain-model-coder"
- prompt: "다음 슬라이스를 구현해주세요: {슬라이스명}
  - 슬라이스 파일: docs/requirements/{날짜}-{feature}/slices/slice-{N}-*.md
  - design 폴더: docs/requirements/{날짜}-{feature}/design/
  - 슬라이스 파일에 명시된 파일만 생성
  - 슬라이스 범위 외 작업 금지"
```

#### Domain UseCase 슬라이스

```
Task tool 호출:
- subagent_type: "domain-usecase-coder"
- prompt: "다음 슬라이스를 구현해주세요: {슬라이스명}
  - 슬라이스 파일: docs/requirements/{날짜}-{feature}/slices/slice-{N}-*.md
  - design 폴더: docs/requirements/{날짜}-{feature}/design/
  - 슬라이스 파일에 명시된 파일만 생성"
```

#### Data Layer 슬라이스

```
Task tool 병렬 호출 (슬라이스 파일에 정의된 범위에 따라):

1. subagent_type: "data-dto-coder"
   prompt: "DTO/Mapper 구현 (슬라이스 범위 내)"

2. subagent_type: "data-repository-coder"
   prompt: "Repository 구현체 (슬라이스 범위 내)"
```

#### Store 슬라이스

```
Task tool 호출:
- subagent_type: "store-coder"
- prompt: "다음 슬라이스를 구현해주세요: {슬라이스명}
  - 슬라이스 파일: docs/requirements/{날짜}-{feature}/slices/slice-{N}-*.md"
```

#### ViewModel 슬라이스

```
Task tool 호출:
- subagent_type: "viewmodel-coder"
- prompt: "다음 슬라이스를 구현해주세요: {슬라이스명}
  - 슬라이스 파일: docs/requirements/{날짜}-{feature}/slices/slice-{N}-*.md
  - spec 폴더: docs/requirements/{날짜}-{feature}/spec/
  - design 폴더: docs/requirements/{날짜}-{feature}/design/"
```

#### View 슬라이스 (Chrome MCP 검증 필수)

> **핵심**: View 슬라이스는 반드시 **Chrome MCP로 실제 UI 검증** 후 완료합니다.

**사전 조건: 개발 서버 확인**
```
Chrome MCP list_pages()로 브라우저 상태 확인
→ 개발 서버(localhost:5173)가 없으면 사용자에게 `pnpm dev` 요청
```

**컴포넌트별 병렬 구현 + Chrome MCP 검증**
```
┌─────────────────────────────────────────────────────────────┐
│ View 슬라이스 - 컴포넌트별 병렬 호출 (한 메시지에서 동시 호출) │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Task(view-coder, component: A) ─┬─ 동시 실행                 │
│ Task(view-coder, component: B) ─┤                           │
│ Task(view-coder, component: C) ─┘                           │
│                                                              │
│ 각 view-coder 내부 프로세스:                                  │
│  1. Figma 디자인 조회 (get_design_context, get_screenshot)   │
│  2. 컴포넌트 구현 (StyleX)                                   │
│  3. pnpm compile && pnpm build                               │
│  4. Chrome MCP 실제 UI 검증 ← 필수                           │
│  5. 불일치 발견 시 자동 수정 루프 (최대 3회)                   │
└─────────────────────────────────────────────────────────────┘
```

```
Task tool 병렬 호출:

1. subagent_type: "view-coder"
   prompt: "다음 컴포넌트를 구현해주세요: {Component1}
     - 슬라이스 파일: docs/requirements/{날짜}-{feature}/slices/slice-{N}-*.md
     - design 폴더: docs/requirements/{날짜}-{feature}/design/
     - Figma nodeId: {nodeId1}
     ⚠️ 반드시 Chrome MCP로 실제 UI 검증 후 완료"

2. subagent_type: "view-coder"
   prompt: "다음 컴포넌트를 구현해주세요: {Component2}
     - 슬라이스 파일: docs/requirements/{날짜}-{feature}/slices/slice-{N}-*.md
     - design 폴더: docs/requirements/{날짜}-{feature}/design/
     - Figma nodeId: {nodeId2}
     ⚠️ 반드시 Chrome MCP로 실제 UI 검증 후 완료"
```

**Chrome MCP 검증 필수 사항:**
```
✅ take_screenshot(): 브라우저 렌더링 캡처
✅ get_screenshot(nodeId): Figma 디자인 캡처
✅ 시각적 비교: 레이아웃, 간격, 색상, 타이포그래피
✅ 불일치 시: 자동 수정 → 재컴파일 → reload → 재확인
```

#### Integration 슬라이스

```
Task tool 순차 호출:

1. subagent_type: "di-integrator"
   prompt: "DI Container 등록 (슬라이스 범위 내)"

2. subagent_type: "route-integrator"
   prompt: "라우팅 설정 (슬라이스 범위 내)"
```

### Phase 4: 슬라이스 검증

```
Task tool 호출:
- subagent_type: "code-reviewer"
- prompt: "다음 슬라이스의 코드를 검증해주세요:
  - 슬라이스 파일: docs/requirements/{날짜}-{feature}/slices/slice-{N}-*.md
  - pnpm compile 실행
  - pnpm build 실행
  - pnpm lint 실행
  - 프로젝트 규칙 준수 확인"
```

**검증 실패 시**:
1. 해당 coder agent 재호출
2. 최대 2회 재시도
3. 그래도 실패하면 사용자에게 보고

### Phase 5: 커밋 생성

검증 통과 후 **자동 커밋**:

```
git add {슬라이스에서 생성/수정된 파일들}
git commit -m "feat({feature}): {슬라이스 설명}

- {변경사항 1}
- {변경사항 2}

Slice: {N}/{total}
Related AC: {AC-XX}"
```

### Phase 6: _index.md 상태 업데이트 (완료)

```
Task tool 호출:
- subagent_type: "Explore"
- prompt: "슬라이스 상태를 '✅ 완료'로 업데이트:
  - 파일: docs/requirements/{날짜}-{feature}/slices/_index.md
  - 슬라이스 {N}의 상태를 🔄 → ✅ 로 변경
  - 커밋 해시 기록"
```

### Phase 7: 완료 보고 및 다음 안내

슬라이스 하나 완료 후 사용자에게 보고하고 **다음 슬라이스 진행 여부를 확인**합니다.

---

## 슬라이스 완료 후 출력

```markdown
## 슬라이스 {N} 구현 완료

### 변경 사항
- 생성된 파일: {N}개
- 수정된 파일: {N}개

### 커밋 정보
- 해시: abc1234
- 메시지: feat({feature}): {슬라이스 설명}

### 진행 상태
| # | 슬라이스 | 상태 |
|---|----------|------|
| 01 | Domain Models | ✅ 완료 |
| 02 | Domain UseCase | ✅ 완료 |
| 03 | Data Layer | ✅ 완료 ← 방금 완료 |
| 04 | Store | ⏳ 대기 ← 다음 |
| ... | ... | ... |

### 다음 단계
- 다음 슬라이스 구현: `/slice-implement {feature}`
- 특정 슬라이스: `/slice-implement {feature} --slice=04`
- 남은 모든 슬라이스: `/slice-implement {feature} --all`
```

---

## 전체 완료 시 출력

```markdown
## 🎉 모든 슬라이스 구현 완료

### 커밋 히스토리
| # | 커밋 | 메시지 |
|---|------|--------|
| 01 | abc1234 | feat({feature}): Add domain models |
| 02 | def5678 | feat({feature}): Add usecase and repository interface |
| ... | ... | ... |

### 총 {N}개 커밋으로 분리됨

### 검증 명령어
- 전체 기능 검증: `/verify {feature}`
- UI 디자인 검증: `/verify-ui {feature}`
```

---

## 오류 처리

### 의존 슬라이스 미완료

```
⚠️ 슬라이스 03은 슬라이스 02에 의존합니다.
슬라이스 02가 아직 완료되지 않았습니다.

옵션:
1. 슬라이스 02부터 실행: /slice-implement {feature} --slice=02
2. 이전 슬라이스 모두 실행: /slice-implement {feature} --all
```

### 컴파일/린트 실패

```
⚠️ 슬라이스 03 검증 실패

오류:
- pnpm compile: 타입 에러 2개
- pnpm build: 빌드 에러 0개
- pnpm lint: 경고 1개

자동 수정 시도 중... (1/2)
```

### 충돌하는 변경사항

```
⚠️ 슬라이스에서 수정하려는 파일이 이미 변경되었습니다.

영향받는 파일:
- src/domain/models/Feature.ts

옵션:
1. 기존 변경 유지하고 슬라이스 스킵
2. 슬라이스 내용으로 덮어쓰기
3. 수동 해결 후 재실행
```

---

## 핵심 규칙

- ✅ 한 슬라이스 완료 후 반드시 커밋
- ✅ 슬라이스 파일에 명시된 범위만 구현
- ✅ 검증 통과 후에만 커밋
- ✅ _index.md 상태 실시간 업데이트
- ✅ **View 슬라이스는 Chrome MCP로 실제 UI 검증 필수**
- ✅ **컴포넌트별 병렬 구현** (view-coder x N 동시 호출)
- ✅ **Figma 디자인 가이드 100% 준수** (nodeId가 있으면 반드시 조회)
- ✅ **불일치 발견 시 자동 수정 루프 실행** (최대 3회)
- ⛔ 슬라이스 범위 외 작업 금지
- ⛔ 의존 슬라이스 미완료 시 진행 금지
- ⛔ 검증 실패 상태로 커밋 금지
- ⛔ **Chrome 렌더링 확인 없이 View 슬라이스 완료 금지**
