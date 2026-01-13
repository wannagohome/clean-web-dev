# 새 기능 구현

spec.md와 technical.md를 기반으로 전체 구현을 수행합니다.

---

## ⚠️ 필수 규칙

**절대 직접 작업하지 마세요.** 모든 작업은 반드시 `Task` tool을 사용하여 sub agent에게 위임해야 합니다.

- ❌ 직접 문서 읽기 금지 → Task tool로 해당 agent 호출
- ❌ 직접 코드 작성 금지 → Task tool로 coder agent 호출
- ❌ 직접 빌드/검증 금지 → Task tool로 integrator/verifier agent 호출

---

## 입력 정보

- 기능명: $ARGUMENTS
- `docs/requirements/{날짜}-{feature}/spec/` 폴더 필요
- `docs/requirements/{날짜}-{feature}/design/` 폴더 필요 (없으면 `/system-design` 먼저 실행)

## 실행 순서

### Phase 1: 문서 확인

**반드시 Task tool을 사용하여** Explore agent로 문서를 확인하세요:

```
Task tool 호출:
- subagent_type: "Explore"
- prompt: "다음 기능의 구현 문서를 확인해주세요: {기능명}
  - docs/requirements/{날짜}-{feature}/spec/ 폴더 읽기
  - docs/requirements/{날짜}-{feature}/design/ 폴더 읽기
  - 구현 범위와 인터페이스 요약"
```

### Phase 2: Domain Layer 구현 (순차)

**반드시 Task tool을 사용하여** 순차 호출하세요:

```
Task tool 호출 1:
- subagent_type: "domain-model-coder"
- prompt: "다음 기능의 Domain 모델을 구현해주세요: {기능명}
  - design 폴더: docs/requirements/{날짜}-{feature}/design/
  - Domain Model 타입만 구현
  - design 파일의 인터페이스를 변경 없이 구현"

Task tool 호출 2 (모델 완료 후):
- subagent_type: "domain-usecase-coder"
- prompt: "다음 기능의 Repository 인터페이스와 UseCase를 구현해주세요: {기능명}
  - design 폴더: docs/requirements/{날짜}-{feature}/design/
  - Repository Interface + UseCase 구현
  - design 파일의 인터페이스를 변경 없이 구현"
```

### Phase 3: Data Layer 구현 (병렬 가능)

**반드시 한 메시지에서 3개 Task tool을 병렬로 호출하세요:**

```
Task tool 병렬 호출 (한 메시지에서 3개 동시 호출):

1. subagent_type: "data-dto-coder"
   prompt: "다음 기능의 DTO와 Mapper를 구현해주세요: {기능명}
     - design 폴더: docs/requirements/{날짜}-{feature}/design/
     - DTO 타입 + Mapper 함수만 구현"

2. subagent_type: "data-repository-coder"
   prompt: "다음 기능의 Repository 구현체를 구현해주세요: {기능명}
     - design 폴더: docs/requirements/{날짜}-{feature}/design/
     - Repository 인터페이스 구현만"

3. subagent_type: "store-coder"
   prompt: "다음 기능의 Zustand Store를 구현해주세요: {기능명}
     - design 폴더: docs/requirements/{날짜}-{feature}/design/
     - Store만 구현"
```

### Phase 4: UI Layer 구현 (ViewModel 순차 → View 병렬)

**4.1 ViewModel 구현 (순차)**

```
Task tool 호출:
- subagent_type: "viewmodel-coder"
- prompt: "다음 기능의 ViewModel을 구현해주세요: {기능명}
  - spec 폴더: docs/requirements/{날짜}-{feature}/spec/
  - design 폴더: docs/requirements/{날짜}-{feature}/design/
  - ViewModel Hook만 구현"
```

**4.2 View Scaffold 확인 (ViewModel 완료 후)**

```
Task tool 호출:
- subagent_type: "Explore"
- prompt: "다음 기능의 View Scaffold를 확인해주세요: {기능명}
  - spec 폴더: docs/requirements/{날짜}-{feature}/spec/
    - spec/screens/*.md 순회하여 화면별 컴포넌트 구조 파악
    - spec/_screen-feature-map.md에서 화면↔기능 매핑 확인
  - design 폴더: docs/requirements/{날짜}-{feature}/design/
  - UI Components 섹션의 병렬 구현 그룹 확인
  - 각 컴포넌트의 이름, nodeId, Props, 파일 경로 추출
  - 그룹별로 정리하여 보고"
```

**4.3 View 컴포넌트 구현 (병렬) + Chrome MCP 검증**

> **핵심**: 각 view-coder는 구현 후 **Chrome MCP로 실제 UI 검증**을 수행합니다.

#### 4.3.1 사전 조건: 개발 서버 확인

```
Chrome MCP list_pages()로 브라우저 상태 확인
→ 개발 서버(localhost:5173)가 없으면 사용자에게 `pnpm dev` 요청
```

#### 4.3.2 Group 1 - 독립 컴포넌트 병렬 구현

Scaffold에서 확인한 그룹별로 view-coder를 호출합니다.

```
┌─────────────────────────────────────────────────────────────┐
│ Group 1 - 독립 컴포넌트 병렬 호출 (한 메시지에서 동시 호출)    │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Task(view-coder, component: SubComponent1) ─┬─ 동시 실행     │
│ Task(view-coder, component: ListItemCard)  ─┤               │
│ Task(view-coder, component: EmptyState)    ─┘               │
│                                                              │
│ 각 view-coder 내부 프로세스:                                  │
│  1. Figma 디자인 조회 (get_design_context)                   │
│  2. 컴포넌트 구현 (StyleX)                                   │
│  3. pnpm compile && pnpm build                               │
│  4. Chrome MCP 실제 UI 검증 ← 필수                           │
│  5. 불일치 발견 시 자동 수정 루프 (최대 3회)                   │
└─────────────────────────────────────────────────────────────┘
```

```
Task tool 병렬 호출 (한 메시지에서 동시 호출):

1. subagent_type: "view-coder"
   prompt: "다음 컴포넌트를 구현해주세요: {SubComponent1}View
     - spec 폴더: docs/requirements/{날짜}-{feature}/spec/
       - spec/screens/{화면}.md에서 컴포넌트 정보 확인
     - design 폴더: docs/requirements/{날짜}-{feature}/design/
     - 컴포넌트 이름: {SubComponent1}View
     - Figma nodeId: {nodeId1}
     - 파일 경로: src/ui/features/{feature}/components/{SubComponent1}View.tsx
     - Props: { prop1: Type1; onAction: () => void; }
     - 역할: {역할 설명}
     ⚠️ 반드시 Chrome MCP로 실제 UI 검증 후 완료"

2. subagent_type: "view-coder"
   prompt: "다음 컴포넌트를 구현해주세요: {ListItem}Card
     - spec 폴더: docs/requirements/{날짜}-{feature}/spec/
       - spec/screens/{화면}.md에서 컴포넌트 정보 확인
     - design 폴더: docs/requirements/{날짜}-{feature}/design/
     - 컴포넌트 이름: {ListItem}Card
     - Figma nodeId: {nodeId2}
     - 파일 경로: src/ui/features/{feature}/components/{ListItem}Card.tsx
     - Props: { item: ItemType; onPress: () => void; }
     - 역할: {역할 설명}
     ⚠️ 반드시 Chrome MCP로 실제 UI 검증 후 완료"
```

#### 4.3.3 Group 2 - 의존 컴포넌트 (Group 1 완료 후)

```
[Group 1 완료 대기]
[Group 2 병렬 호출 - 동일하게 Chrome MCP 검증 포함]
```

#### 4.3.4 메인 View (마지막)

```
마지막 Task tool 호출 (메인 View):
- subagent_type: "view-coder"
- prompt: "다음 메인 View를 구현해주세요: {Feature}View
  - design 폴더: docs/requirements/{날짜}-{feature}/design/
  - 컴포넌트 이름: {Feature}View (메인)
  - Figma nodeId: {mainNodeId}
  - 파일 경로: src/ui/features/{feature}/{Feature}View.tsx
  - 역할: 화면 상태에 따라 서브 컴포넌트 렌더링
  - 서브 컴포넌트: {SubComponent1}View, {ListItem}Card (이미 구현됨)
  ⚠️ 반드시 Chrome MCP로 전체 화면 검증 후 완료"
```

#### 4.3.5 Chrome MCP 검증 필수 사항

각 view-coder가 완료 시 반드시 확인해야 할 것:
```
✅ take_screenshot(): 브라우저 렌더링 캡처
✅ get_screenshot(nodeId): Figma 디자인 캡처
✅ 시각적 비교: 레이아웃, 간격, 색상, 타이포그래피
✅ 불일치 시: 자동 수정 → 재컴파일 → reload → 재확인
```

### Phase 5: 통합 (순차)

**반드시 Task tool을 사용하여** 순차 호출하세요:

```
Task tool 호출 1:
- subagent_type: "di-integrator"
- prompt: "다음 기능의 DI Container 등록을 수행해주세요: {기능명}
  - design 폴더: docs/requirements/{날짜}-{feature}/design/
  - ContainerToken.ts에 토큰 추가
  - Container.ts에 바인딩 추가"

Task tool 호출 2 (DI 완료 후):
- subagent_type: "route-integrator"
- prompt: "다음 기능의 라우팅을 설정해주세요: {기능명}
  - spec 폴더: docs/requirements/{날짜}-{feature}/spec/
  - routes.tsx에 라우트 추가"
```

### Phase 6: 검증

**반드시 Skill tool을 사용하여** `/verify` 커맨드를 실행하세요:

```
Skill tool 호출:
- skill: "verify"
- args: "{기능명}"
```

검증 결과에 따라 미충족 항목이 있으면 해당 coder agent를 다시 호출하세요:
- 코드 품질 문제 → 해당 coder 재호출
- 기능 미충족 → 해당 coder 재호출
- UI 불일치 (Critical) → view-coder 재호출

## 핵심 규칙

- ✅ 병렬 가능한 작업은 **한 메시지에서 여러 Task tool 호출**
- ✅ 각 단계 완료 후 다음 단계 진행
- ✅ 인터페이스 변경 필요 시 `/system-design` 재실행
- ✅ **view-coder는 Chrome MCP로 실제 UI 검증 필수**
- ✅ **Figma 디자인 가이드 100% 준수** (nodeId가 있으면 반드시 조회)
- ✅ **불일치 발견 시 자동 수정 루프 실행** (최대 3회)
- ⛔ Coder가 technical.md 인터페이스 임의 변경 금지
- ⛔ **메인 에이전트가 직접 작업 금지**
- ⛔ **Chrome 렌더링 확인 없이 View 구현 완료 금지**

## 출력

sub agent들의 결과를 종합하여 보고:
- 구현된 파일 목록
- 검증 결과
