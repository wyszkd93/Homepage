---
title: "VACUUM FULL의 점검창은 이제 안녕 — PostgreSQL 19 REPACK CONCURRENTLY"
url: "https://postgr.es/p/9HY"
kind: blog
topic: db
date: 2026-12-17
tags: [PostgreSQL, PG19, 블로트, 운영]
comment: "새벽에 'VACUUM FULL 돌릴까 점검창 잡을까'를 고민해 본 DBA라면 반가운 기능이에요. pg_repack을 버전마다 맞춰 깔던 일을 코어가 대신해 준다는 점이 특히 좋습니다."
original: "PostgreSQL 19 brings table repacking into core, with a concurrent, non-blocking REPACK command."
card:
  site: Planet PostgreSQL
---

한 줄로 말하면 "부푼 테이블을 되돌리려고 **서비스를 통째로 잠그던 VACUUM FULL 대신, 쓰기를 막지 않고 다시 짜는** PostgreSQL 19의 새 명령"이에요. 그동안은 VACUUM FULL이 작업 내내 ACCESS EXCLUSIVE 락을 잡아 큰 테이블이면 몇 분씩 앱이 멈췄고, 그래서 점검창을 잡거나 pg_repack 확장을 깔아야 했죠. PG19는 이 기능을 코어에 들여오면서 쓰기를 막지 않는 동시 모드를 함께 줬고, VACUUM FULL과 CLUSTER를 REPACK 한 명령으로 합쳤어요.

DBA 눈으로 보면 이렇게 와닿아요.
- **점검창 없이 블로트 제거**: 대량 삭제 뒤 부푼 테이블을 쓰기를 막지 않고 되돌릴 수 있어, 야간 점검을 잡지 않고도 디스크를 회수해요
- **확장 의존을 덜기**: pg_repack 같은 외부 확장을 버전마다 맞춰 깔던 수고 없이, 코어 명령으로 같은 일을 해요
- **두 명령이 하나로**: VACUUM FULL(정리)과 CLUSTER(정렬)를 REPACK으로 합쳐, 정렬을 적용할지만 옵션으로 고르면 돼요

써 보기 전에 알아둘 것도 있어요. PostgreSQL 19 전용이고, 글쓴이도 릴리스 노트 설명이 아니라 실제 부푼 테이블로 돌려 본 결과를 적었어요. 동시 모드라도 테이블을 새로 쓰는 작업이라 추가 디스크와 I/O가 들고 교체 시점의 짧은 락은 남으니, 큰 테이블은 영향과 소요를 미리 재 보세요. 기존 VACUUM FULL과 CLUSTER는 사라지지 않아요.
