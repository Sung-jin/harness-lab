# Specs — layerkit

이미지·영상을 합치거나 인코딩하는 구성을 **라이브러리처럼** 제공하는 프로젝트.

지금은 방향·제약만 적는다. 구현은 합의 후에 한다.

## 파일

- `000-overview.md` — 목표, 범위, 합의/미결
- `001-delivery-model.md` — 최종 두 덩어리 (Docker 묶음 + 인터페이스 라이브러리)
- `002-ffmpeg-runtime.md` — 지금 ffmpeg 초안 vs 최종 묶음
- `003-compose-model.md` — 공간·시간 클립. sound만 오디오. mp4/jpeg
- `004-job-api.md` — encoding id, FIFO, 선택 콜백
- `005-language.md` — Go 서버 + TypeScript 클라이언트

## 규칙

- 대화에서 합의한 것만 반영한다. 미결은 미결로 남긴다
- 언어·프레임워크는 배포 형태가 정해진 뒤에 고른다
- registry·private context 등록은 아직 없음 (관리 채팅)
