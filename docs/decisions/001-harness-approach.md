# ADR-001: Agent Harness 접근

## 상태

Accepted

## 맥락

- 로컬 LLM 자가학습은 목표가 아니다
- 코딩 실행은 Cursor/API, 규칙·컨텍스트는 git으로 관리한다
- 회사·환경이 바뀌어도 같은 방식으로 재사용해야 한다

## 결정

1. 하네스 = git에 두는 작업 환경 (rules, contexts, workflows, specs)
2. AI 실행은 Cursor/API. 서버는 허브·runner
3. 공개 가능한 레이어와 실제 구성 레이어는 repo를 나눈다 (ADR-002)
4. 현재 워크플로는 수동 spec → code → review. 자동 핑퐁은 장기 목표
