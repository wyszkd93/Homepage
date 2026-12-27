---
title: "PostgreSQL 통계 스냅샷을 차트로 — pg_statviz 1.3의 락 대기 분석"
url: "https://github.com/vyruss/pg_statviz"
kind: github
topic: db
date: 2026-12-28
tags: [PostgreSQL, 락대기, 모니터링, 확장]
comment: "무거운 모니터링 스택을 올리기 부담스러운 중소 규모에서, DB 안에 통계를 쌓아 그래프로 보는 접근이 실용적이에요. PG 19의 새 락 통계 뷰를 바로 써먹는 점도 반가워요."
original: "A minimalist extension and utility pair for time series analysis and visualization of PostgreSQL internal statistics."
card:
  owner: vyruss
  name: pg_statviz
  stats: { stars: 116, forks: 7, asOf: "2026-12-28" }
---

한 줄로 말하면 "**PostgreSQL 내부 통계를 주기적으로 찍어 두고 시계열 차트로 보여주는** 가벼운 확장"이에요. 스냅샷을 DB 안에 쌓고 함께 오는 파이썬 유틸이 그걸 시계열 그래프(원하면 AI 보조 리포트까지)로 만들어 주는데, 1.3에서 PostgreSQL 19가 새로 넣은 `pg_stat_lock` 뷰를 활용한 락 대기 분석 모듈이 들어왔어요.

DBA 눈으로 보면 이렇게 써 볼 수 있어요.
- **락 경합을 시간축으로**: 락 종류별 대기 횟수와 총 대기 시간을 스냅샷마다 기록해, 어느 시간대에 무슨 락이 병목인지를 그래프로 짚을 수 있어요
- **deadlock_timeout 넘는 것만**: 그 시간보다 오래 기다린 대기만 집계해, 순간적인 짧은 대기 노이즈를 걸러 진짜 문제를 봐요
- **fast-path 고갈 포착**: 세션의 fast-path 슬롯이 꽉 차 느린 경로로 빠진 횟수를 함께 봐서, 락 테이블 경합이 심해지는 조짐을 미리 읽어요

써 보기 전에 알아둘 것도 있어요. 락 대기 모듈은 PostgreSQL 19의 `pg_stat_lock` 뷰에 기대므로 19가 필요하고, 통계 스냅샷을 DB에 저장하니 보존 주기와 용량을 정해 둬야 해요. 확장 설치와 파이썬 유틸 설정이 각각 필요하고, 가벼운 운영 관측 도구이지 본격 APM을 대체하진 않아요.
