---
title: "MongoDB 복구를 oplog 재생으로 최대 8배 빠르게 — PBM 네이티브 PITR"
url: "https://www.percona.com/blog/mongodb-point-in-time-recovery-native-pitr/"
kind: blog
topic: db
date: 2026-12-29
tags: [MongoDB, PITR, 백업복구, Percona]
comment: "복구 속도는 사고 났을 때 가장 체감되는 지표인데, 재생 단계를 mongod 본체에 맡긴 발상이 영리해요. 아직 실험이라 지켜볼 기능이지만 방향이 반가워요."
original: "Native PITR in Percona Backup for MongoDB speeds up point-in-time recovery: oplog replay was up to 8x faster in tests."
card:
  site: Percona
---

한 줄로 말하면 "**MongoDB를 특정 시점으로 되돌릴 때 oplog를 한 건씩 명령으로 재생하던 걸, mongod 자신의 크래시 복구 경로로 통째로 돌려 최대 8배 빠르게** 하는 Percona Backup for MongoDB(PBM)의 실험 기능"이에요. 지금은 스냅샷을 복원한 뒤 PBM이 oplog 조각을 `applyOps`로 한 건씩 적용하느라 느린데, 네이티브 PITR은 oplog 원본을 노드의 `local.oplog.rs`에 직접 써 넣고 복원 시점을 맞춘 뒤 복구 모드로 mongod를 재시작해, mongod의 기동 복구가 알아서 재생하도록 넘겨요.

DBA 눈으로 보면 이렇게 와닿아요.
- **"컬렉션 잘못 지우기 직전"으로**: 스냅샷은 백업 시점까지뿐이라, 실수 1분 전으로 되돌리려면 oplog 재생이 핵심인데 그 단계가 복구 시간을 좌우해요
- **대형 배포의 복구 창**: 물리 백업이 대용량 복구엔 가장 빠른데 느린 oplog 재생이 뒤에서 발목을 잡던 걸 줄여, 복구 목표 시간(RTO)을 당길 수 있어요
- **검증까지 자동**: 재생이 oplog 끝까지 실제로 돌았는지 PBM이 mongod 로그로 확인해, "복구된 줄 알았는데 덜 됐다"를 줄여요

써 보기 전에 알아둘 것도 있어요. 실험 기능이라 기본으로 꺼져 있고 `--native-pitr` 옵션은 도움말에도 숨겨져 있으며, 비샤딩 레플리카셋에서만 동작하고 운영 투입은 금지라고 명시돼 있어요. PBM 자체는 오픈소스지만 이 경로는 개발 브랜치 수준이라, 최대 8배라는 수치도 테스트 환경 기준이에요.
