# example — Overview

하네스 워크플로(spec → code → review)를 검증하는 최소 예시 프로젝트.

## Context

| | 경로 |
|--|------|
| 작업 시 (권장) | `harness-private/contexts/example/` |
| 공개 스켈레톤 | `harness/contexts/example/` |
| 연결표 | `harness/registry.md` |

## 목표

Widget health/단건 조회 API 한 줄로 하네스 루프를 한 바퀴 돌린다.

## 범위

- In scope: 단일 health(또는 ping) 엔드포인트, 스펙·리뷰 체크리스트 적용
- Out of scope: 인증, 본격 DB, 배포 자동화

## 제약

- private example context의 domain/constraints를 우선한다
- lab 스켈레톤은 공개 설명·placeholder용
