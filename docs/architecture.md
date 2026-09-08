# Architecture

## Workspace layout

```text
<workspace>/
  harness.code-workspace
  harness-lab/       ← 이 repo (public)
  harness-private/   ← private repo
```

루트는 git이 아니다. lab은 공개용 하네스, private은 실제 구성·참조용 베이스다.

## Harness layers

1. **Global** — `harness/global/` (lab)
2. **Context** — 예시는 lab, 실제 환경은 `harness-private/contexts/`
3. **Project** — `projects/<name>/specs/` + `repo/`
4. **Workflow** — `harness/workflows/spec-code-review.yaml`

## Runtime (목표)

```text
[Cursor] ──SSH/Remote──▶ [서버: harness + project repos]
                              ▲
[bastion] ──VPN───────────────┘
```

Infra 템플릿·실 설정: `harness-private/infra/`
