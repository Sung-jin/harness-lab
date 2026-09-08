# Architecture

## Workspace layout

```text
<workspace>/
  harness.code-workspace   ← 에디터 편의 (있으면 사용)
  harness-lab/             ← public: 재사용 가능한 하네스
  harness-private/         ← private: 실제 구성·참조용 베이스
```

루트는 git이 아니다. lab은 공개용 하네스, private은 실제 구성·참조용 베이스다.

## 관심사 분리

```text
[공통 하네스 — 소스 오브 트루스]
  AGENTS.md
  harness/global/
  harness/contexts/
  harness/workflows/
  projects/*/specs/

[툴 어댑터 — 환경·툴마다]
  .cursor/rules/     ← 현재 (Cursor)
  (예) Codex / 기타 에이전트 설정

[실행기]
  지금은 Cursor 쪽. 목표: 동일 워크플로에 다른 AI 실행기를 붙일 수 있음
```

공통 내용은 Markdown으로만 관리한다. 툴 설정은 그 위에 얹는 인터페이스/어댑터다.

## Harness layers

1. **Global** — `harness/global/` (lab)
2. **Context** — 예시는 lab, 실제 환경은 `harness-private/contexts/`
3. **Project** — `projects/<name>/specs/` + `repo/`
4. **Workflow** — `harness/workflows/` (실행기는 교체 가능)
5. **Tool adapter** — `.cursor/` 등 (툴이 공통 MD를 읽게 연결)

## Runtime (목표)

```text
[AI 툴 / 어댑터] ──▶ [서버 또는 로컬: harness + project repos]
         ▲
[bastion] ──VPN──┘   (선택)
```

지금은 Cursor 위주로 같은 레이아웃을 검증한다. Infra 템플릿·실 설정은 `harness-private/infra/`.
