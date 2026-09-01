# Harness 기획 대화 요약 (2026-09-01)

> Cursor 에이전트 새 세션 시작 시 `@docs/session-notes/2026-09-01-harness-planning-summary.md` 로 참조.
> 민감정보 없음 — public lab repo용.

---

## 1. 목표 (한 줄)

**개인 AI 개발 하네스(agent harness)** — LLM을 서버에서 돌리는 게 아니라, **규칙·워크플로·회사/프로젝트 컨텍스트**를 repo에 두고 Cursor/API로 코딩하며, 어디서든 같은 방식으로 일하게 만드는 것.

- 로컬 LLM 자가학습: **목표 아님** (가정 서버로 비현실적)
- Cursor 유료 계정 + 외부 API: **코딩 실행 엔진**
- 서버/Pi: **허브·bastion·(추후) 워크플로 runner**

---

## 2. Harness vs Orchestration vs Cloud Config

| 용어 | 의미 (이 프로젝트 기준) |
|------|-------------------------|
| **Harness** | LLM 밖의 작업 환경 — rules, contexts, workflows, repo 위치 |
| **Orchestration** | spec → code → review 단계 순서·핑퐁 (자동화는 5단계 목표) |
| **Cloud config** | 비슷한 개념 — 설정을 코드/git으로 관리. 여기서는 **agent context repo**에 가깝음 |

---

## 3. 워크플로 (현재 vs 목표)

### 현재 (1단계 — 수동)

이미 하고 있던 방식과 동일:

1. `specs/` 에 SDD 작성
2. Cursor에 제약·맥락 전달 (`@` 참조)
3. 코드 생성/수정
4. 요청 시 리뷰
5. IntelliJ 등으로 코드 확인·실행 (run은 별도 이슈, WSL/원격)

### 목표 (5단계)

```text
[오케스트레이터] spec → code → review (내부 핑퐁)
       │
       └── code 단계: Cursor CLI/API (서버 또는 Remote에서 파일 변경)
[Cursor] 실제 추론·파일 수정
[IDE]  SSH Remote로 diff 확인
```

- **파일 변경 없이 코딩 완료는 불가** — apply는 Cursor/서버 repo에서
- **결과물(diff, 리포트)만** 오케스트레이터에 쌓는 것은 가능
- 빌드: 하네스 서버에서 **안 함** (무거우면 제외)

---

## 4. 레이어 구조

```text
harness/global/              ← 코딩 스타일, 리뷰 체크리스트 (lab)
harness/workflows/           ← spec-code-review.yaml (lab)
harness/contexts/example/    ← 샘플 (lab)
contexts/<company>/          ← 실 회사 도메인·배포 (private)
projects/<name>/specs/       ← SDD (lab)
projects/<name>/repo/        ← 코드 clone 위치 (lab)
infra/                       ← Pi bastion, AWS compose (private)
```

---

## 5. 인프라 결정

| 항목 | 결정 |
|------|------|
| **Pi 3 (본가)** | bastion + VPN/SSH + (가벼운 API). 문지기 |
| **하네스 본체** | 당장 AWS Docker 또는 나중 이식. **미니 PC 50만+는 보류** |
| **N100/N150** | 토이 서버·허브면 충분. 지금은 **하드웨어 구매 안 함** |
| **5800H 등** | 게임·VM 안 하면 과함. 가격 대비 lab만으론 불필요 |
| **옛 노트북** | 10년+ → **폐기** |
| **네트워크** | 본가 Pi. 방 유선은 단자함 확인 후. Remote SSH / VPN |
| **run(실행 확인)** | WSL/원격 이슈 — 하네스와 **별 scope**, 나중에 해결 |

---

## 6. Git / GitHub

| | |
|--|--|
| **Archive org** | `osj-archive` — 옛 repo transfer 완료 |
| **Workspace** | `~/Documents/individual/harness/harness.code-workspace` |
| **harness-lab** | https://github.com/Sung-jin/harness-lab (PUBLIC) |
| **harness-private** | https://github.com/Sung-jin/harness-private (PRIVATE) |
| **individual/** | 최상위 — git 없음. 회사/개인 구분 + 레거시(gHelper 등) |
| **Git identity** | `~/Documents/individual/` 하위 → `osj4872@gmail.com` (`includeIf`) |

### Cursor 사용

- **workspace 열기** → no repo 아님, lab + private 동시 컨텍스트
- lab: `.cursor/rules/harness-lab.mdc`
- private: `.cursor/rules/harness-private.mdc`
- 채팅 동기화: **로컬 자동 sync 없음** → 이 문서 + ADR + AGENTS.md 로 복구

---

## 7. ADR 목록 (lab)

- `001-harness-approach.md` — harness 접근, Pi/AWS, archive
- `002-workspace-two-repos.md` — lab/private 분리

---

## 8. TODO (다음 작업)

- [ ] Cursor에서 `harness.code-workspace` 열고 새 에이전트 시작 (이 문서 `@` 참조)
- [ ] 본가 방문: Pi 3 상태 확인, OS 재설치 여부
- [ ] `harness-private/contexts/` 에 첫 회사/토이 컨텍스트 추가
- [ ] Pi bastion: WireGuard 또는 Tailscale (`private/infra/pi-bastion/`)
- [ ] AWS harness runner docker-compose (선택)
- [ ] `projects/toy-example` 로 수동 spec→code→review 1회
- [ ] (장기) Cursor CLI 연동, 워크플로 자동 핑퐁

---

## 9. 새 에이전트에게 줄 한 줄 프롬프트

```text
@docs/session-notes/2026-09-01-harness-planning-summary.md @AGENTS.md 를 읽고,
harness-lab(public) + harness-private(private) workspace 기준으로 이어서 작업해줘.
민감정보는 private에만. lab에는 placeholder만.
```

---

## 10. 이 대화에서 명시적으로 하지 않기로 한 것

- 로컬 LLM / fine-tuning / 자가학습
- 미니 PC 즉시 구매 (50만+ 시장)
- Pi 3에 컨테이너 다수 상시 운영
- 빌드 서버 / 무거운 CI
- 게임용 윈도우 멀티부트 (우선순위 낮음)
