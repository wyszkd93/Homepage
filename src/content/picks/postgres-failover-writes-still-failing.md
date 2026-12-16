---
title: "리더는 바뀌었는데 쓰기는 왜 계속 실패할까 — 페일오버 뒤 read-only 함정"
url: "https://postgr.es/p/9HH"
kind: blog
topic: db
date: 2026-12-16
tags: [PostgreSQL, 고가용성, Patroni, 커넥션풀]
comment: "'장애 조치는 됐는데 앱은 계속 죽는' 그 악몽을, DB가 아니라 앞단 라우팅 문제로 또렷하게 짚어 줘요. 페일오버를 '승격'이 아니라 '트래픽 전환'까지로 봐야 한다는 교훈이 큽니다."
original: "This is the single most common post-failover outage in self-hosted Postgres."
card:
  site: Planet PostgreSQL
---

한 줄로 말하면 "**승격은 깔끔하게 끝났는데도 앱은 계속 '읽기 전용이라 INSERT 못 한다'며 터지는** 페일오버 뒤 가장 흔한 사고를 파헤친 글"이에요. patronictl로 보면 새 리더가 복제 지연 0으로 멀쩡히 서 있는데, 주문 API는 전부 500에 `cannot execute INSERT in a read-only transaction(25006)`을 쏟아내요. 원인은 DB가 아니라 그 앞단(HAProxy나 PgBouncer)이 아직 옛 프라이머리로 연결을 보내고 있다는 데 있어요.

DBA 눈으로 보면 이렇게 와닿아요.
- **승격 완료가 곧 트래픽 전환 완료는 아님**: Patroni가 리더를 바꿔도 로드밸런서와 커넥션 풀이 라우팅을 갱신해야 쓰기가 새 리더로 가요. 둘 사이의 시차가 곧 장애 시간이에요
- **끊어 줘야 할 묵은 연결**: PgBouncer가 쥐고 있던 옛 프라이머리 연결이 살아 있으면 계속 그리로 가니, 승격 때 그 연결을 끊어 재접속하게 만드는 설정이 필요해요
- **헬스체크를 쓰기 기준으로**: 로드밸런서 헬스체크가 '살아 있나'가 아니라 '쓰기 가능한 프라이머리인가'(읽기 전용 여부)를 보도록 맞춰, 전환을 자동으로 따라가게 해요

써 보기 전에 알아둘 것도 있어요. 자체 호스팅 PostgreSQL에 Patroni와 HAProxy, PgBouncer를 얹은 구성을 전제로 해요. 구체적인 설정은 버전과 토폴로지에 따라 다르니, 페일오버를 일부러 일으키는 훈련으로 전환 시간과 묵은 연결 처리를 실제로 재 보는 게 좋아요. 운영 사례를 정리한 블로그 글이에요.
