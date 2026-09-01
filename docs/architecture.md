# Architecture

## Workspace layout

```text
~/Documents/individual/harness/
  harness.code-workspace
  harness-lab/       ← 이 repo (public)
  harness-private/   ← private repo
```

## Harness layers

1. **Global** — `harness/global/` (lab)
2. **Context** — example in lab; real companies in `harness-private/contexts/`
3. **Project** — `projects/<name>/specs/` + `repo/`
4. **Workflow** — `harness/workflows/spec-code-review.yaml`

## Runtime (목표)

```text
[Cursor] ──SSH/Remote──▶ [서버: harness + project repos]
                              ▲
[Pi bastion] ──VPN────────────┘
```

Infra 템플릿·실 설정: `harness-private/infra/`

## Git

- Archive org: `osj-archive`
- Git identity under `~/Documents/individual/`: `osj4872@gmail.com`
