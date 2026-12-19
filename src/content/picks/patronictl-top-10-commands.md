---
title: "Patroni 운영은 결국 이 10개 명령으로 — patronictl 필수 명령"
url: "https://www.percona.com/blog/the-top-10-patronictl-commands-every-postgresql-dba-should-know/"
kind: blog
topic: db
date: 2026-12-19
tags: [PostgreSQL, Patroni, 고가용성, 운영]
comment: "페일오버가 났을 때 당황하지 않으려면 평소에 patronictl이 손에 붙어 있어야 하는데, 매일 쓰는 열 개로 추려 줘서 체크리스트로 삼기 좋아요. 지난번 페일오버 픽들과 묶어 두면 HA 운영 감이 잡힙니다."
original: "Patroni's day-to-day operation happens through patronictl, its command-line client with 19 subcommands."
card:
  site: Percona
---

한 줄로 말하면 "고가용성 PostgreSQL을 돌리는 Patroni를, **매일 실제로 쓰는 열 개 명령으로 추려** 손에 쥐여 주는 글"이에요. Patroni는 각 PostgreSQL 옆에서 클러스터 상태를 etcd나 Consul 같은 저장소에 두고 리더 선출과 장애 조치, 복제본 관리를 대신해 주는데, 실제 조작은 patronictl로 해요. 19개 서브커맨드 중 매일 쓰는 것과 거의 안 쓰는 것을 가려, '무엇을 하려는가'별로 꼭 필요한 열 개를 정리했어요.

DBA 눈으로 보면 이렇게 와닿아요.
- **작업 전후의 list**: 역할과 상태, 복제 지연을 보는 list는 어떤 변경이든 전후로 찍어 두는 기본기예요
- **계획된 전환은 switchover**: 장애가 아니라 점검이나 패치로 리더를 옮길 때는 failover가 아니라 switchover로 통제된 전환을 해요
- **멈춤 없는 유지보수**: 재시작이나 설정 변경 때 원치 않는 자동 장애 조치를 막는 pause(유지보수 모드)와 edit-config를 익혀 두면 사고를 줄여요

써 보기 전에 알아둘 것도 있어요. Patroni로 자체 호스팅하는 PostgreSQL 고가용성 구성을 전제로 해요. 명령 하나하나가 클러스터 상태를 바꾸니(특히 failover, switchover, reinit) 운영에 쓰기 전에 훈련용 클러스터에서 손에 익히고, DCS(etcd 등)의 상태와 함께 이해하는 게 안전해요. Percona 블로그의 실무 정리 글이에요.
