---
title: "페일오버 뒤에도 논리 복제가 살아남게 — PostgreSQL 페일오버 슬롯"
url: "https://www.percona.com/blog/logical-failover-slots-for-subscriptions-a-postgresql-part1-built-in-features/"
kind: blog
topic: db
date: 2026-12-31
tags: [PostgreSQL, 논리복제, CDC, HA]
comment: "논리 복제는 잘 돌 때는 조용하지만 페일오버 한 번에 통째로 무너지기 쉬운데, 그 구멍을 코어가 메워 준 게 반가워요. CDC를 운영에 깊이 쓸수록 체감이 큰 기능이에요."
original: "Logical replication is everywhere today: subscriptions between PostgreSQL clusters, CDC pipelines (Debezium, Kafka Connect), data distribution to reporting databases."
card:
  site: Percona
---

한 줄로 말하면 "**프라이머리에만 있던 논리 복제 슬롯을 스탠바이로도 복제해 둬서, 장애로 승격이 일어나도 구독자와 CDC가 끊기지 않게** 하는 PostgreSQL의 페일오버 슬롯 기능"이에요. 논리 복제는 클러스터 간 구독부터 Debezium과 Kafka Connect 같은 CDC 파이프라인, 리포팅 DB 배포까지 어디에나 쓰이는데, 정작 그 슬롯은 프라이머리에만 존재해서 페일오버로 스탠바이가 승격되면 슬롯이 사라져 소비자가 끊기거나 데이터를 놓쳐요. PostgreSQL 17의 내장 기능이 슬롯을 스탠바이에 동기화해 그 공백을 메우고, 이 글은 3부작 중 내장 기능을 다루는 1부예요.

DBA 눈으로 보면 이렇게 와닿아요.
- **CDC 파이프라인의 약한 고리**: Debezium이나 Kafka Connect로 변경분을 빼내는 구성에서, HA 페일오버가 나면 슬롯이 사라져 파이프라인이 멈추던 걸 막아요
- **슬롯에 페일오버 속성 부여**: 슬롯을 페일오버 대상으로 지정해 스탠바이로 동기화해 두면, 승격된 새 프라이머리가 같은 슬롯을 이어받아 구독자가 재동기화 없이 계속 받아요
- **재동기화 비용 회피**: 슬롯이 사라지면 리포팅 DB나 구독 클러스터를 처음부터 다시 적재해야 하는데, 대용량에선 그 재동기화가 가장 비싼 작업이라 이 기능의 값어치가 커요

써 보기 전에 알아둘 것도 있어요. 3부작의 1부로 PostgreSQL 내장 기능만 다루고, 2부는 Patroni 4.1.5, 3부는 Patroni 5.0+ 관점으로 이어져요. 페일오버 슬롯은 PostgreSQL 17 이상이 필요하고, 슬롯 동기화와 관련 설정을 정확히 맞춰야 승격 뒤에도 소비자가 매끄럽게 이어져요.
