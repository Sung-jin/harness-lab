# ADR-002: Workspace — lab / private 분리

## 상태

Accepted

## 결정

루트 workspace 아래에 역할이 다른 두 repo를 형제로 둔다.

```text
<workspace>/
  harness.code-workspace
  harness-lab/       → public
  harness-private/   → private
```

- **lab** — 템플릿, example context, toy, 학습 docs. 다른 환경에 옮겨도 그대로 쓸 수 있는 내용만
- **private** — 실제 회사/환경 컨텍스트, infra, secrets. 구성·참조의 베이스

루트 자체는 git이 아니다. 공개 범위가 다른 히스토리를 한 repo에 섞지 않기 위함이다.

## Cursor

- `harness.code-workspace` 로 두 repo를 동시에 연다
- 에이전트 규칙: lab → `harness-lab.mdc`, private → `harness-private.mdc`
