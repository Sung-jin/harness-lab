# ADR-002: Workspace — lab / private 분리

## 상태

Accepted

## 결정

루트 workspace 아래에 역할이 다른 두 repo를 형제로 둔다.

```text
<workspace>/
  harness.code-workspace   ← 에디터 편의 (선택)
  harness-lab/             → public
  harness-private/         → private
```

- **lab** — 템플릿, example context, toy, 학습 docs. 다른 환경에 옮겨도 그대로 쓸 수 있는 내용만
- **private** — 실제 환경 컨텍스트, infra, secrets. 구성·참조의 베이스

루트 자체는 git이 아니다. 공개 범위가 다른 히스토리를 한 repo에 섞지 않기 위함이다.

## 툴·에디터

- 공통 규칙·맥락은 각 repo의 `AGENTS.md` 와 `harness/` (또는 `contexts/`) MD
- 툴별 설정(`.cursor/` 등)은 어댑터 — ADR-003
- `*.code-workspace` 는 multi-root 에디터용 편의 파일일 뿐
