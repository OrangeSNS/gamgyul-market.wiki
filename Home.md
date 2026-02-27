# Git 작업 규칙 (Issue/Project + Conventional Commits + dev 브랜치)

## 0) 브랜치 전략

- `main` : 배포/릴리즈 기준 브랜치 (직접 작업 금지)
- `dev` : 통합 개발 브랜치 (기능들이 모이는 곳)
- 작업 브랜치: `feat/*`, `fix/*`, `refactor/*`, `chore/*` 등 → **PR로 dev에 병합**

권장 보호 규칙(가능하면):

- `main`, `dev` 직접 push 금지
- PR 필수 + 최소 1명 리뷰(팀 규모에 맞게)
- CI 통과 후 merge

---

## 1) 이슈 & 프로젝트 보드 사용 규칙

### 1-1. 이슈 생성

- 모든 작업은 **이슈로 시작** (버그/기능/리팩토링/문서 모두)
- 이슈 내용에 아래 포함:
    - 목적(왜 하는지)
    - 작업 범위(무엇을 포함/제외)
    - 완료 조건(DoD)
    - 참고 링크(디자인/기획/스크린샷 등)

예시(DoD 포함):

- [ ]  기능 동작 확인
- [ ]  예외/에러 처리
- [ ]  간단 테스트(또는 재현 절차)
- [ ]  문서/주석(필요 시)

### 1-2. 프로젝트 보드(칸반) 운용

- `Todo` → `In Progress` → `Review(PR)` → `Done`
- PR 열면 이슈를 `Review(PR)`로 이동
- 머지되면 `Done`

---

## 2) 브랜치 네이밍 규칙 (이슈 기반)

이슈 번호를 브랜치에 포함(추적 쉬움)

형식:

- `feat/#이슈번호-짧은-설명`
- `fix/#이슈번호-짧은-설명`
- `refactor/#이슈번호-짧은-설명`
- `chore/#이슈번호-짧은-설명`

예시:

- `feat/123-toolbar-hotkey`
- `fix/87-nullref-in-spawn`
- `refactor/56-tower-damage-pipeline`
- `docs/12-git-rules`

---

## 3) 커밋 메시지 컨벤션 (Conventional Commits)

### 3-1. 기본 형식

**`type(scope): subject`**

- `type`은 필수
- `scope`는 선택(모듈/기능 영역)
- `subject`는 명령형/현재형으로 짧게(마침표 X)

예시:

- `feat(toolbar): add number key selection`
- `fix(network): prevent double spawn on host`
- `refactor(tower): split attack pipeline`
- `docs(git): add branching and commit rules`

> 팩트 체크: Conventional Commits의 대표 형식은 `type(scope)?: subject` 형태로 널리 쓰임.
> 
> 
> 팩트 체크: `feat`, `fix`는 가장 기본 타입이고, 나머지는 선택적으로 확장해 사용함.
> 

### 3-2. type 목록(권장)

- `feat` : 기능 추가
- `fix` : 버그 수정
- `docs` : 문서만 변경
- `style` : 포맷/세미콜론/공백 등(로직 변경 없음)
- `refactor` : 리팩토링(동작 동일)
- `perf` : 성능 개선
- `test` : 테스트 추가/수정
- `build` : 빌드 시스템/의존성
- `ci` : CI 설정 변경
- `chore` : 기타 잡일(설정, 스크립트, 정리)
- `revert` : 되돌리기

### 3-3. 이슈 연결(권장 방식)

커밋 본문(footer) 또는 PR 설명에 이슈를 연결:

- `Refs: #123`
- `Closes #123` (머지 시 자동으로 이슈 닫힘)

커밋 예시(본문 포함):

- 제목: `fix(ui): prevent button spam`
- 본문:
    - `Closes #77`

---

## 4) PR 규칙 (dev로만 병합)

### 4-1. PR 대상

- 기본 대상 브랜치: **`dev`**
- `main`으로 바로 PR 금지(릴리즈 때만 dev → main)

### 4-2. PR 제목 컨벤션(추천)

- `[type] 요약 (#이슈번호)`
    
    예: `[fix] spawn nullref 해결 (#87)`
    

또는 Conventional Commits 형태로:

- `fix(spawn): handle null state (#87)`

### 4-3. PR 본문 템플릿(복붙용)

- 작업 요약:
- 변경 사항(핵심 3줄):
- 테스트 방법(재현/검증 절차):
- 스크린샷/영상(가능하면):
- 관련 이슈: `Closes #번호` 또는 `Refs #번호`

### 4-4. 머지 방식(권장)

- 팀이 히스토리 깔끔함을 원하면: **Squash merge**
- 커밋 단위 추적을 원하면: Merge commit 또는 Rebase merge

일관되게 하나로 고정하는 걸 추천.

---

## 5) dev 브랜치에 올리는 기본 흐름(체크리스트)

1. 이슈 생성 → Project `Todo`
2. `dev` 최신화
    - `git switch dev`
    - `git pull`
3. 작업 브랜치 생성
    - `git switch -c feat/123-toolbar-hotkey`
4. 작업/커밋(컨벤션 준수)
    - `feat(toolbar): add hotkey selection`
5. push 후 PR 생성(dev 대상) + 이슈 연결(`Closes #123`)
6. 리뷰/CI 통과
7. dev에 merge
8. 이슈 Done 처리(자동 close되면 확인)

---

## 6) 금지/주의 사항

- `dev`, `main`에 직접 커밋/푸시 금지
- “큰 PR 하나”보다 “작은 PR 여러 개” 선호(리뷰/충돌 감소)
- 포맷팅만 바꾸는 커밋은 `style:`로 분리
- 리팩토링과 기능 추가를 한 PR에 섞지 않기(가능하면)

---

## 7) 예시 모음

- 버그 수정:
    - 브랜치: `fix/87-nullref-in-spawn`
    - 커밋: `fix(spawn): guard null runner`
    - PR: `[fix] 스폰 널가드 (#87)` + `Closes #87`
- 기능 추가:
    - 브랜치: `feat/123-toolbar-hotkey`
    - 커밋: `feat(toolbar): support 1-9 slot select`