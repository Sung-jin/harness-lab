# harness-lab

공개용 AI 개발 하네스 — 규칙, 워크플로, **예시** 컨텍스트, 토이 프로젝트.

실제 환경 구성·회사 컨텍스트는 sibling repo `harness-private/` 를 본다.

## 구조

| 경로 | 역할 |
|------|------|
| `harness/global/` | 코딩 스타일, 리뷰 기준 |
| `harness/workflows/` | spec → code → review 정의 |
| `harness/contexts/example/` | 샘플 컨텍스트 (실 환경 정보 없음) |
| `projects/` | 토이 + SDD specs |
| `docs/` | 아키텍처, ADR |

## 사용

1. `harness-lab` 과 `harness-private` 을 형제 폴더로 clone한다
2. 상위 `harness.code-workspace` 로 둘을 같이 연다
3. `@harness/global/` `@projects/<name>/specs/` 를 참조한다

이 repo에는 민감정보를 넣지 않는다. private에서 lab으로 옮길 때는 placeholder로 치환한다.
