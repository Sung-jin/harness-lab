# harness-lab

공개 가능한 AI 개발 하네스 — 규칙, 워크플로, **예시** 컨텍스트, 토이 프로젝트.

> 실제 infra·회사 컨텍스트는 sibling repo `harness-private/` 에 둡니다.

## 구조

| 경로 | 역할 |
|------|------|
| `harness/global/` | 코딩 스타일, 리뷰 기준 |
| `harness/workflows/` | spec → code → review 정의 |
| `harness/contexts/example/` | 샘플 컨텍스트 (실 회사 정보 없음) |
| `projects/` | 토이 + SDD specs |
| `docs/` | 아키텍처, ADR |

## Cursor

- workspace: `../harness.code-workspace` 로 lab + private 동시 오픈
- `@harness/global/` `@projects/<name>/specs/` 참조

## GitHub

- 이 repo → **public** (`Sung-jin/harness-lab`)
- paired: `harness-private` (private, sibling repo)
