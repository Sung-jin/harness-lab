# ADR-002: Workspace — 메타 repo + lab / private 서브모듈

## 상태

Accepted

## 결정

상위 **private 메타 repo** 아래에 역할이 다른 두 repo를 **서브모듈**로 둔다.

```text
harness/                 ← private (메타)
  harness.code-workspace
  README.md
  harness-lab/           ← submodule, public
  harness-private/       ← submodule, private
```

- **메타** — workspace·클론 진입점. 권한 있는 사용자만 (private)
- **lab** — 템플릿, example, toy, 학습 docs
- **private** — 실제 환경 컨텍스트, infra, secrets

배포·운영만 필요하면 메타 없이 `harness-private` 만 clone 한다.

## 대안과 선택 이유

- sibling만 두고 상위는 git 없음 → README/workspace 버전 관리가 안 됨
- 메타를 public으로 두면 private 서브모듈 URL이 `.gitmodules`에 노출됨
- 따라서 메타는 private (형태 A)

## 툴·에디터

- 공통 규칙·맥락은 각 서브모듈의 `AGENTS.md` 와 harness/contexts MD
- 툴별 설정(`.cursor/` 등)은 어댑터 — ADR-003
- `*.code-workspace` 는 multi-root 에디터용 편의 파일
