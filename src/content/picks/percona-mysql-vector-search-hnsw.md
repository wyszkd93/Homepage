---
title: "오픈소스 MySQL에서도 벡터 검색을 — Percona Server의 HNSW 인덱스"
url: "https://www.percona.com/blog/introducing-vector-search-in-percona-server-for-mysql/"
kind: blog
topic: db
date: 2026-12-17
tags: [MySQL, 벡터검색, RAG, HNSW]
comment: "오픈소스 MySQL만으로 벡터 검색을 하려던 사람에게 반가운 소식이에요. 전에 올린 BM25 전문검색과 묶으면 MySQL 하나로 하이브리드 검색을 꾸릴 길이 열려요."
original: "Percona Server for MySQL 9.7.4-4 now supports vector search with distance functions and HNSW indexes."
card:
  site: Percona
---

한 줄로 말하면 "**'비슷한 걸 찾는' 벡터 검색을 별도 벡터 DB 없이 MySQL 안에서** 하게 해 주는 기능"이에요. MySQL 9.0이 VECTOR 타입을 줬지만 정작 필요한 거리 함수와 벡터 인덱스는 오라클의 상용(클라우드 전용 HeatWave, 유료 Enterprise)에만 있었고 무료 커뮤니티 에디션에는 없었어요. Percona Server for MySQL이 그 빈자리를 메워, 9.7.2-2에 오픈소스 거리 함수를, 9.7.4-4에 HNSW 벡터 인덱스를 기술 프리뷰로 넣었어요.

DBA 눈으로 보면 이렇게 써 볼 수 있어요.
- **벡터 DB를 따로 안 두고**: 유사도 검색을 위해 별도 벡터 저장소를 옆에 두던 구성을, 쓰던 MySQL 안에서 풀 수 있어 운영 구성요소가 줄어요
- **인덱스로 전수 스캔 회피**: 인덱스가 없으면 최근접 질의가 WHERE를 통과한 모든 행을 읽어 거리를 계산하는데, HNSW 인덱스로 후보를 좁혀요
- **하이브리드 검색 완성**: 앞서 본 BM25 전문검색과 벡터 검색을 함께 쓰면, RAG에서 LLM에 넘길 문서를 더 잘 고를 수 있어요

써 보기 전에 알아둘 것도 있어요. Percona Server for MySQL 9.7.4-4의 기술 프리뷰라 운영 투입 전에 검증이 필요하고, 커뮤니티 에디션 본가는 아직 이 기능이 없어요(오라클이 커뮤니티 반영을 준비 중이나 미출시). 인덱스 파라미터와 리콜, 메모리의 트레이드오프는 내 데이터로 맞춰 봐야 해요.
