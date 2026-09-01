# ADR-001: Agent Harness 접근

## 상태

Accepted

## 맥락

- 로컬 LLM 자가학습은 가정 서버로 비현실적
- Cursor 유료 계정으로 코딩, 규칙·컨텍스트는 repo로 관리
- 회사 이직·토이 프로젝트 재사용 필요

## 결정

1. 하네스 = git repo (rules, contexts, workflows, specs)
2. AI 실행은 Cursor/API (서버는 허브)
3. Pi = bastion/인증, 하네스 본체는 AWS Docker → 추후 이식
4. 옛 GitHub repo → `osj-archive` org

## 결과

- 미니 PC는 당장 불필요
- 5단계 자동 핑퐁은 장기 목표, 현재는 수동 워크플로
