# 하네스 아키텍처

메타 저장소는 공개 `harness-lab`과 비공개 `harness-private`를 서브모듈로 연결합니다. lab은 공통 규칙, 공개 예시, 프로젝트 스펙을 담습니다. private은 실제 환경의 컨텍스트와 운영 구성을 담습니다.

1. 각 저장소의 `AGENTS.md`에서 작업 지침을 읽습니다.
2. `harness/registry.md`에서 프로젝트와 컨텍스트를 연결합니다. 프로젝트와 컨텍스트의 이름은 다를 수 있습니다.
3. `projects/<name>/specs/`에서 제품 요구사항을 읽습니다. 제품 저장소는 메타의 `projects/<name>/`에 체크아웃하거나 별도 위치에서 사용할 수 있습니다.
4. `harness/workflows/`에 기술한 순서에 따라 스펙·구현·리뷰를 진행합니다.

도구별 설정은 공통 문서의 진입점을 안내합니다. [ADR-003](decisions/003-tool-agnostic-adapters.md)
