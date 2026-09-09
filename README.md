# harness-lab

공개용 AI 개발 하네스 — 규칙, 워크플로, **예시** 컨텍스트·프로젝트.

실제 환경 구성은 sibling 서브모듈 `harness-private/` 를 본다.  
둘은 상위 **private 메타 repo** 에서 함께 관리된다.

## 구조

| 경로 | 역할 |
|------|------|
| `AGENTS.md` | 이 repo의 공통 규칙 (툴 중립) |
| `harness/global/` | 코딩 스타일, 리뷰 기준 (전역 성향) |
| `harness/registry.md` | **project ↔ context 연결표** |
| `harness/workflows/` | spec → code → review 정의 |
| `harness/contexts/example/` | 공개 스켈레톤 컨텍스트 |
| `projects/example/` | 예시 프로젝트 (specs) |
| `.cursor/` | Cursor 어댑터 |
| `docs/` | 아키텍처, ADR |

## 예시 한 줄

작업: `@harness-private/contexts/example` + `projects/example/specs`  
공개 설명: `harness/contexts/example`  
연결: `harness/registry.md`

## 사용

1. 메타를 `git clone --recurse-submodules` 하거나 lab·private 를 형제로 둔다
2. `harness/registry.md` 로 context를 고른 뒤 MD를 `@` 한다
3. 툴 어댑터는 지금은 `.cursor/`

이 repo에는 민감정보를 넣지 않는다.
