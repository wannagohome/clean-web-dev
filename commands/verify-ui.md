---
name: verify-ui
description: Figma 디자인과 구현된 UI만 비교 검증합니다.
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, Task, mcp__figma-dev-mode-mcp-server__*, mcp__chrome-devtools__*
---

# /verify-ui 커맨드

## 사용법

```
/verify-ui {기능명}
```

또는 특정 컴포넌트만:
```
/verify-ui {기능명} --component {컴포넌트명}
```

예시:
```
/verify-ui 마이 루틴
/verify-ui 챌린지 참여 --component ChallengeCard
```

---

## 전제 조건

- `docs/requirements/{날짜}-{feature}/spec/` 폴더 존재
  - `spec/screens/*.md` 화면별 스펙 파일 (Figma nodeId 포함)
  - `spec/_screen-feature-map.md` 화면↔기능 매핑 테이블
- 구현된 View 컴포넌트 존재

---

## 실행 워크플로우

### Phase 0: 개발 서버 확인

```
1. Chrome MCP list_pages()로 브라우저 상태 확인
2. 개발 서버(localhost:5173)가 없으면:
   → 사용자에게 `pnpm dev` 실행 요청
3. 검증할 화면으로 이동: navigate_page(url)
```

### Phase 1: 컴포넌트별 병렬 검증 (ui-verifier x N)

> **핵심**: 모든 컴포넌트를 **병렬로 동시 검증**합니다.

```
┌─────────────────────────────────────────────────────────────┐
│ 컴포넌트별 병렬 검증 (한 메시지에서 동시 호출)                  │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│ Task(ui-verifier, component: PageView)     ─┐               │
│ Task(ui-verifier, component: HeaderSection) ─┼─ 동시 실행    │
│ Task(ui-verifier, component: ContentSection)─┤              │
│ Task(ui-verifier, component: ListItem)      ─┘               │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

각 컴포넌트에서 3중 검증:
```
1. Figma 디자인 조회 (get_design_context, get_screenshot)
2. 소스 코드 확인 (StyleX 스타일 값)
3. Chrome MCP 실제 렌더링 확인 (take_screenshot, take_snapshot)
→ 불일치 발견 시 자동 수정 + 재검증 루프
```

### Phase 2: 결과 통합

```
1. 모든 병렬 검증 완료 대기
2. 검증 결과 통합
3. 수정 사항 충돌 해결 (있는 경우)
4. 최종 빌드: pnpm compile
```

---

## 검증 항목

### 1. 레이아웃
- flexDirection
- justifyContent
- alignItems
- gap

### 2. 간격
- padding (상하좌우)
- margin (상하좌우)
- gap

### 3. 색상
- backgroundColor
- color
- borderColor

### 4. 타이포그래피
- fontSize
- fontWeight
- lineHeight
- letterSpacing

### 5. 크기
- width
- height
- minWidth, maxWidth
- minHeight, maxHeight

---

## 허용 오차

- 간격: ±2px
- 폰트 크기: 정확히 일치
- 색상: 정확히 일치 (HEX 기준)

---

## 검증 프로세스

### 3중 검증 (Figma + 코드 + Chrome MCP)

1. spec/screens/*.md 파일들에서 Figma nodeId 목록 추출
   - 화면별로 병렬 검증 가능
   - _screen-feature-map.md로 화면-기능 매핑 확인

2. 각 컴포넌트별 (병렬 실행):
   ```
   ┌─────────────────────────────────────────────────────────────┐
   │ A. Figma 디자인 조회                                         │
   │    - get_screenshot(nodeId): 시각적 확인                     │
   │    - get_design_context(nodeId): 스타일 값 추출              │
   └─────────────────────────────────────────────────────────────┘
                                ↓
   ┌─────────────────────────────────────────────────────────────┐
   │ B. 소스 코드 확인                                            │
   │    - View 코드 읽기: StyleX 값 확인                          │
   └─────────────────────────────────────────────────────────────┘
                                ↓
   ┌─────────────────────────────────────────────────────────────┐
   │ C. Chrome MCP 실제 렌더링 확인 (필수)                        │
   │    - take_screenshot(): 브라우저 렌더링 캡처                  │
   │    - Figma 스크린샷과 시각적 비교                             │
   │    - 실제 적용된 스타일 값 확인                               │
   └─────────────────────────────────────────────────────────────┘
   ```

3. 불일치 발견 시 자동 수정 루프 (최대 3회):
   ```
   수정 → pnpm compile → navigate_page(reload) → 재검증
   ```

4. 모든 컴포넌트 통과 후 최종 빌드 확인

---

## 검증 결과 리포트

```markdown
## UI 검증 완료 리포트

### 검증 방식
- Figma 디자인 조회: ✅
- 소스 코드 확인: ✅
- Chrome MCP 실제 렌더링: ✅
- 병렬 실행: ✅ ({N}개 컴포넌트 동시 검증)

### 검증된 컴포넌트 (3중 검증)
| 컴포넌트 | nodeId | Figma | 코드 | Chrome | 최종 |
|----------|--------|-------|------|--------|------|
| {Feature}PageView | 123:456 | ✅ | ✅ | ✅ | ✅ |
| {Feature}HeaderSection | 123:457 | ✅ | ✅ | ✅ | ✅ |
| {Feature}ContentSection | 123:458 | ✅ | 수정 | ✅ | ✅ |

### 자동 수정된 항목
| 파일 | 항목 | Figma | 기존 | 수정 | Chrome 재확인 |
|------|------|-------|------|------|---------------|
| HeaderSection.tsx | padding | 16px | 12 | 16 | ✅ |

### 최종 결과
- 검증 컴포넌트: {N}개
- 1차 통과: {N}개
- 자동 수정 후 통과: {N}개
- Chrome 렌더링 확인: {N}개

### ✅ UI 검증 통과
- pnpm compile: ✅
- Figma 일치율: 100%
- Chrome 렌더링 확인: 완료
```

---

## 특정 컴포넌트만 검증

```
/verify-ui {기능명} --component {컴포넌트명}
```

이 경우:
- spec/screens/*.md에서 해당 컴포넌트의 nodeId만 찾음
- 해당 컴포넌트만 검증
