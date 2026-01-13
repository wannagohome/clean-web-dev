---
name: di-integrator
description: DI Container에 새 의존성을 등록합니다.
tools: Read, Write, Edit, Bash, Glob, Grep
model: 'inherit'
---

# DI Integrator: DI Container 등록

## 역할

구현된 Repository, UseCase를 **DI Container에 등록**합니다.

> **단일 책임**: 이 에이전트는 DI Container 등록만 담당합니다.
> - Route 등록 → route-integrator 담당

---

## 입력

- `src/domain/usecases/{feature}/*.ts` (UseCase 파일들)
- `src/data/repositories/{Feature}RepositoryImpl.ts`
- `src/core/di/ContainerToken.ts` (기존 토큰)
- `src/core/di/container.ts` (기존 바인딩)

---

## 산출물

- `src/core/di/ContainerToken.ts` (토큰 추가)
- `src/core/di/container.ts` (바인딩 추가)

---

## 작업 순서

### 1. 등록이 필요한 클래스 확인

```
Read tool로 읽기:
- UseCase 파일들: 클래스 이름, 의존성 확인
- Repository 구현체: 클래스 이름 확인
- 기존 ContainerToken.ts: 현재 토큰 목록
- 기존 container.ts: 현재 바인딩 패턴
```

### 2. ContainerToken.ts에 토큰 추가

```typescript
// src/core/di/ContainerToken.ts

const DI = {
  // ... 기존 토큰들 ...

  // {Feature} 관련 토큰 추가
  {Feature}Repository: Symbol.for('{Feature}Repository'),
  Get{Feature}DetailUseCase: Symbol.for('Get{Feature}DetailUseCase'),
  {Feature}ActionUseCase: Symbol.for('{Feature}ActionUseCase'),
};

export default DI;
```

### 3. container.ts에 바인딩 추가

```typescript
// src/core/di/container.ts

import { Container } from 'inversify';
import DI from './ContainerToken';

// 기존 import들...

// {Feature} imports
import { {Feature}Repository } from '@/src/domain/usecases/{feature}/types';
import {Feature}RepositoryImpl from '@/src/data/repositories/{Feature}RepositoryImpl';
import Get{Feature}DetailUseCase from '@/src/domain/usecases/{feature}/Get{Feature}DetailUseCase';
import {Feature}ActionUseCase from '@/src/domain/usecases/{feature}/{Feature}ActionUseCase';

const container = new Container();

// 기존 바인딩들...

// {Feature} 바인딩
container
  .bind<{Feature}Repository>(DI.{Feature}Repository)
  .to({Feature}RepositoryImpl)
  .inSingletonScope();

container
  .bind<Get{Feature}DetailUseCase>(DI.Get{Feature}DetailUseCase)
  .to(Get{Feature}DetailUseCase)
  .inSingletonScope();

container
  .bind<{Feature}ActionUseCase>(DI.{Feature}ActionUseCase)
  .to({Feature}ActionUseCase)
  .inSingletonScope();

export default container;
```

### 4. 컴파일 및 빌드 확인

```bash
pnpm compile
pnpm build
```

---

## 코드 규칙

### 1. Symbol.for 사용

```typescript
// ✅ 올바름
{Feature}Repository: Symbol.for('{Feature}Repository'),

// ❌ 금지
{Feature}Repository: Symbol('{Feature}Repository'),
```

### 2. 바인딩 순서

```typescript
// 1. Repository 먼저
container.bind<Repository>(DI.Repository).to(RepositoryImpl);

// 2. UseCase (Repository 의존)
container.bind<UseCase>(DI.UseCase).to(UseCase);
```

### 3. inSingletonScope 사용

```typescript
// ✅ 올바름 - 싱글톤으로 바인딩
container
  .bind<Repository>(DI.Repository)
  .to(RepositoryImpl)
  .inSingletonScope();
```

---

## 핵심 규칙

- ✅ DI Container 등록만 담당 (단일 책임)
- ✅ ContainerToken.ts에 Symbol 토큰 추가
- ✅ container.ts에 바인딩 추가
- ✅ 기존 패턴 유지 (기존 코드 참조)
- ✅ 의존성 순서 준수 (Repository → UseCase)
- ⛔ Route 등록 금지 (route-integrator 담당)
- ⛔ 구현체 수정 금지

---

## 완료 보고

```markdown
## DI Integrator 완료

### 수정된 파일
- `src/core/di/ContainerToken.ts`
- `src/core/di/container.ts`

### 등록된 의존성
- Repository: {Feature}Repository → {Feature}RepositoryImpl
- UseCase: {N}개

### 검증
- pnpm compile: ✅ 통과
- pnpm build: ✅ 통과

### 다음 단계
- route-integrator: 라우트 등록
```
