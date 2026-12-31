---
title: "엉뚱한 서버에 들어간 쓰기를 binlog로 되돌린다 — pt-binlog-backfill"
url: "https://www.percona.com/blog/replaying-binlog-changes-with-pt-binlog-backfill/"
kind: blog
topic: db
date: 2027-01-01
tags: [MySQL, binlog, 페일오버, PerconaToolkit]
comment: "\"쓰기가 엉뚱한 데 들어갔다\"는 HA 사고의 뒤처리는 늘 수작업이라 아찔했는데, 그 복구를 도구로 정형화한 게 반가워요. 운영 사고 복구 키트에 하나 넣어 둘 만해요."
original: "pt-binlog-backfill is a new open-source tool in Percona-Lab for the moments when writes end up on the wrong server: a fallback after a switchover, a failed failover, or a replica (a reader) that took direct writes."
card:
  site: Percona
---

한 줄로 말하면 "**페일오버가 틀어져 '엉뚱한 서버'에 들어가 버린 쓰기를, 바이너리 로그에서 찾아 빠진 서버에 테이블 단위로 다시 재생해 메우는** MySQL 도구"예요. Percona-Lab의 새 오픈소스인데, 스위치오버를 되돌린 뒤나 실패한 페일오버, 읽기 전용이어야 할 리플리카에 직접 쓰기가 들어간 상황처럼 쓰기가 잘못된 서버에 남았을 때, binlog에서 그 변경을 찾아 누락된 서버에 재생해 줘요.

DBA 눈으로 보면 이렇게 써 볼 수 있어요.
- **스플릿브레인 사후 수습**: HA 전환이 꼬여 양쪽에 따로 쓰기가 들어간 상황을, 어느 쓰기가 어디에 빠졌는지 binlog로 추려 메우는 데 쓸 수 있어요
- **리더에 샌 쓰기 회수**: 앱 설정 실수로 리플리카에 직접 들어간 쓰기를 프라이머리로 올려 정합성을 맞추는, 흔하지만 손이 많이 가던 작업을 도구화해요
- **테이블 단위 재생**: 전체가 아니라 테이블 단위로 재생하니, 영향 범위를 좁혀 검증하며 적용할 수 있어요

써 보기 전에 알아둘 것도 있어요. Percona-Lab 저장소의 새 도구라 성숙도는 직접 확인이 필요하고, binlog가 필요한 구간을 보존 기간 안에 담고 있어야 복구가 가능해요. 재생은 중복 적용이나 충돌 위험이 있으니 대상과 시점을 정확히 좁히고 사본에서 먼저 검증하는 게 안전해요.
