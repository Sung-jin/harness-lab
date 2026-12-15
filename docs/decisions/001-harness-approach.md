# ADR-001: Agent Harness 접근

## 상태

Accepted

## 맥락

- 로컬 LLM 자가학습은 목표가 아니다
- 규칙·컨텍스트·워크플로는 git의 Markdown으로 관리한다
- 회사·환경이 바뀌어도, 쓰는 AI 툴이 바뀌어도 같은 방식으로 재사용해야 한다

## 결정

1. 하네스 = git에 두는 작업 환경 (규칙, contexts, workflows, specs) — **툴 중립 MD가 본체**
2. AI 실행기는 교체 가능하며 같은 작업 문서를 읽는다 (ADR-003)
3. 공개 레이어와 실제 구성 레이어는 repo를 나눈다 (ADR-002)
4. 현재 워크플로는 수동 spec → code → review. 자동 핑퐁은 장기 목표
