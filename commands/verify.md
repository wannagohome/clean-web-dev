---
name: verify
description: 구현된 코드의 품질, 기능, UI를 검증합니다.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Task, mcp__figma-dev-mode-mcp-server__*, mcp__chrome-devtools__*
---

# /verify 커맨드

## 사용법

```
/verify {기능명}
```

예시:
```
/verify 마이 루틴
/verify 챌린지 참여
```

---

## 전제 조건

- `docs/requirements/{날짜}-{feature}/spec/` 폴더 존재
  - `spec/screens/*.md` 화면별 스펙 파일 (UI 검증용 Figma nodeId 포함)
  - `spec/_screen-feature-map.md` 화면↔기능 매핑 테이블
- `docs/requirements/{날짜}-{feature}/design/` 폴더 존재
- `/implement {기능명}` 완료

---

## 실행 워크플로우

### Phase 1: 병렬 검증 (3개 에이전트 동시 실행)

모든 검증 에이전트는 독립적이므로 **병렬로 실행**합니다.

```
┌─────────────────────────────────────────────────────────────────┐
│                    병렬 실행 (동시 진행)                          │
├─────────────────┬─────────────────┬─────────────────────────────┤
│ code-reviewer   │ func-verifier   │ ui-verifier                 │
│ (코드 품질)      │ (기능 검증)      │ (UI 검증)                   │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

#### Task 1: 코드 품질 검증 (code-reviewer)

```
Task(agent: code-reviewer, run_in_background: true):
- Clean Architecture 의존성 검증
- 프로젝트 코딩 규칙 검증
- 컴파일/린트 통과 확인
→ 문제 발견 시 직접 수정
```

#### Task 2: 기능 검증 (func-verifier) - 내부 병렬 처리

```
Task(agent: func-verifier, run_in_background: true):
- 기능 단위별 병렬 검증:
  ├── FR 그룹 1: 핵심 기능 (FR-001 ~ FR-003)
  ├── FR 그룹 2: 부가 기능 (FR-004 ~ FR-006)
  └── FR 그룹 N: ...
- 시나리오별 병렬 검증:
  ├── US-001: 메인 시나리오
  ├── US-002: 대체 시나리오
  └── US-N: ...
- 예외 케이스 병렬 검증:
  ├── EC-001 ~ EC-003
  └── EC-004 ~ EC-N
- 화면 상태 병렬 검증:
  ├── 로딩 상태
  ├── 에러 상태
  ├── 빈 상태
  └── 정상 상태
→ 검증 리포트 출력
```

#### Task 3: UI 검증 (ui-verifier x N) - 컴포넌트별 병렬 처리

> **핵심**: 각 컴포넌트를 **개별 Task로 병렬 실행**합니다.

```
┌─────────────────────────────────────────────────────────────┐
│ 컴포넌트별 병렬 검증 (한 메시지에서 동시 호출)                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Task(ui-verifier, component: PageView)      ─┐              │
│ Task(ui-verifier, component: HeaderSection)  ─┼─ 동시 실행   │
│ Task(ui-verifier, component: ContentSection) ─┤              │
│ Task(ui-verifier, component: ListItem)       ─┘              │
│                                                              │
│ 각 컴포넌트 3중 검증:                                         │
│  1. Figma 디자인 (get_design_context, get_screenshot)        │
│  2. 소스 코드 (StyleX 값)                                    │
│  3. Chrome MCP 실제 렌더링 (take_screenshot) ← 필수          │
│                                                              │
│ 불일치 발견 시:                                               │
│  → 자동 수정 → 재컴파일 → Chrome reload → 재검증             │
└─────────────────────────────────────────────────────────────┘
```

#### Task 3 사전 조건: 개발 서버 확인

```
Chrome MCP list_pages()로 브라우저 상태 확인
→ 개발 서버(localhost:5173)가 없으면 사용자에게 `pnpm dev` 요청
→ 검증할 화면으로 이동: navigate_page(url)
```

### Phase 2: 결과 수집 및 최종 빌드

```
1. 모든 병렬 작업 완료 대기
2. 검증 결과 통합
3. 수정 사항 충돌 해결 (있는 경우)
4. 최종 빌드:
   - pnpm compile
   - pnpm build
   - pnpm lint
```

---

## 검증 체크리스트

### 코드 품질 (code-reviewer)
- [ ] Clean Architecture 의존성 규칙
- [ ] type 사용 (interface 금지)
- [ ] StyleX 스타일링
- [ ] React Router DOM 사용
- [ ] ViewModel 이벤트 패턴
- [ ] DI 패턴
- [ ] pnpm compile 통과
- [ ] pnpm build 통과
- [ ] pnpm lint 통과

### 기능 요구사항 (func-verifier)
- [ ] FR-001 ~ FR-N 구현 확인
- [ ] US-001 ~ US-N 시나리오 확인
- [ ] EC-001 ~ EC-N 예외 처리 확인
- [ ] 화면 상태 4가지 구현 확인

### UI 디자인 (ui-verifier) - 3중 검증
- [ ] Figma 디자인 조회 (get_design_context, get_screenshot)
- [ ] 소스 코드 확인 (StyleX 값)
- [ ] **Chrome MCP 실제 렌더링 확인** (take_screenshot) ← 필수
- [ ] 레이아웃 일치
- [ ] 간격 일치 (±2px)
- [ ] 색상 일치
- [ ] 타이포그래피 일치
- [ ] 불일치 발견 시 자동 수정 후 재검증

---

## 검증 결과 리포트

```markdown
## 검증 완료 리포트

### 코드 품질
- Clean Architecture: ✅
- 코딩 규칙: ✅
- 컴파일/빌드/린트: ✅

### 기능 요구사항
- 구현률: {N}/{M} (100%)
- 시나리오: {N}/{M} (100%)
- 예외 처리: {N}/{M} (100%)

### UI 디자인 (3중 검증)
| 컴포넌트 | Figma | 코드 | Chrome | 최종 |
|----------|-------|------|--------|------|
| PageView | ✅ | ✅ | ✅ | ✅ |
| HeaderSection | ✅ | ✅ | ✅ | ✅ |
| ContentSection | ✅ | 수정 | ✅ | ✅ |

- 검증 컴포넌트: {N}개 (병렬 실행)
- Figma 일치율: 100%
- Chrome 렌더링 확인: ✅

### 자동 수정된 항목
| 파일 | 항목 | Figma | 기존 | 수정 | Chrome 재확인 |
|------|------|-------|------|------|---------------|
| ContentSection.tsx | padding | 16px | 12 | 16 | ✅ |

### 수정된 파일
- {파일 목록}

### 최종 결과: ✅ 검증 통과
- 코드 품질: ✅
- 기능 요구사항: ✅
- UI 디자인 (Figma + Chrome): ✅
```

---

## 에러 처리

검증 실패 시:
1. code-reviewer: 자동 수정 후 재검증
2. func-verifier: 리포트만 출력 (수동 수정 필요)
3. ui-verifier: 자동 수정 후 재검증

수동 수정 필요 시:
```
/fix {버그 설명}
```

---

## 다음 단계

검증 통과 후:
- 기능 테스트 진행
- PR 생성
