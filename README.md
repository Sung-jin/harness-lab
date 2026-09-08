# harness-lab

공개용 AI 개발 하네스 — 규칙, 워크플로, **예시** 컨텍스트, 토이 프로젝트.

실제 환경 구성은 sibling `harness-private/` 를 본다.

## 구조

| 경로 | 역할 |
|------|------|
| `AGENTS.md` | 이 repo의 공통 규칙 (툴 중립) |
| `harness/global/` | 코딩 스타일, 리뷰 기준 |
| `harness/workflows/` | spec → code → review 정의 (실행기는 교체 가능) |
| `harness/contexts/example/` | 샘플 컨텍스트 |
| `projects/` | 토이 + SDD specs |
| `.cursor/` | Cursor 어댑터 (공통 MD를 가리킴) |
| `docs/` | 아키텍처, ADR |

## 사용

1. `harness-lab` 과 `harness-private` 을 형제 폴더로 clone한다
2. 공통 맥락은 `AGENTS.md` · `harness/` · `projects/*/specs/` 를 기준으로 한다
3. 쓰는 툴의 어댑터를 연다 (지금은 `.cursor/`; 상위 `harness.code-workspace` 는 에디터 편의)

목표는 툴 중립 템플릿이다. 지금은 Cursor 우선으로 진행한다.

이 repo에는 민감정보를 넣지 않는다. private에서 lab으로 옮길 때는 placeholder로 치환한다.
