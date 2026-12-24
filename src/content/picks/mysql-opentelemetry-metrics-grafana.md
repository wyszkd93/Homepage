---
title: "MySQL이 스스로 지표를 내보낸다 — 26.10의 OpenTelemetry 지원"
url: "https://blogs.oracle.com/mysql/all-is-calm-until-the-queries-start-mysql-opentelemetry-meets-grafana"
kind: blog
topic: db
date: 2026-12-25
tags: [MySQL, OpenTelemetry, 모니터링, Grafana]
comment: "\"느리다\"를 숫자로 보기 시작하면 튜닝의 질이 달라져요. 벤더 독자 포맷이 아니라 OTel 표준을 택한 점이, 이미 OTel을 쓰는 팀엔 특히 반가워요."
original: "MySQL 26.10 includes OpenTelemetry support that lets the server push its own metrics to a compatible backend."
card:
  site: MySQL
---

한 줄로 말하면 "**MySQL 서버가 자기 상태 지표를 OpenTelemetry 표준으로 직접 뿜어내, 그라파나 같은 대시보드에서 바로 보게** 해 주는 기능"이에요. 그동안 서버가 얼마나 바쁜지 보려면 상태 변수를 명령으로 긁어 별도 수집기로 넘겨야 했는데, MySQL 26.10의 OpenTelemetry 지원은 서버가 스스로 메트릭을 호환 백엔드로 밀어 보내게 해요.

DBA 눈으로 보면 이렇게 써 볼 수 있어요.
- **수집 파이프라인이 짧아짐**: 익스포터를 따로 붙여 상태 변수를 긁던 구성을 서버의 네이티브 OTel 출력으로 줄여, 모니터링 구성요소가 단순해져요
- **부하 걸 때 바로 관찰**: 무거운 쿼리를 던지고 그 순간 서버 지표가 어떻게 출렁이는지 차트에서 즉시 보며 튜닝 전후를 비교할 수 있어요
- **표준으로 묶기**: OTel은 DB만의 규격이 아니라 앱과 DB, 인프라 지표를 한 수집기와 한 대시보드로 모으는 운영에 들어맞아요

써 보기 전에 알아둘 것도 있어요. MySQL 26.10이 필요하고, 지표를 받을 OTel 수집기와 그라파나 같은 백엔드를 따로 세워야 해요. 어떤 지표가 얼마나 자세히 나오는지와 수집 오버헤드는 환경에서 직접 확인해야 하고, 글은 blogs.oracle.com의 MySQL 팀 공식 포스트예요.
