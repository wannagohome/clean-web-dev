# clean-web-dev

Clean Architecture 기반 웹 개발 워크플로우 (요구사항 → 설계 → 구현 → 검증 → QA)

## 설치

```bash
# 로컬에서 설치
/plugin install /Users/a12282046/claude-plugins/clean-web-dev

# 또는 GitHub에서 설치 (배포 후)
/plugin install github:your-username/clean-web-dev
```

## 커맨드

| 커맨드 | 설명 |
|--------|------|
| `/clean-web-dev:change` | /change 커맨드 |
| `/clean-web-dev:fix` | /fix 커맨드 |
| `/clean-web-dev:implement` | 새 기능 구현 |
| `/clean-web-dev:qa-plan` | /qa-plan 커맨드 |
| `/clean-web-dev:qa-run` | /qa-run 커맨드 |
| `/clean-web-dev:qa` | /qa 커맨드 |
| `/clean-web-dev:slice-implement` | 슬라이스 단위 구현 |
| `/clean-web-dev:slice-plan` | 슬라이스 계획 수립 |
| `/clean-web-dev:spec-screens` | 화면별 스펙 문서 생성 |
| `/clean-web-dev:spec` | 요구사항 명세서 작성 |
| `/clean-web-dev:sync-docs` | 문서 동기화 검증 |
| `/clean-web-dev:system-design` | /system-design 커맨드 |
| `/clean-web-dev:verify-ui` | /verify-ui 커맨드 |
| `/clean-web-dev:verify` | /verify 커맨드 |

## 에이전트

### 00-common
- `figma-reading-strategy`: 

### 01-requirements
- `doc-sync-verifier`: spec과 design 문서 간 일관성을 검증하고 불일치를 수정합니다.
- `figma-mapper`: Figma 디자인의 nodeId를 화면/컴포넌트에 매핑합니다.
- `gap-detector`: 기획서와 디자인에서 미정의된 케이스를 검출합니다.
- `requirements-analyst`: Confluence 기획 문서 및 Figma 디자인을 분석하여 기능 요구사항을 추출합니다.
- `screen-spec-writer`: spec 파일과 Figma 디자인을 분석하여 화면별 스펙 문서를 작성합니다.
- `ux-analyst`: 유저 시나리오와 화면 흐름을 정의합니다.

### 02-design
- `api-designer`: API 엔드포인트와 DTO 스키마를 설계합니다.
- `interface-designer`: spec 파일을 기반으로 기능별 기술 설계 파일을 작성합니다. (Domain + API + State + UI 통합)
- `slice-planner`: spec/과 design/을 분석하여 커밋 단위로 분리된 구현 슬라이스를 계획합니다.
- `state-designer`: Zustand Store와 ViewModel 상태를 설계합니다.
- `view-scaffolder`: View 컴포넌트 분해 계획을 수립합니다.

### 03-implement
- `data-dto-coder`: DTO와 Mapper를 구현합니다.
- `data-repository-coder`: Repository 구현체를 작성합니다.
- `domain-model-coder`: Domain 모델 타입을 구현합니다.
- `domain-usecase-coder`: Repository 인터페이스와 UseCase를 구현합니다.
- `store-coder`: Zustand Store를 구현합니다.
- `view-coder`: Figma 디자인 기반으로 개별 View 컴포넌트를 구현합니다.
- `viewmodel-coder`: ViewModel Hook을 구현합니다.

### 04-integrate
- `di-integrator`: DI Container에 새 의존성을 등록합니다.
- `route-integrator`: React Router DOM에 새 라우트를 등록합니다.

### 05-verify
- `code-reviewer`: 코드 품질과 아키텍처 규칙을 검증합니다.
- `func-verifier`: 기능 요구사항 구현을 검증합니다.
- `ui-verifier`: Figma 디자인과 구현된 UI를 비교 검증합니다.

### 06-qa
- `e2e-tester`: 테스트 플랜에 따라 concurrent-browser-mcp로 E2E 테스트를 병렬 실행하고 UI를 검증합니다.
- `qa-analyst`: spec.md와 Figma 디자인을 분석하여 테스트 케이스를 추출합니다.
- `qa-planner`: 테스트 케이스를 기반으로 E2E 테스트 플랜을 수립합니다.

## 워크플로우

```
┌─────────────────────────────────────────────────────────────────┐
│ 01-REQUIREMENTS                                                 │
│  /clean-web-dev:spec {기능명}                                    │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 02-DESIGN                                                       │
│  /clean-web-dev:system-design {기능명}                           │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 03-IMPLEMENT + 04-INTEGRATE                                     │
│  /clean-web-dev:implement {기능명}                               │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 05-VERIFY                                                       │
│  /clean-web-dev:verify {기능명}                                  │
└─────────────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│ 06-QA                                                           │
│  /clean-web-dev:qa {기능명}                                      │
└─────────────────────────────────────────────────────────────────┘
```

## 라이선스

MIT
