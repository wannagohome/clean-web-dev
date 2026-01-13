---
name: change
description: 기존 기능을 수정합니다.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Task, TodoWrite, mcp__figma-dev-mode-mcp-server__*
---

# /change 커맨드

## 사용법

```
/change {변경 설명}
```

예시:
```
/change 챌린지 카드에 D-day 표시 추가
/change 목록 정렬 기준을 최신순으로 변경
/change 버튼 텍스트를 "참여하기"에서 "시작하기"로 변경
```

---

## ⛔ 필수 규칙 (위반 시 작업 실패)

1. **직접 코드 수정 금지** - Edit/Write 도구로 직접 코드 수정하지 말 것
2. **반드시 Task tool로 에이전트 호출** - 모든 코드 수정은 에이전트를 통해 수행
3. **문서 먼저 업데이트** - 코드 수정 전에 spec-syncer로 문서부터 업데이트

---

## 실행 워크플로우 (반드시 순서대로 수행)

### 🚨 첫 번째 액션 (필수): TodoWrite로 체크리스트 생성

**커맨드 시작 시 반드시 아래 체크리스트를 TodoWrite로 생성한다:**

```
- [ ] Step 1: 관련 문서 및 파일 탐색
- [ ] Step 2: 문서 업데이트 (spec-syncer 에이전트)
- [ ] Step 3: 에이전트로 코드 수정 (직접 수정 X)
- [ ] Step 4: 컴파일 검증
```

---

### Step 1: 관련 문서 및 파일 탐색

1. 변경 요청을 분석한다
2. **문서 경로 탐색** (아래 경로들을 모두 확인):
   - `docs/features/{기능명}/`
   - `docs/requirements/*{기능명}*/`
   - `docs/**/spec/`, `docs/**/design/`
3. 찾은 문서의 `spec/`, `design/` 폴더 내 파일들을 읽어서 현재 명세 파악
4. Grep, Glob으로 영향 받는 코드 파일을 탐색한다
5. 변경 범위를 파악한다

**✅ 완료 시 TodoWrite로 체크 표시**

---

### Step 2: 문서 업데이트

⛔ **문서 업데이트 없이 코드 수정 시작 금지**
✅ **반드시 코드 수정 전에 관련 문서 업데이트**

변경 내용에 따라 해당 에이전트를 Task tool로 호출:

| 변경 유형 | subagent_type |
|-----------|--------------|
| 요구사항 변경 (spec/) | `requirements-analyst` |
| 설계 변경 (design/) | `interface-designer` |

**spec/ 변경 시:**
```
Task tool:
- subagent_type: "requirements-analyst"
- prompt: |
    기존 문서 수정 요청입니다.

    ## 변경 요청
    {변경 설명}

    ## 문서 경로
    {찾은 spec 문서 경로}

    ## 수정 내용
    {요구사항 변경 내용}

    ## 주의사항
    - @sync, @related 태그를 파싱하여 관련 문서도 함께 수정
    - 링크된 모든 위치의 값을 일관되게 수정
```

**design/ 변경 시:**
```
Task tool:
- subagent_type: "interface-designer"
- prompt: |
    기존 문서 수정 요청입니다.

    ## 변경 요청
    {변경 설명}

    ## 문서 경로
    {찾은 design 문서 경로}

    ## 수정 내용
    {설계 변경 내용}

    ## 주의사항
    - @sync, @related 태그를 파싱하여 관련 문서도 함께 수정
    - 링크된 모든 위치의 값을 일관되게 수정
```

**✅ 완료 시 TodoWrite로 체크 표시**

---

### Step 3: 레이어별 수정 (에이전트 필수)

⛔ **직접 코드 수정 금지** - Edit/Write 도구로 직접 수정하면 안 됨
✅ **반드시 Task tool로 에이전트 호출**

변경 유형에 따라 해당 에이전트를 Task tool로 순차 호출:

| 변경 유형 | subagent_type (순서대로) |
|-----------|-------------------------|
| UI만 변경 | view-coder |
| 데이터 표시 변경 | viewmodel-coder → view-coder |
| API 변경 | data-dto-coder → data-repository-coder → viewmodel-coder |
| 로직 변경 | domain-usecase-coder |
| Store 변경 | store-coder → viewmodel-coder |
| 전체 변경 | /implement 재실행 |

**호출 순서 (의존성 순서):**
```
Domain Layer → Data Layer → Store → ViewModel → View
```

**호출 예시:**
```
Task tool:
- subagent_type: "viewmodel-coder"
- prompt: |
    변경 요청입니다.

    ## 변경 설명
    {변경 설명}

    ## 대상 파일
    {파일 경로}

    ## 참조 문서
    {문서 경로}

    ## 관련 변경 (이전 에이전트 수정 내용)
    {이전 에이전트가 수정한 내용 요약}
```

**✅ 완료 시 TodoWrite로 체크 표시**

---

### Step 4: 검증

```bash
pnpm compile
pnpm lint
```

필요시:
```
/verify-ui {기능명}
```

**✅ 완료 시 TodoWrite로 체크 표시**

---

## 변경 유형별 에이전트 호출 가이드

### 1. UI 텍스트/스타일 변경
```
영향 범위: View만
에이전트: view-coder
```

예시: 버튼 텍스트 변경, 색상/간격 수정, 아이콘 변경

### 2. 데이터 표시 방식 변경
```
영향 범위: ViewModel + View
에이전트: viewmodel-coder → view-coder
```

예시: 날짜 포맷 변경, 상태 표시 방식 변경, 계산 로직 추가

### 3. API 응답 필드 추가/변경
```
영향 범위: DTO + Mapper + Repository + ViewModel + View
에이전트: data-dto-coder → data-repository-coder → viewmodel-coder → view-coder
```

예시: 새 필드 표시, 응답 구조 변경

### 4. Store 상태 추가/변경
```
영향 범위: Store + ViewModel + View
에이전트: store-coder → viewmodel-coder → view-coder
```

예시: 새 상태 추가, 상태 구조 변경

### 5. 새 기능 추가
```
영향 범위: 전 레이어
처리: /implement 또는 개별 에이전트 순차 호출
```

예시: 새 버튼/액션 추가, 새 화면 추가

---

## 변경 보고 (최종 출력)

```markdown
## 변경 완료

### 변경 요청
- {변경 설명}

### 문서 업데이트
- spec/: ✅ 업데이트됨
- design/: ✅ 업데이트됨

### 수정된 파일 (에이전트별)
| 에이전트 | 파일 | 변경 내용 |
|----------|------|----------|
| {에이전트명} | {파일 경로} | {변경 내용} |

### 검증
- pnpm compile: ✅
- pnpm lint: ✅
- UI 검증: ✅/해당없음

### 영향 범위
- {영향 받는 기능}
```

---

## 주의사항

- ⛔ 직접 코드 수정 절대 금지 (에이전트 사용 필수)
- ⛔ 문서 업데이트 없이 코드 수정 시작 금지
- ⛔ 문서 업데이트 없이 완료 보고 금지
- Clean Architecture 의존성 규칙 준수
- 변경과 무관한 코드 수정 금지
- Figma 디자인 변경 시 UI 검증 필수
