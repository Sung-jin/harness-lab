# Architecture

## Workspace layout

```text
harness/                 ← private 메타 repo
  harness.code-workspace
  harness-lab/           ← submodule (public)
  harness-private/       ← submodule (private)
```

메타는 클론 진입점과 workspace 파일을 관리한다.  
lab은 공개용 하네스, private은 실제 구성·참조용 베이스다.

권한 있는 사용자: `git clone --recurse-submodules <meta-url>`  
운영만: `harness-private` 단독 clone.

## 관심사 분리

```text
[공통 하네스 — 소스 오브 트루스]
  AGENTS.md
  harness/global/ · harness/registry.md
  harness/contexts/ · harness/workflows/
  projects/*/specs/

[툴 어댑터 — 환경·툴마다]
  .cursor/rules/     ← 현재 (Cursor)
  (예) Codex / 기타 에이전트 설정

[실행기]
  지금은 Cursor 쪽. 목표: 동일 워크플로에 다른 AI 실행기를 붙일 수 있음
```

공통 내용은 Markdown으로만 관리한다. 툴 설정은 그 위에 얹는 어댑터다.

## Harness layers

1. **Global** — `harness/global/` (lab) — 성향·스타일·리뷰
2. **Registry** — `harness/registry.md` (lab), `contexts/registry.md` (private) — project↔context 연결
3. **Context** — 스켈레톤은 lab `harness/contexts/`, 실내용은 private `contexts/`
4. **Project** — `projects/<name>/specs/` + `repo/`
5. **Workflow** — `harness/workflows/` (실행기는 교체 가능)
6. **Tool adapter** — `.cursor/` 등

컨텍스트 이름 = 프로젝트 이름일 필요 없다. 연결은 registry에 둔다.

## Runtime (목표)

```text
[AI 툴 / 어댑터] ──▶ [서버 또는 로컬: harness + project repos]
         ▲
[bastion] ──VPN──┘   (선택)
```

지금은 Cursor 위주로 검증한다. Infra: `harness-private/infra/`.
