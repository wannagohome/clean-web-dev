---
name: fix
description: 버그를 분석하고 해당 레이어를 수정합니다.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Task, TodoWrite
---

# /fix 커맨드

## 사용법

```
/fix {버그 설명}
```

예시:
```
/fix 챌린지 참여 버튼이 비활성화 상태로 유지됨
/fix API 호출 시 토큰이 전달되지 않음
/fix 로딩 상태가 표시되지 않음
```

---

## ⛔ 필수 규칙 (위반 시 작업 실패)

1. **직접 코드 수정 금지** - Edit/Write 도구로 직접 코드 수정하지 말 것
2. **반드시 Task tool로 에이전트 호출** - 모든 코드 수정은 에이전트를 통해 수행
3. **문서 탐색 필수** - 문서 경로를 찾아서 확인하고, 필요시 업데이트

---

## 실행 워크플로우 (반드시 순서대로 수행)

### 🚨 첫 번째 액션 (필수): TodoWrite로 체크리스트 생성

**커맨드 시작 시 반드시 아래 체크리스트를 TodoWrite로 생성한다:**

```
- [ ] Step 1: 버그 분석 및 문서 탐색
- [ ] Step 2: 에이전트로 코드 수정 (직접 수정 X)
- [ ] Step 3: 문서 업데이트 (필요시)
- [ ] Step 4: 컴파일 검증
```

---

### Step 1: 버그 분석 및 문서 탐색

1. 버그 설명을 분석한다
2. Grep, Glob으로 관련 파일을 탐색한다
3. **문서 경로 탐색** (아래 경로들을 모두 확인):
   - `docs/features/{기능명}/`
   - `docs/requirements/*{기능명}*/`
   - `docs/**/spec/`, `docs/**/design/`
4. 찾은 문서의 `spec/`, `design/` 폴더 내 파일들을 읽어서 현재 명세 파악
5. 버그 원인을 파악하고 영향 받는 레이어를 식별한다

**✅ 완료 시 TodoWrite로 체크 표시**

---

### Step 2: 레이어별 수정 (에이전트 필수)

⛔ **직접 코드 수정 금지** - Edit/Write 도구로 직접 수정하면 안 됨
✅ **반드시 Task tool로 에이전트 호출**

버그 위치에 따라 해당 에이전트를 Task tool로 호출:

| 버그 위치 | subagent_type |
|-----------|---------------|
| Domain 모델 | domain-model-coder |
| Domain 로직 | domain-usecase-coder |
| API/DTO | data-dto-coder |
| Repository | data-repository-coder |
| Store | store-coder |
| ViewModel | viewmodel-coder |
| View/UI | view-coder |
| DI 등록 | di-integrator |
| Route 등록 | route-integrator |

**호출 예시:**
```
Task tool:
- subagent_type: "viewmodel-coder"
- prompt: |
    버그 수정 요청입니다.

    ## 버그 설명
    {버그 설명}

    ## 수정 대상 파일
    {파일 경로}

    ## 원인 분석
    {원인 분석}

    ## 참조 문서
    {문서 경로}
```

**여러 레이어 수정 필요 시:** 각 레이어별로 에이전트를 순차 호출

**✅ 완료 시 TodoWrite로 체크 표시**

---

### Step 3: 문서 업데이트 (필요시)

버그가 명세 누락/오류로 인한 것이면 관련 문서를 업데이트한다:

| 변경 유형 | subagent_type |
|-----------|--------------|
| 요구사항 변경 (spec/) | `requirements-analyst` |
| 설계 변경 (design/) | `interface-designer` |

**spec/ 업데이트 필요시:**
```
Task tool:
- subagent_type: "requirements-analyst"
- prompt: |
    버그 수정으로 인한 문서 업데이트 요청입니다.

    ## 버그 설명
    {버그 설명}

    ## 수정 내용
    {수정 내용 요약}

    ## 문서 경로
    {찾은 spec 문서 경로}

    ## 업데이트 내용
    {추가/수정할 명세 내용}

    ## 주의사항
    - @sync, @related 태그를 파싱하여 관련 문서도 함께 수정
```

**design/ 업데이트 필요시:**
```
Task tool:
- subagent_type: "interface-designer"
- prompt: |
    버그 수정으로 인한 문서 업데이트 요청입니다.

    ## 버그 설명
    {버그 설명}

    ## 수정 내용
    {수정 내용 요약}

    ## 문서 경로
    {찾은 design 문서 경로}

    ## 업데이트 내용
    {추가/수정할 설계 내용}

    ## 주의사항
    - @sync, @related 태그를 파싱하여 관련 문서도 함께 수정
```

**✅ 완료 시 TodoWrite로 체크 표시**

---

### Step 4: 검증

```bash
pnpm compile
pnpm lint
```

**✅ 완료 시 TodoWrite로 체크 표시**

---

## 버그 분류 및 에이전트 매핑

### 1. UI 버그
- 스타일 문제, 레이아웃 문제, 컴포넌트 렌더링 문제
- → **view-coder**

### 2. 상태 버그
- 상태 업데이트 안됨, 잘못된 상태 값, 이벤트 미발행
- → **viewmodel-coder** 또는 **store-coder**

### 3. 데이터 버그
- API 호출 실패, 잘못된 데이터 변환, 캐시 문제
- → **data-repository-coder** 또는 **data-dto-coder**

### 4. 로직 버그
- 비즈니스 로직 오류, 유효성 검사 누락
- → **domain-usecase-coder**

### 5. 설정 버그
- DI 바인딩 누락, 라우트 누락
- → **di-integrator** 또는 **route-integrator**

---

## 수정 보고 (최종 출력)

```markdown
## 버그 수정 완료

### 버그
- {버그 설명}

### 원인
- {원인 설명}

### 수정 내용 (에이전트별)
| 에이전트 | 수정 파일 | 변경 내용 |
|----------|----------|----------|
| {에이전트명} | {파일 경로} | {변경 내용} |

### 문서 업데이트
- spec/: {업데이트 여부}
- design/: {업데이트 여부}

### 검증
- pnpm compile: ✅
- pnpm lint: ✅

### 영향 범위
- {영향 받는 기능}
```

---

## 주의사항

- ⛔ 직접 코드 수정 절대 금지 (에이전트 사용 필수)
- ⛔ 문서 확인 없이 수정 시작 금지
- ⛔ 문서 업데이트 없이 완료 보고 금지
- 버그 수정 시 다른 기능에 영향 주지 않도록 주의
- 관련 파일만 수정 (과도한 리팩토링 금지)
