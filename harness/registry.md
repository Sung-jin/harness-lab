# Registry — project ↔ context

전역(`global/`)도 아니고, 컨텍스트의 상위 컨텍스트도 아니다.  
**어느 프로젝트가 어느 컨텍스트를 쓰는지**만 적는 연결표다.

- 컨텍스트 이름 = 프로젝트 이름일 필요 없음 (실전에서는 env/회사 단위가 흔함)
- 예시 줄은 학습용으로 이름을 `example`로 맞춰 둔다

## 연결표

| Project | Context (lab 스켈레톤) | Context (private · 작업 시) | 비고 |
|---------|------------------------|-----------------------------|------|
| `projects/example` | `harness/contexts/example` | `harness-private/contexts/example` | 하네스 검증용 한 줄 |

## 규칙

1. 프로젝트 추가·컨텍스트 연결 변경 시 **이 표를 먼저** 갱신한다
2. 프로젝트 `specs/000-overview.md`에도 사용 컨텍스트를 한 줄로 적는다 (상세는 여기)
3. private 쪽 실 매핑 요약은 `harness-private/contexts/registry.md` 를 본다
4. 에이전트 작업 시: 메타 `AGENTS.md` · overview + 이 registry로 context 경로를 고른 뒤 `@` 한다
5. 복붙 프롬프트: 메타 `docs/HOW-TO-WORK.md` 의 「프로젝트 작업」 절
