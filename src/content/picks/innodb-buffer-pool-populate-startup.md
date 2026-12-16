---
title: "128GB 버퍼 풀 기동이 72초에서 4초로 — Percona Server 8.4.11 startup 튜닝"
url: "https://www.percona.com/blog/innodb-buffer-pool-populate/"
kind: blog
topic: db
date: 2026-12-16
tags: [MySQL, InnoDB, 버퍼풀, 기동]
comment: "메모리를 넉넉히 준 서버일수록 기동이 느려지는 역설을 두 설정으로 푸는데, 빠른 기동이 NUMA 지역성과 맞바꾸는 거래라는 점을 솔직히 밝혀 좋아요."
original: "Percona Server for MySQL 8.4.11 adds two settings that can cut the start time of a server with a big buffer pool from more than a minute to a few seconds."
card:
  site: Percona
---

한 줄로 말하면 "큰 버퍼 풀을 쓰는 서버가 **기동할 때 메모리를 미리 다 만져 보느라 느리던 걸** 확 줄이는 두 설정 이야기"예요. Percona Server 8.4.11에서 128GB 버퍼 풀 서버가 기본값으로는 기동에 72.4초 걸렸는데, `innodb_buffer_pool_populate=OFF`와 `innodb_buffer_pool_lazy_latch_init=ON`을 주면 3.8~4.4초로 떨어졌어요. 왜 느렸고, 두 설정이 무엇을 바꾸며, 그 대가로 무엇을 포기하는지 짚어요.

DBA 눈으로 보면 이렇게 와닿아요.
- **재기동 시간 단축**: 장애 복구나 패치 뒤 재기동이 잦은 큰 메모리 서버에서, 기동을 분 단위에서 초 단위로 줄여 다운타임을 아껴요
- **공짜가 아닌 트레이드오프**: 빠른 기동의 대가로 메모리를 읽는 대로 조금씩 할당해, 어느 조각이 어느 NUMA 노드에 앉을지가 나중에 정해져요. 2소켓 같은 NUMA 서버에서는 지역성이 흔들릴 수 있어요
- **기동과 정상 부하를 나눠 보기**: 기동만 빨라지는 거라, 워밍업이 끝난 뒤의 처리량과 지연은 따로 재서 NUMA 영향이 있는지 확인해요

써 보기 전에 알아둘 것도 있어요. Percona Server for MySQL 8.4.11 전용 설정이에요. 멀티스레드 할당만으로는 기본 기동이 빨라지지 않았다는(8.4.10과 비슷) 점도 글이 짚으니, 두 설정을 함께 이해하고 내 하드웨어, 특히 NUMA 구성에서 재 보세요. Percona 블로그 글이에요.
