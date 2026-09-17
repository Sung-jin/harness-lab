# Agent Harness — harness-lab

이 repo는 **공개용** 하네스 레이어다.  
이 파일과 `harness/` · `projects/*/specs/` 가 **툴 중립 소스 오브 트루스**다. `.cursor/` 등 툴 설정은 어댑터일 뿐이다.

**워크스페이스로 열린 경우** 전체 진입은 메타 루트 `AGENTS.md` → `docs/HOW-TO-WORK.md` → `harness/registry.md` 순.

## 두 repo 역할

| | harness-lab | harness-private |
|--|-------------|-----------------|
| 공개 | public | **private** |
| 내용 | global, workflows, example, docs, registry | 환경 컨텍스트, infra, secrets, contexts/registry |
| 민감정보 | 금지 | 가능 (`secrets/` 는 gitignore) |

lab은 재사용 가능한 뼈대, private은 실제 구성·참조용 베이스다.  
상위 private 메타 repo에서 서브모듈로 묶이거나, sibling으로 함께 연다.

## 작업 규칙

1. 스펙 없이 큰 변경 금지 — `projects/*/specs/` 먼저
2. 실 IP·환경명·시크릿은 **lab에 쓰지 말 것** → private으로
3. 리뷰: `harness/global/review-checklist.md` · 성향: `harness/global/working-principles.md`
4. private 내용을 lab에 옮길 때는 placeholder로 치환
5. 공통 규칙을 툴 설정에만 두지 말 것 — 여기(MD)에 쓰고 어댑터는 얇게 유지
6. 프로젝트·컨텍스트 연결은 `harness/registry.md` (이름은 1:1 강제 아님)
7. 제품 코딩 채팅에서는 하네스 구조·registry를 바꾸지 말 것 (메타 HOW-TO-WORK)
8. 합의된 방식·예외 변경은 요청 시 global / context / specs 에 반영

## 워크플로

- 현재: 수동 Spec → Code → Review (**실행은 Cursor 우선**)
- 목표: 동일 워크플로에 다른 AI 실행기(Codex 등)를 어댑터로 붙일 수 있게
- 정의: `harness/workflows/` · 원칙: `docs/decisions/003-tool-agnostic-adapters.md`
- 운영·프롬프트: 메타 `docs/HOW-TO-WORK.md`
