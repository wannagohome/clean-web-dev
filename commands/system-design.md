---
name: system-design
description: spec 문서를 기반으로 기능별 기술 설계서(design/*.md)를 작성합니다.
allowed-tools: Task
---

# /system-design 커맨드

## 사용법

```
/system-design {기능명}
```

예시:
```
/system-design ai-studio
/system-design 챌린지 참여
```

---

## 메인 에이전트 역할

> **중요**: 메인 에이전트는 **절대 직접 작업하지 않습니다**.
> 모든 작업은 sub agent에게 위임하고, 결과를 취합하여 보고만 합니다.

메인 에이전트가 하는 일:
1. spec 폴더 확인 및 기능 파일 목록 파악
2. sub agent에게 Task 위임
3. sub agent 결과를 취합하여 사용자에게 보고

메인 에이전트가 **하면 안 되는 일**:
- ❌ 직접 spec 파일 읽고 분석
- ❌ 직접 설계 문서 작성
- ❌ 직접 코드 탐색
- ❌ 직접 Figma 분석

---

## 출력 구조

기술 설계서는 **기능별로 분할**되어 생성됩니다:

```
docs/requirements/{날짜}-{feature}/
├── README.md                 # (기존) 전체 개요
├── spec/                     # (기존) 요구사항 명세
└── design/                   # 기술 설계 (기능별)
    ├── _overview.md          # 아키텍처 개요 + 폴더 구조
    ├── _shared.md            # 공통 요소 (Analytics, 디자인 토큰, DI)
    ├── {feature-1}.md        # 기능1 설계 (Domain+API+State+UI)
    ├── {feature-2}.md        # 기능2 설계 (Domain+API+State+UI)
    └── ...
```

**핵심 원칙**: 각 기능 파일에는 해당 기능의 **모든 레이어**가 포함됩니다.

예시 (`design/ticket.md`):
```markdown
# 사용권 시스템 기술 설계

## 1. Domain Model
## 2. API (Endpoint, DTO, Mapper)
## 3. Store (Zustand)
## 4. ViewModel
## 5. UI Components
```

---

## 전제 조건

- `docs/requirements/{날짜}-{feature}/spec/` 폴더가 존재해야 함
- spec 폴더에 기능별 요구사항 파일이 있어야 함

---

## 실행 워크플로우

### Phase 1: spec 구조 파악

```
1. spec/ 폴더의 기능 파일 목록 확인
2. 각 기능 파일 매핑:
   - spec/ticket.md → design/ticket.md
   - spec/referral.md → design/referral.md
   - spec/generation.md → design/generation.md
   - ...
```

### Phase 2: 기능별 설계 (병렬 실행)

각 기능 파일에 대해 **병렬로** 설계 agent들을 호출합니다.

> **중요**: 레이어별이 아니라 **기능별**로 병렬 실행합니다.

```
┌─────────────────────────────────────────────────────────────┐
│                    병렬 실행 그룹                            │
├───────────────┬───────────────┬───────────────┬─────────────┤
│ feature-1     │ feature-2     │ feature-3     │ _shared     │
│ 설계          │ 설계          │ 설계          │ 설계        │
│               │               │               │             │
│ Domain+API+   │ Domain+API+   │ Domain+API+   │ Analytics   │
│ State+UI      │ State+UI      │ State+UI      │ DI Token    │
│ 통합 설계     │ 통합 설계     │ 통합 설계     │ 공통 상수   │
└───────────────┴───────────────┴───────────────┴─────────────┘
```

#### Task: 기능별 설계 (feature-designer 역할)

```
Task(agent: interface-designer):
입력:
  - spec 파일: docs/requirements/{날짜}-{feature}/spec/{sub-feature}.md
  - 출력 파일: docs/requirements/{날짜}-{feature}/design/{sub-feature}.md
작업:
  - spec 파일의 요구사항 분석
  - Domain Model 설계
  - API Endpoint + DTO + Mapper 설계
  - Store 상태 설계 (필요시)
  - ViewModel 상태/이벤트 설계
  - UI Component Props/구조 설계
출력: design/{sub-feature}.md (전체 레이어 포함)
```

#### Task: 아키텍처 개요 작성

```
Task(agent: interface-designer):
입력: docs/requirements/{날짜}-{feature}/spec/_overview.md
작업:
  - 전체 아키텍처 다이어그램
  - 폴더 구조 정의
  - 의존성 관계 정리
출력: docs/requirements/{날짜}-{feature}/design/_overview.md
```

#### Task: 공통 요소 설계

```
Task(agent: interface-designer):
입력: 전체 spec 파일들
작업:
  - Analytics 이벤트 목록
  - 디자인 토큰
  - DI Container Token
  - 라우팅 설정
  - 공통 상수/메시지
출력: docs/requirements/{날짜}-{feature}/design/_shared.md
```

### Phase 3: View 분해 (순차 실행)

```
Task(agent: view-scaffolder):
입력:
  - spec/screens/ 폴더 (화면별 스펙 문서)
  - spec/_screen-feature-map.md (화면↔기능 매핑)
  - design/ 폴더의 모든 기능 파일
작업:
  - spec/screens/*.md 순회하여 화면별 컴포넌트 구조 파악
  - Figma 디자인 분석 (실패 시 분할 조회)
  - 각 기능 파일의 UI Component 섹션 보강
  - Props 상세화
  - 컴포넌트 계층 구조 정리
출력: 각 design/{sub-feature}.md의 UI 섹션 업데이트
```

---

## 기능별 설계 파일 템플릿

```markdown
# {기능명} 기술 설계

> {기능 설명}

## 1. Domain Model

```typescript
// src/domain/models/{Feature}.ts

type {Entity} = {
  id: string;
  // ...
};
```

## 2. API

### 2.1 Endpoints

| Method | Path | 설명 |
|--------|------|------|
| GET | /api/... | ... |

### 2.2 DTO

```typescript
// Request DTO
type {Action}RequestDTO = { ... };

// Response DTO
type {Action}ResponseDTO = { ... };
```

### 2.3 Mapper

```typescript
// DTO → Domain
static toDomain(dto: ResponseDTO): Entity { ... }
```

## 3. Repository

```typescript
type {Feature}Repository = {
  get{Entity}: () => Promise<{Entity}>;
};
```

## 4. UseCase

```typescript
type {Action}UseCase = {
  execute: (input: Input) => Promise<Output>;
};
```

## 5. Store (필요시)

```typescript
// src/data/stores/use{Feature}Store.ts

type State = { ... };
type Actions = { ... };
```

## 6. ViewModel

```typescript
// src/ui/features/{feature}/{Page}ViewModel.ts

const use{Page}ViewModel = () => {
  // state, handlers
};
```

## 7. UI Components

### 7.1 {ComponentName}

```typescript
type {ComponentName}Props = { ... };
```

## 8. 파일 경로 요약

| 파일 | 설명 |
|------|------|
| `src/domain/models/...` | ... |
| `src/ui/features/...` | ... |
```

---

## Sub Agent 실패 처리

> **중요**: 실패가 발생해도 메인 에이전트가 직접 처리하지 않습니다.
> Sub agent가 내부적으로 재시도하거나, 작업을 분할하여 처리합니다.

### Figma 에러 처리 (view-scaffolder 담당)
- **이미지 크기 초과 에러**: get_metadata로 구조 파악 후 개별 nodeId로 분할 조회
- **API 에러**: 재시도 (최대 3회)
- **nodeId 찾기 실패**: spec/screens/*.md의 매핑 정보 활용 또는 GAP으로 기록

### 일반 에러 처리
- 모든 sub agent는 실패 시 재시도
- 백엔드 API 스펙 미확정 시 GAP으로 기록
- 최종 실패 시 GAP으로 기록하고 진행

---

## 문서 작성 원칙

1. **최신 상태만 유지**: 변경 이력, 히스토리, 버전 정보 금지. 항상 현재 상태만 기록.
2. **추측 절대 금지**: 확인되지 않은 내용은 작성하지 않음. 불확실한 내용은 Gap으로 남김.
3. **기능 완결성**: 한 기능 파일에서 Domain~UI까지 모든 레이어 포함.
4. **파일 크기 목표**: 각 파일 200~500 lines (한 번에 파악 가능한 분량).

---

## 다음 단계

design 폴더 작성 완료 후:
```
/implement {기능명}
```
