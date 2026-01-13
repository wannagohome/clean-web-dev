---
name: qa-plan
description: TC 추출 및 테스트 플랜만 수립합니다. (테스트 실행 없음)
allowed-tools: Read, Write, Glob, Grep, Task, mcp__figma-dev-mode-mcp-server__*
---

# /qa-plan 커맨드

## 사용법

```
/qa-plan {기능명}
```

예시:
```
/qa-plan 마이 루틴
/qa-plan AI 스튜디오
```

---

## 전제 조건

- `docs/requirements/{날짜}-{feature}/spec/` 폴더 존재
  - `spec/*.md` 기능별 요구사항 파일
  - `spec/screens/*.md` 화면별 스펙 파일 (UI TC 추출용)
  - `spec/_screen-feature-map.md` 화면↔기능 매핑 테이블

---

## ⚠️ 필수 규칙

**절대 직접 작업하지 마세요.** 모든 작업은 반드시 `Task` tool을 사용하여 sub agent에게 위임해야 합니다.

- ❌ 직접 TC 추출 금지 → Task tool로 qa-analyst 호출
- ❌ 직접 플랜 수립 금지 → Task tool로 qa-planner 호출

---

## 실행 워크플로우

```
┌─────────────────────────────────────────────────────────────────┐
│ Step 1: TC 추출 (qa-analyst)                                    │
├─────────────────────────────────────────────────────────────────┤
│   - spec.md 분석                                                 │
│   - Figma 디자인 분석 (nodeId가 있는 경우)                        │
│   - 기능 분할                                                    │
│   - TC 추출                                                      │
│   → 산출물: qa/test-cases.md                                     │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ Step 2: 테스트 플랜 수립 (qa-planner)                            │
├─────────────────────────────────────────────────────────────────┤
│   - TC 기반 실행 플랜 수립                                        │
│   - 세션 분할                                                    │
│   - concurrent-browser-mcp 액션 매핑                                         │
│   → 산출물: qa/test-plan.md                                      │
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
  - concurrent-browser-mcp 액션으로 변환
  - 세션별 분할
  - 출력: docs/requirements/{날짜}-{feature}/qa/test-plan.md"
```

---

## 산출물

```
docs/requirements/{날짜}-{feature}/qa/
├── test-cases.md      # TC 목록 (qa-analyst)
└── test-plan.md       # 실행 플랜 (qa-planner)
```

---

## 완료 리포트

```markdown
## QA Plan 완료

### 기능: {기능명}

### 분석 결과
- 분석한 기능: {N}개
- 추출된 TC:
  - 기능 TC: {N}개
  - UI TC: {N}개
  - 에러 TC: {N}개
- 커버리지:
  - AC: {N}/{M} (100%)
  - BR: {N}/{M} (100%)

### 우선순위 분포
| 우선순위 | TC 수 |
|----------|-------|
| P0 (Critical) | {N}개 |
| P1 (High) | {N}개 |
| P2 (Medium) | {N}개 |
| P3 (Low) | {N}개 |

### 테스트 플랜
- 총 세션: {N}개
- 예상 소요 시간: {N}분

### 산출물
- `docs/requirements/{날짜}-{feature}/qa/test-cases.md`
- `docs/requirements/{날짜}-{feature}/qa/test-plan.md`

### 다음 단계
- 테스트 실행: `/qa-run {기능명}`
- 전체 QA 실행: `/qa {기능명}`
```

---

## 관련 커맨드

| 커맨드 | 설명 |
|--------|------|
| `/qa {기능명}` | TC 추출 + 플랜 + 테스트 실행 (전체) |
| `/qa-run {기능명}` | 기존 플랜 기반으로 테스트만 실행 |
