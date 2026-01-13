# 문서 동기화 검증

spec과 design 문서 간 **일관성을 검증**하고 불일치를 자동 수정합니다.

---

## ⚠️ 필수 규칙

**절대 직접 작업하지 마세요.** 모든 작업은 반드시 `Task` tool을 사용하여 sub agent에게 위임해야 합니다.

- ❌ 직접 동기화 검증 금지 → Task tool로 doc-sync-verifier 호출

---

## 입력 정보

- 기능명: $ARGUMENTS
- 옵션: `--report-only` (수정 없이 리포트만)
- 옵션: `--fix` (자동 수정 포함, 기본값)

## 전제 조건

이 커맨드 실행 전에 다음이 완료되어야 합니다:

- `/spec {기능명}` 완료 → 기능별 spec 파일 존재
- `/spec-screens {기능명}` 완료 → 화면별 spec 파일 존재 (선택)
- spec 파일에 `@sync`, `@related` 태그 포함

## 검증 대상

### 1. @sync 태그

**형식**:
```markdown
{값} <!-- @sync: {상대경로}#{섹션ID} -->
```

**검증**:
- 참조 대상의 값과 현재 값 비교
- 불일치 시 원본 값으로 자동 수정 (--report-only 미지정 시)

### 2. @related 태그

**형식**:
```markdown
<!-- @related: {상대경로}#{섹션ID}, {상대경로}#{섹션ID} -->
```

**검증**:
- 참조된 파일/섹션 존재 여부 확인
- 존재하지 않으면 경고

### 3. Figma nodeId

**검증**:
- 동일 nodeId가 여러 컴포넌트에 할당되었는지 확인
- 중복 시 경고

### 4. FR 커버리지

**검증**:
- 모든 FR-XXX가 최소 하나의 화면에 매핑되었는지 확인
- 미매핑 시 경고

## 실행 순서

### Step 1: 문서 동기화 검증

**반드시 Task tool을 사용하여** doc-sync-verifier agent를 호출하세요:

```
Task tool 호출:
- subagent_type: "doc-sync-verifier"
- prompt: "다음 기능의 문서 동기화를 검증해주세요: {기능명}
  - spec 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/spec/
  - design 폴더 경로: docs/requirements/{YYYY-MM-DD}-{feature}/design/
  - 옵션: {--report-only 또는 --fix}

  검증 항목:
  1. @sync 태그 값 동기화 검증
  2. @related 태그 참조 유효성 검사
  3. Figma nodeId 중복 검사
  4. FR 커버리지 검사

  출력:
  - 콘솔에 검증 리포트 출력
  - --fix 옵션 시 불일치 자동 수정"
```

## 검증 리포트 형식

```markdown
## 문서 동기화 검증 리포트

### 검증 대상
- spec 파일: {N}개
- design 파일: {N}개
- 총 문서: {N}개

---

### @sync 태그 검증

| 상태 | 파일 | 태그 위치 | 참조 대상 | 현재값 | 원본값 |
|-----|------|----------|----------|-------|-------|
| ❌ MISMATCH | spec/ticket.md:45 | ../design/ticket.md#max | 100 | 99 |

**요약:**
- 총 @sync 태그: {N}개
- 일치: {N}개 ✅
- 불일치: {N}개 ❌

---

### @related 태그 검증

| 상태 | 파일 | 참조 대상 |
|-----|------|----------|
| ⚠️ NOT_FOUND | spec/screens/result.md:67 | ../ticket.md#EC-999 |

---

### Figma nodeId 검증

| 상태 | nodeId | 위치 1 | 위치 2 |
|-----|--------|-------|-------|
| ⚠️ DUPLICATE | 6352:7027 | spec/screens/main.md | spec/screens/result.md |

---

### FR 커버리지 검증

| 상태 | FR ID | 화면 매핑 |
|-----|-------|----------|
| ⚠️ NOT_MAPPED | FR-015 | 없음 |

---

### 최종 결과

| 항목 | 상태 |
|-----|------|
| @sync 일관성 | ✅ / ❌ |
| @related 유효성 | ✅ / ⚠️ |
| nodeId 고유성 | ✅ / ⚠️ |
| FR 커버리지 | ✅ / ⚠️ |

**총점: {N}/{M} 통과**
```

## 옵션 사용 예시

```bash
# 검증 + 자동 수정 (기본)
/sync-docs ai-studio

# 리포트만 (수정 없음)
/sync-docs ai-studio --report-only
```

## 자동 수정 대상

| 불일치 유형 | 자동 수정 | 비고 |
|------------|----------|------|
| @sync VALUE_MISMATCH | ✅ | 원본 값으로 변경 |
| @sync TARGET_NOT_FOUND | ❌ | 수동 확인 필요 |
| @related FILE_NOT_FOUND | ❌ | 수동 확인 필요 |
| @related SECTION_NOT_FOUND | ❌ | 수동 확인 필요 |
| DUPLICATE_NODE_ID | ❌ | 수동 확인 필요 |
| FR_NOT_MAPPED | ❌ | 수동 확인 필요 |

## 다음 단계

동기화 검증 완료 후:
- 수동 조치 필요 항목 확인
- `/system-design {기능명}` - 기술 설계로 진행
- `/implement {기능명}` - 구현으로 진행
