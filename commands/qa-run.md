---
name: qa-run
description: 기존 테스트 플랜 기반으로 E2E 테스트를 실행합니다.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Task, mcp__figma-dev-mode-mcp-server__*, mcp__concurrent-browser__*
---

# /qa-run 커맨드

## 사용법

```
/qa-run {기능명}
/qa-run {기능명} --retry        # 실패 TC만 재실행
/qa-run {기능명} --session={N}  # 특정 세션만 실행
```

예시:
```
/qa-run 마이 루틴
/qa-run AI 스튜디오 --retry
/qa-run 챌린지 참여 --session=S-02
```

---

## 전제 조건

- `docs/requirements/{날짜}-{feature}/qa/test-plan.md` 존재
- `docs/requirements/{날짜}-{feature}/spec/` 폴더 존재
  - `spec/screens/*.md` 화면별 스펙 파일 (UI 검증 세션용 nodeId 참조)
- 개발 서버 실행 가능 (`pnpm dev`)

---

## ⚠️ 필수 규칙

**절대 직접 작업하지 마세요.** 모든 작업은 반드시 `Task` tool을 사용하여 sub agent에게 위임해야 합니다.

- ❌ 직접 테스트 실행 금지 → Task tool로 e2e-tester 호출

### 동시 실행 제한 (Compact Error 방지)

```
┌─────────────────────────────────────────────────────────────┐
│ ⚠️ 동시 실행 Task 수: 최대 5개                              │
├─────────────────────────────────────────────────────────────┤
│ - 한 번에 5개 이상의 Task를 동시 실행하지 마세요            │
│ - 세션이 많으면 5개씩 배치로 나눠서 순차 실행               │
│ - 각 배치 완료 후 다음 배치 실행                           │
└─────────────────────────────────────────────────────────────┘
```

### 환경 제약 TC 처리

```
┌─────────────────────────────────────────────────────────────┐
│ ⚠️ 환경 제약으로 TC를 스킵하지 않습니다                      │
├─────────────────────────────────────────────────────────────┤
│ - test-plan.md에 qa-planner가 수립한 테스트 대안 참조       │
│ - e2e-tester가 대안에 따라 테스트 실행                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 실행 워크플로우

```
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: MCP 서버 및 개발 서버 자동 구동                          │
├─────────────────────────────────────────────────────────────────┤
│ Step 1-A: concurrent-browser-mcp 서버 확인 및 자동 구동          │
│   1. browser_list_instances()로 MCP 서버 연결 확인               │
│   2. 연결 실패 시 자동 구동:                                     │
│      - Bash로 백그라운드 실행:                                   │
│        `npx concurrent-browser-mcp --max-instances 20 &`        │
│      - 최대 15초 대기 (3초 간격 폴링)                            │
│   3. 5회 재시도 후에도 실패 시:                                  │
│      - 사용자에게 수동 실행 요청                                 │
│      - "터미널에서 `npx concurrent-browser-mcp` 실행 필요"       │
│                                                                  │
│ Step 1-B: 개발 서버 자동 구동                                    │
│   1. browser_create_instance()로 테스트 인스턴스 생성            │
│   2. browser_navigate("http://localhost:5173")로 서버 접근 시도  │
│   3. 서버가 없으면 자동 구동:                                    │
│      - Bash로 백그라운드 실행: `pnpm dev &`                      │
│      - 최대 30초 대기 (2초 간격 폴링)                            │
│   4. 서버 준비 완료 확인 후 테스트 진행                          │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: 테스트 실행 (병렬 + 순차 + 격리)                         │
├─────────────────────────────────────────────────────────────────┤
│ Step 2-A: Group A 병렬 실행 (읽기 전용)                          │
│   ┌─────────────────────────────────────────────────────────┐   │
│   │ 각 세션을 별도 브라우저 탭에서 동시 실행                  │   │
│   │                                                          │   │
│   │ Task(e2e-tester, session: S-01) ─┐                      │   │
│   │ Task(e2e-tester, session: S-02) ─┼─ 동시 실행           │   │
│   │ Task(e2e-tester, session: S-UI)  ─┘                      │   │
│   └─────────────────────────────────────────────────────────┘   │
│                              ↓ 병렬 완료 대기                     │
│ Step 2-B: Group B 순차 실행 (상태 변경)                          │
│   - S-MUT-* 세션들 순차 실행                                     │
│   - 데이터 충돌 방지                                             │
│                              ↓                                   │
│ Step 2-C: Group C 환경 제약 TC (격리 환경 테스트)                │
│   - 환경 제약 TC가 1-2개: 전략 A (순차 + 롤백)                   │
│   - 환경 제약 TC가 3개 이상: 전략 B (격리 환경 병렬)             │
│                                                                  │
│   → 산출물: qa/test-results.md, qa/screenshots/                  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ Step 3: 정리                                                     │
├─────────────────────────────────────────────────────────────────┤
│   - 격리 환경 사용 시 임시 디렉토리 정리                         │
│   - 백그라운드 서버 정리 안내                                    │
└─────────────────────────────────────────────────────────────────┘
```

---

## 옵션

### --retry

이전 실행에서 실패한 TC만 재실행합니다.

```
/qa-run {기능명} --retry
```

동작:
1. `test-results.md`에서 실패/스킵된 TC 목록 확인
2. 해당 TC만 재실행
3. 결과 업데이트

### --session={세션ID}

특정 세션만 실행합니다.

```
/qa-run {기능명} --session=S-02
/qa-run {기능명} --session=S-UI
```

동작:
1. `test-plan.md`에서 해당 세션 찾기
2. 해당 세션의 TC만 실행
3. 결과 업데이트

---

## 실행 순서

### Step 1: MCP 서버 및 개발 서버 자동 구동

```
Step 1-A: concurrent-browser-mcp 서버 확인 및 자동 구동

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

Step 1-B: 개발 서버 확인 및 자동 구동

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

### Step 2: 테스트 실행 (e2e-tester) - 병렬 실행

**반드시 Task tool을 사용하여** e2e-tester agent를 호출하세요.

#### 전체 실행 (병렬)

**Step 2-A: Group A 세션들 배치 실행 (최대 5개씩)**

**⚠️ 동시 실행 Task 최대 5개로 제한합니다. 세션이 많으면 배치로 나눠서 실행합니다.**

```
┌─────────────────────────────────────────────────────────────┐
│ Batch 1 (최대 5개 동시 실행)                                │
├─────────────────────────────────────────────────────────────┤
Task 1~5:
- subagent_type: "e2e-tester"
- run_in_background: true
- prompt: "세션 S-{N} 테스트: {기능명}
  - test-plan.md에서 S-{N} 세션만 실행
  - browser_create_instance()로 독립 브라우저 인스턴스 생성
  - 환경 제약 TC는 모킹으로 반드시 실행"

→ TaskOutput으로 Batch 1 완료 대기
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│ Batch 2 (Batch 1 완료 후 실행)                              │
├─────────────────────────────────────────────────────────────┤
Task 6~:
- subagent_type: "e2e-tester"
- run_in_background: true
- prompt: "세션 S-UI 테스트: {기능명}
  - test-plan.md에서 S-UI 세션만 실행
  - UI 검증 (Figma 3중 검증)"

→ TaskOutput으로 Batch 2 완료 대기
└─────────────────────────────────────────────────────────────┘

이후 배치도 같은 방식으로 5개씩 나눠서 실행
```

**Step 2-B: Group B 세션들 순차 실행**

```
Task tool 호출:
- subagent_type: "e2e-tester"
- prompt: "Group B 세션 순차 실행: {기능명}
  - S-MUT-* 세션들 순차 실행
  - 상태 변경 테스트 (충돌 방지)
  - 출력: docs/requirements/{날짜}-{feature}/qa/test-results.md"
```

#### --retry 옵션
```
Task tool 호출:
- subagent_type: "e2e-tester"
- prompt: "다음 기능의 실패한 TC만 재실행해주세요: {기능명}
  - test-results.md 경로: docs/requirements/{날짜}-{feature}/qa/test-results.md
  - 실패/스킵된 TC만 실행 (병렬 가능한 것은 병렬로)
  - 결과 업데이트
  - 출력: docs/requirements/{날짜}-{feature}/qa/test-results.md (업데이트)"
```

#### --session 옵션
```
Task tool 호출:
- subagent_type: "e2e-tester"
- prompt: "다음 기능의 특정 세션만 실행해주세요: {기능명}
  - test-plan.md 경로: docs/requirements/{날짜}-{feature}/qa/test-plan.md
  - 실행할 세션: {세션ID}
  - browser_create_instance()로 독립 브라우저 인스턴스 생성 후 실행
  - 출력: docs/requirements/{날짜}-{feature}/qa/test-results.md (업데이트)"
```

#### 환경 제약 TC 실행 (Step 2-C)

Group A, B 완료 후 환경 제약 TC가 있으면 실행:

**전략 선택 기준:**
- 환경 제약 TC 1-2개: 전략 A (순차 + 롤백)
- 환경 제약 TC 3개 이상: 전략 B (격리 환경 병렬)

**전략 A: 순차 + 롤백**
```
Task tool 호출:
- subagent_type: "e2e-tester"
- prompt: "환경 제약 TC 순차 실행: {기능명}
  - 각 TC에 대해:
    1. git stash로 백업
    2. 필요한 수정 적용 (목업, 상태 주입 등)
    3. HMR 또는 서버 재시작 대기
    4. 테스트 실행
    5. git stash pop으로 원복
  - 출력: qa/test-results.md에 결과 추가"
```

**전략 B: 테스트 대안 기반 실행 (권장)**

⚠️ qa-planner가 수립한 테스트 대안에 따라 실행합니다.

```
Task tool 호출:
- subagent_type: "e2e-tester"
- prompt: "환경 제약 TC 실행: {기능명}
  - test-plan.md에서 환경 제약 TC 및 테스트 대안 확인
  - 각 TC에 대해 대안에 명시된 방법대로 실행
    (모킹, 로그 확인, 상태 설정 등)
  - 모든 환경 제약 TC 실행 (스킵 없음)
  - 출력: qa/test-results.md에 결과 추가"
```

**전략 C: 격리 환경 병렬 (대안으로 해결 불가능한 경우만)**

```
┌─────────────────────────────────────────────────────────────┐
│ Batch 1 (최대 5개 동시 실행)                                │
├─────────────────────────────────────────────────────────────┤
Task 1~5:
- subagent_type: "e2e-tester"
- run_in_background: true
- prompt: "환경 제약 TC-ENV-{N} 격리 환경 테스트: {기능명}
  - isolatedMode: true
  - isolatedPort: {5174 + N}
  ..."

→ TaskOutput으로 Batch 1 완료 대기
└─────────────────────────────────────────────────────────────┘

(추가 TC가 있으면 다음 배치로 5개씩)
```

---

## 산출물

```
docs/requirements/{날짜}-{feature}/qa/
├── test-cases.md      # (기존) TC 목록
├── test-plan.md       # (기존) 실행 플랜
├── test-results.md    # 실행 결과 (업데이트)
└── screenshots/       # 스크린샷 (추가)
    ├── TC-001-pass.png
    ├── TC-002-fail.png
    └── ...
```

---

## 완료 리포트

```markdown
## QA Run 완료

### 기능: {기능명}
### 실행 옵션: {전체 / --retry / --session=X}
### 실행일: YYYY-MM-DD HH:MM

---

### 테스트 결과
| 항목 | 결과 |
|------|------|
| 실행 TC | {N}개 |
| 통과 | {N}개 (✅) |
| 실패 | {N}개 (❌) |
| 스킵 | {N}개 (⚠️) |
| 성공률 | {N}% |

### UI 검증 결과 (실행된 경우)
- 검증 컴포넌트: {N}개
- Figma 일치: {N}/{N}
- 3중 검증 완료: ✅/❌

### 세션별 결과
| 세션 | TC 수 | 통과 | 실패 | 결과 |
|------|-------|------|------|------|
| S-01 | {N} | {N} | {N} | ✅/❌ |
| S-02 | {N} | {N} | {N} | ✅/❌ |

### 실패 TC (있는 경우)
| TC | 이름 | 이유 |
|----|------|------|
| TC-{NNN} | {이름} | {이유} |

### 산출물
- `docs/requirements/{날짜}-{feature}/qa/test-results.md`
- `docs/requirements/{날짜}-{feature}/qa/screenshots/`

### 최종 결과: ✅ 통과 / ❌ 실패

### 다음 단계
- 실패 TC 수정: `/fix {버그 설명}`
- 실패 TC 재실행: `/qa-run {기능명} --retry`
- 전체 재실행: `/qa-run {기능명}`
```

---

## 관련 커맨드

| 커맨드 | 설명 |
|--------|------|
| `/qa {기능명}` | TC 추출 + 플랜 + 테스트 실행 (전체) |
| `/qa-plan {기능명}` | TC 추출 및 플랜만 수립 |
| `/qa-run {기능명} --retry` | 실패 TC만 재실행 |
| `/qa-run {기능명} --session={N}` | 특정 세션만 실행 |
