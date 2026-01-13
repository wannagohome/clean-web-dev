---
name: qa
description: 문서 분석부터 E2E 테스트 실행까지 전체 QA 워크플로우를 실행합니다.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Task, mcp__figma-dev-mode-mcp-server__*, mcp__concurrent-browser__*
---

# /qa 커맨드

## 사용법

```
/qa {기능명}
```

예시:
```
/qa 마이 루틴
/qa AI 스튜디오
```

---

## 전제 조건

- `docs/requirements/{날짜}-{feature}/spec/` 폴더 존재
  - `spec/*.md` 기능별 요구사항 파일
  - `spec/screens/*.md` 화면별 스펙 파일 (UI TC 추출용)
  - `spec/_screen-feature-map.md` 화면↔기능 매핑 테이블
- 구현된 코드 존재 (`/implement` 완료)
- 개발 서버 실행 가능 (`pnpm dev`)

---

## ⚠️ 필수 규칙

**절대 직접 작업하지 마세요.** 모든 작업은 반드시 `Task` tool을 사용하여 sub agent에게 위임해야 합니다.

- ❌ 직접 TC 추출 금지 → Task tool로 qa-analyst 호출
- ❌ 직접 플랜 수립 금지 → Task tool로 qa-planner 호출
- ❌ 직접 테스트 실행 금지 → Task tool로 e2e-tester 호출

### 동시 실행 제한 (Compact Error 방지)

```
┌─────────────────────────────────────────────────────────────┐
│ ⚠️ 동시 실행 Task 수: 최대 5개                              │
├─────────────────────────────────────────────────────────────┤
│ - 한 번에 5개 이상의 Task를 동시 실행하지 마세요            │
│ - 세션이 많으면 5개씩 배치로 나눠서 순차 실행               │
│ - 각 배치 완료 후 다음 배치 실행                           │
│                                                              │
│ 예시:                                                       │
│   Batch 1: Task(S-01~S-05) → 완료 대기                      │
│   Batch 2: Task(S-06), Task(S-UI) → 완료 대기               │
└─────────────────────────────────────────────────────────────┘
```

### 환경 제약 TC 처리

```
┌─────────────────────────────────────────────────────────────┐
│ ⚠️ 환경 제약으로 TC를 스킵하지 않습니다                      │
├─────────────────────────────────────────────────────────────┤
│ - qa-planner가 각 환경 제약 TC에 대해 테스트 대안 수립      │
│ - e2e-tester가 대안에 따라 테스트 실행                      │
│ - 대안 예시: 모킹 주입, 로그 확인, 상태 설정 등             │
└─────────────────────────────────────────────────────────────┘
```

---

## 실행 워크플로우

```
┌─────────────────────────────────────────────────────────────────┐
│ Phase 1: 분석 및 계획                                            │
├─────────────────────────────────────────────────────────────────┤
│ Step 1: qa-analyst                                               │
│   - spec.md 분석                                                 │
│   - Figma 디자인 분석 (nodeId가 있는 경우)                        │
│   - 기능 분할                                                    │
│   - TC 추출 (환경 제약 TC 식별 포함)                              │
│   → 산출물: qa/test-cases.md                                     │
│                                                                  │
│ Step 2: qa-planner                                               │
│   - TC 기반 실행 플랜 수립                                        │
│   - 세션 분할 + 병렬 그룹 분류                                   │
│   - 환경 제약 TC 분류 (Group C)                                  │
│   - concurrent-browser-mcp 액션 매핑                             │
│   → 산출물: qa/test-plan.md                                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ Phase 2: MCP 서버 및 개발 서버 자동 구동                          │
├─────────────────────────────────────────────────────────────────┤
│ Step 2-A: concurrent-browser-mcp 서버 확인 및 자동 구동          │
│   1. browser_list_instances()로 MCP 서버 연결 확인               │
│   2. 연결 실패 시 자동 구동:                                     │
│      - Bash로 백그라운드 실행:                                   │
│        `npx concurrent-browser-mcp --max-instances 20 &`        │
│      - 최대 15초 대기 (3초 간격 폴링)                            │
│   3. 5회 재시도 후에도 실패 시:                                  │
│      - 사용자에게 수동 실행 요청                                 │
│      - "터미널에서 `npx concurrent-browser-mcp` 실행 필요"       │
│                                                                  │
│ Step 2-B: 개발 서버 자동 구동                                    │
│   1. browser_create_instance()로 테스트 인스턴스 생성            │
│   2. browser_navigate("http://localhost:5173")로 서버 확인       │
│   3. 서버가 없으면 자동 구동:                                    │
│      - Bash로 백그라운드 실행: `pnpm dev &`                      │
│      - 최대 30초 대기 (2초 간격 폴링)                            │
│   4. 서버 준비 확인 후 진행                                      │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ Phase 3: 테스트 실행 (병렬 + 순차 + 격리)                        │
├─────────────────────────────────────────────────────────────────┤
│ Step 3-A: Group A 병렬 실행 (읽기 전용 테스트)                   │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ 각 세션을 별도 브라우저 탭에서 동시 실행                  │   │
│   │                                                          │   │
│   │ Task(e2e-tester, session: S-01) ─┐                      │   │
│   │ Task(e2e-tester, session: S-02) ─┼─ 동시 실행           │   │
│   │ Task(e2e-tester, session: S-UI)  ─┘                      │   │
│   │                                                          │   │
│   │ 각 인스턴스에서 독립적으로:                               │   │
│   │   - concurrent-browser-mcp로 웹 조작                     │   │
│   │   - 기능 검증 (조회, 네비게이션)                         │   │
│   │   - UI 검증 (Figma 3중 검증)                             │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              ↓ 병렬 완료 대기                     │
│ Step 3-B: Group B 순차 실행 (상태 변경 테스트)                   │
│   - 데이터 생성/수정/삭제 테스트                                 │
│   - 충돌 방지를 위해 순차 실행                                   │
│                              ↓                                   │
│ Step 3-C: Group C 환경 제약 TC (격리 환경 테스트)                │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ 환경 제약 TC가 있는 경우:                                 │   │
│   │                                                          │   │
│   │ ┌─────────────────┐     ┌─────────────────┐            │   │
│   │ │ TC 1-2개        │     │ TC 3개 이상      │            │   │
│   │ │ 전략 A: 순차    │     │ 전략 B: 격리    │            │   │
│   │ │ + 롤백          │     │ 환경 병렬       │            │   │
│   │ └─────────────────┘     └─────────────────┘            │   │
│   │                                                          │   │
│   │ 전략 A: 순차 실행 + 롤백                                 │   │
│   │   - git stash로 백업                                    │   │
│   │   - 코드/상태 수정 → 테스트 → 롤백                      │   │
│   │                                                          │   │
│   │ 전략 B: 격리 환경 병렬 실행                              │   │
│   │   - 각 TC별 임시 디렉토리 복사                          │   │
│   │   - 별도 포트(5174, 5175, ...)로 서버 시작              │   │
│   │   - 병렬 테스트 실행                                    │   │
│   │   - 정리                                                │   │
│   └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│   → 산출물: qa/test-results.md, qa/screenshots/                  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ Phase 4: 결과 정리 및 정리                                       │
├─────────────────────────────────────────────────────────────────┤
│ - 최종 리포트 출력                                               │
│ - 실패 TC 있으면 권장 조치 안내                                  │
│ - 격리 환경 사용 시 임시 디렉토리 정리                           │
│ - 백그라운드 서버 정리 안내 (필요시)                             │
└─────────────────────────────────────────────────────────────────┘
```

---

## 실행 순서

### Step 1: TC 추출 (qa-analyst)

**반드시 Task tool을 사용하여** qa-analyst agent를 호출하세요:

```
Task tool 호출:
- subagent_type: "qa-analyst"
- prompt: "다음 기능의 테스트 케이스를 추출해주세요: {기능명}
  - spec 폴더: docs/requirements/{날짜}-{feature}/spec/
    - spec/*.md 기능별 요구사항
    - spec/screens/*.md 화면별 스펙 (UI TC 추출용)
  - Figma nodeId 있으면 디자인도 분석
  - 기능 분할 후 TC 추출 + 화면별 UI TC 추출
  - 출력: docs/requirements/{날짜}-{feature}/qa/test-cases.md"
```

### Step 2: 테스트 플랜 수립 (qa-planner)

**반드시 Task tool을 사용하여** qa-planner agent를 호출하세요:

```
Task tool 호출:
- subagent_type: "qa-planner"
- prompt: "다음 기능의 테스트 플랜을 수립해주세요: {기능명}
  - test-cases.md 경로: docs/requirements/{날짜}-{feature}/qa/test-cases.md
  - Chrome MCP 액션으로 변환
  - 세션별 분할
  - 출력: docs/requirements/{날짜}-{feature}/qa/test-plan.md"
```

### Step 3: MCP 서버 및 개발 서버 자동 구동

테스트 실행 전 MCP 서버와 개발 서버를 자동으로 확인하고 구동합니다:

```
Step 3-A: concurrent-browser-mcp 서버 확인 및 자동 구동

1. browser_list_instances() 호출하여 MCP 서버 연결 확인
2. 연결 실패 시 자동 구동:

   Bash 실행 (백그라운드):
   - command: "npx concurrent-browser-mcp --max-instances 20"
   - run_in_background: true

3. 서버 준비 대기:
   - 최대 15초간 폴링 (3초 간격)
   - browser_list_instances() 재시도로 확인

4. 5회 재시도 후에도 실패 시:
   - 사용자에게 수동 실행 요청
   - "터미널에서 `npx concurrent-browser-mcp` 실행 필요"

---

Step 3-B: 개발 서버 확인 및 자동 구동

1. browser_create_instance()로 테스트 인스턴스 생성
2. browser_navigate("http://localhost:5173")로 서버 접근 시도
3. 서버가 없으면 자동 구동:

   Bash 실행 (백그라운드):
   - command: "cd {project_dir} && pnpm dev"
   - run_in_background: true

4. 서버 준비 대기:
   - 최대 30초간 폴링 (2초 간격)
   - browser_navigate("http://localhost:5173")로 확인
   - browser_wait_for_element()로 페이지 로드 대기

5. 서버 준비 완료 확인 후 테스트 진행
```

**자동 구동 실패 시:**
- MCP 서버 실패: `npx concurrent-browser-mcp` 수동 실행 요청
- 개발 서버 실패: 포트 충돌, 의존성 문제 등 에러 메시지 확인

### Step 4: E2E 테스트 실행 (e2e-tester) - 병렬 실행

테스트 플랜의 병렬 그룹을 확인하고 병렬로 실행하세요.

#### Step 4-A: Group A 병렬 실행 (읽기 전용) - 배치 단위 최대 5개

**⚠️ 동시 실행 Task 최대 5개로 제한합니다. 세션이 많으면 배치로 나눠서 실행합니다.**

```
┌─────────────────────────────────────────────────────────────┐
│ Batch 1 (최대 5개 동시 실행)                                │
├─────────────────────────────────────────────────────────────┤
Task 1~5:
- subagent_type: "e2e-tester"
- run_in_background: true
- prompt: "세션 S-{N} 테스트 실행: {기능명}
  - test-plan.md에서 S-{N} 세션만 실행
  - browser_create_instance()로 독립 브라우저 인스턴스 생성
  - 환경 제약 TC는 모킹으로 반드시 실행
  - 출력: qa/test-results.md에 결과 추가"

→ TaskOutput으로 Batch 1 완료 대기
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ Batch 2 (Batch 1 완료 후 실행)                              │
├─────────────────────────────────────────────────────────────┤
Task 6~:
- subagent_type: "e2e-tester"
- run_in_background: true
- prompt: "세션 S-UI 테스트 실행: {기능명}
  - test-plan.md에서 S-UI 세션만 실행
  - UI 검증 (Figma 3중 검증)"

(추가 세션이 있으면 같은 방식으로 최대 5개까지 추가)

→ TaskOutput으로 Batch 2 완료 대기
└─────────────────────────────────────────────────────────────┘

이후 배치도 같은 방식으로 5개씩 나눠서 실행
```

#### Step 4-B: Group B 순차 실행 (상태 변경)

Group A 완료 후, 상태 변경 테스트는 순차로 실행:

```
Task tool 호출 (순차):
- subagent_type: "e2e-tester"
- prompt: "세션 S-MUT-* 순차 테스트 실행: {기능명}
  - Group B (상태 변경) 세션들 순차 실행
  - 데이터 충돌 방지를 위해 하나씩 실행
  - 출력: docs/requirements/{날짜}-{feature}/qa/test-results.md"
```

#### Step 4-C: Group C 환경 제약 TC (격리 환경 테스트)

test-plan.md에 환경 제약 TC가 있는 경우 실행합니다.

**환경 제약 TC 확인:**
```
test-plan.md에서 다음 항목 확인:
- constraint: "webview" (웹뷰 전용 기능)
- constraint: "auth" (인증 필요)
- constraint: "api-mock" (API 미연동)
- constraint: "external" (외부 서비스 의존)
- constraint: "state" (특정 상태 필요)
```

**전략 선택:**
- 환경 제약 TC가 **1-2개**: 전략 A (순차 실행 + 롤백)
- 환경 제약 TC가 **3개 이상**: 전략 B (격리 환경 병렬)

**전략 A: 순차 실행 + 롤백**
```
Task tool 호출 (순차):
- subagent_type: "e2e-tester"
- prompt: "환경 제약 TC 순차 실행 (전략 A): {기능명}
  - test-plan.md에서 Group C (환경 제약) TC 확인
  - 각 TC에 대해:
    1. git stash로 현재 상태 백업
    2. 필요한 코드/상태 수정 (목업 주입, 상태 강제 설정 등)
    3. 테스트 실행
    4. git stash pop으로 원복
  - 출력: docs/requirements/{날짜}-{feature}/qa/test-results.md"
```

**전략 B: 격리 환경 병렬 실행**
```
Task tool 병렬 호출:

각 환경 제약 TC에 대해:

Task 1:
- subagent_type: "e2e-tester"
- run_in_background: true
- prompt: "환경 제약 TC-ENV-001 격리 환경 테스트: {기능명}
  - isolatedMode: true
  - isolatedPort: 5174
  - 격리 환경 생성:
    1. rsync로 프로젝트 복사 (/tmp/qa-isolated-xxx-001)
    2. node_modules 심볼릭 링크
  - 필요한 수정 적용
  - PORT=5174 pnpm dev로 서버 시작
  - 테스트 실행
  - 격리 환경 정리
  - 출력: qa/test-results.md에 결과 추가"

Task 2:
- subagent_type: "e2e-tester"
- run_in_background: true
- prompt: "환경 제약 TC-ENV-002 격리 환경 테스트: {기능명}
  - isolatedMode: true
  - isolatedPort: 5175
  - ..."

→ TaskOutput으로 모든 병렬 작업 완료 대기
→ 격리 환경 정리 확인
```

---

## 산출물 구조

```
docs/requirements/{날짜}-{feature}/qa/
├── test-cases.md      # TC 목록 (qa-analyst)
├── test-plan.md       # 실행 플랜 (qa-planner)
├── test-results.md    # 실행 결과 (e2e-tester)
└── screenshots/       # 스크린샷 (e2e-tester)
    ├── TC-001-pass.png
    ├── TC-002-fail.png
    ├── TC-UI-001-figma.png
    ├── TC-UI-001-chrome.png
    └── ...
```

---

## 최종 리포트

```markdown
## QA 완료 리포트

### 기능: {기능명}
### 실행일: YYYY-MM-DD HH:MM

---

### 분석 결과
- 분석한 기능: {N}개
- 추출된 TC: {N}개
  - 기능 TC: {N}개
  - UI TC: {N}개

### 테스트 결과
| 항목 | 결과 |
|------|------|
| 총 TC | {N}개 |
| 통과 | {N}개 (✅) |
| 실패 | {N}개 (❌) |
| 성공률 | {N}% |

### UI 검증 결과
- 검증 컴포넌트: {N}개
- Figma 일치: {N}/{N}
- 3중 검증 완료: ✅/❌

### 실패 TC (있는 경우)
| TC | 이름 | 이유 |
|----|------|------|
| TC-{NNN} | {이름} | {이유} |

### 최종 결과: ✅ 통과 / ❌ 실패

### 다음 단계
- 실패 TC 수정: `/fix {버그 설명}`
- 재실행: `/qa-run {기능명} --retry`
```

---

## 에러 처리

### Phase 1 에러 (분석/계획)
- spec.md 없음 → `/spec {기능명}` 안내
- Figma 접근 실패 → UI TC 제외하고 진행

### Phase 2 에러 (사전 확인)
- MCP 서버 없음 → `npx concurrent-browser-mcp` 백그라운드 실행
- 개발 서버 없음 → `pnpm dev` 실행 요청
- 브라우저 인스턴스 생성 실패 → MCP 서버 재시작 요청

### Phase 3 에러 (테스트 실행)
- TC 실패 → 결과 기록 후 계속 진행
- 세션 실패 → 해당 세션 스킵 후 계속

---

## 관련 커맨드

| 커맨드 | 설명 |
|--------|------|
| `/qa-plan {기능명}` | TC 추출 및 플랜만 수립 (실행 안함) |
| `/qa-run {기능명}` | 기존 플랜 기반으로 테스트만 실행 |
| `/qa-run {기능명} --retry` | 실패 TC만 재실행 |
| `/verify {기능명}` | 코드 품질 + 기능 + UI 전체 검증 |
| `/verify-ui {기능명}` | UI 검증만 실행 |
