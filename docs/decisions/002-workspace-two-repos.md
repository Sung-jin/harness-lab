# ADR-002: Workspace — lab / private 분리

## 상태

Accepted

## 결정

```text
~/Documents/individual/harness/
  harness.code-workspace
  harness-lab/       → GitHub public
  harness-private/   → GitHub private
```

- `individual/` = 회사/개인 최상위 구분 (git 없음)
- lab = 템플릿, example context, toy, 학습 docs
- private = company contexts, infra, secrets (gitignore)

## Cursor

- `harness.code-workspace` 로 두 repo 동시 오픈
- 에이전트 규칙: lab → `harness-lab.mdc`, private → `harness-private.mdc`

## Archive

- 옛 개인 repo → `osj-archive` org로 transfer
