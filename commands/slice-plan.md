# 슬라이스 계획 수립

spec/ 폴더와 design/ 폴더를 기반으로 구현 슬라이스를 분할합니다.

---

## 개요

**슬라이스 기반 개발 워크플로우**는 기존 `/implement`의 대안으로, 커밋 단위로 점진적 구현이 가능합니다.

### 기존 `/implement` vs `/slice-plan` + `/slice-implement`

| 항목 | /implement | /slice-plan + /slice-implement |
|------|------------|--------------------------------|
| 커밋 | 한 번에 전체 | 슬라이스별 개별 커밋 |
| 리뷰 | 대규모 변경 리뷰 | 작은 단위 리뷰 |
| 중단/재개 | 어려움 | 슬라이스 단위로 재개 가능 |
| 속도 | 빠름 (병렬) | 약간 느림 (순차) |

---

## ⚠️ 필수 규칙

**절대 직접 작업하지 마세요.** 모든 작업은 반드시 `Task` tool을 사용하여 sub agent에게 위임해야 합니다.

---

## 입력 정보

- 기능명: $ARGUMENTS
- `docs/requirements/{날짜}-{feature}/spec/` 폴더 필요
- `docs/requirements/{날짜}-{feature}/design/` 폴더 필요 (없으면 `/system-design` 먼저 실행)

---

## 사전 조건 확인

### Step 0: 필수 문서 확인

```
Task tool 호출:
- subagent_type: "Explore"
- prompt: "다음 기능의 구현 문서를 확인해주세요: {기능명}
  - docs/requirements/{날짜}-{feature}/spec/ 폴더 존재 확인
  - docs/requirements/{날짜}-{feature}/design/ 폴더 존재 확인
  - 두 폴더가 없으면 에러 보고"
```

폴더가 없으면:
- spec/ 없음 → `/spec {기능명}` 안내
- design/ 없음 → `/system-design {기능명}` 안내

---

## 실행 순서

### Step 1: 슬라이스 분할

**반드시 Task tool을 사용하여** slice-planner agent를 호출하세요:

```
Task tool 호출:
- subagent_type: "slice-planner"
- prompt: "다음 기능을 구현 슬라이스로 분할해주세요: {기능명}
  - spec 폴더: docs/requirements/{날짜}-{feature}/spec/
  - design 폴더: docs/requirements/{날짜}-{feature}/design/

  산출물:
  - docs/requirements/{날짜}-{feature}/slices/_index.md
  - docs/requirements/{날짜}-{feature}/slices/slice-01-*.md ~ slice-N-*.md

  분할 기준:
  - Clean Architecture 레이어별 분리
  - 한 슬라이스 = 한 의미 있는 커밋
  - 각 슬라이스는 독립적으로 컴파일 가능"
```

---

## 출력

```
docs/requirements/{날짜}-{feature}/slices/
├── _index.md                    # 전체 슬라이스 목록 및 진행 상태
├── slice-01-domain-models.md
├── slice-02-domain-usecase.md
├── slice-03-data-layer.md
├── slice-04-store.md
├── slice-05-viewmodel.md
├── slice-06-view-*.md
└── slice-07-integration.md
```

---

## 다음 단계

슬라이스 계획 완료 후 사용자에게 안내:

```markdown
## 슬라이스 계획 완료

### 생성된 슬라이스
| # | 슬라이스명 | 파일 수 | 관련 AC |
|---|-----------|---------|---------|
| 01 | Domain Models | 3 | - |
| 02 | Domain UseCase | 2 | AC-01 |
| ... | ... | ... | ... |

### 구현 명령어
- 전체 순차 구현: `/slice-implement {기능명}`
- 특정 슬라이스만: `/slice-implement {기능명} --slice=01`
- 다음 슬라이스 이어서: `/slice-implement {기능명} --continue`
```

---

## 슬라이스 재분할

이미 슬라이스가 있는 경우 재분할 여부 확인:

```
기존 slices/ 디렉토리가 발견됨:
- 진행 중인 슬라이스가 있으면 경고
- 재분할 시 기존 진행 상태 초기화됨을 안내
```
