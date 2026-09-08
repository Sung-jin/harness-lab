# Agent Harness — harness-lab

이 repo는 **공개용** 하네스 레이어다.

## 두 repo 역할

| | harness-lab | harness-private |
|--|-------------|-----------------|
| 공개 | public | **private** |
| 내용 | global, workflows, example, toy, docs | 환경 컨텍스트, infra, secrets |
| 민감정보 | 금지 | 가능 (`secrets/` 는 gitignore) |

lab은 재사용 가능한 뼈대, private은 실제 구성·참조용 베이스다. 루트 workspace에서 형제로 두고 함께 연다.

## 작업 규칙

1. 스펙 없이 큰 변경 금지 — `projects/*/specs/` 먼저
2. 실 IP·환경명·시크릿은 **lab에 쓰지 말 것** → private으로
3. 리뷰: `harness/global/review-checklist.md`
4. private 내용을 lab에 옮길 때는 placeholder로 치환

## 워크플로 (현재: 수동)

1. Spec → 2. Code (Cursor) → 3. Review

자동 핑퐁은 `harness/workflows/` 정의 후 서버에서 실행 예정.
