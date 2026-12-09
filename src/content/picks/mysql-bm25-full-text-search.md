---
title: "MySQL 전문검색을 TF-IDF에서 BM25로 — 더 똑똑한 랭킹과 하이브리드 검색"
url: "https://villagesql.com/blog/bm25/"
kind: blog
topic: db
date: 2026-12-09
tags: [MySQL, 전문검색, BM25, 검색랭킹]
comment: "외부 검색엔진을 들이지 않고 MySQL 안에서 검색 랭킹을 BM25로 끌어올린다는 접근이 반가워요. 특히 RAG용 하이브리드 검색을 MySQL만으로 꾸릴 때 쓸모가 커 보여요."
original: "The VillageSQL vsql-textsearch extension adds a BM25 index, the ranking that Lucene and Elasticsearch use, to MySQL."
card:
  site: VillageSQL
---

한 줄로 말하면 "**'많이 나온 단어'보다 '드물어서 변별력 있는 단어'에 점수를 더 주는** 검색 랭킹을 MySQL에 들이는 이야기"예요. MySQL 기본 전문검색은 오래된 TF-IDF로 결과를 매기는데, 대부분의 검색 엔진(루씬이나 엘라스틱서치)은 더 나은 BM25로 옮겨 갔어요. VillageSQL의 vsql-textsearch 확장은 그 BM25 인덱스를 MySQL에 더해, 단어 반복 횟수와 문서 길이에 덜 휘둘리는 랭킹을 제공해요.

DBA 눈으로 보면 이렇게 써 볼 수 있어요.
- **사내 검색 품질 개선**: 기본 전문검색이 긴 문서나 특정 단어를 반복한 문서를 위로 올리던 문제를, 길이와 희소성을 함께 보는 BM25로 완화해요
- **RAG의 '무엇을 읽힐까'**: BM25는 벡터 검색과 짝지은 하이브리드 검색에서 LLM에 넘길 문서를 고르는 데 많이 쓰여, 사내 데이터 검색 파이프라인에 바로 엮을 수 있어요
- **별도 검색엔진 없이**: 엘라스틱서치 같은 외부 검색 시스템을 따로 두지 않고 MySQL 안에서 랭킹을 개선하는 선택지가 돼요

써 보기 전에 알아둘 것도 있어요. VillageSQL이 만든 확장으로 아직 피드백을 받는 단계라, 운영에 넣기 전에 검증이 필요해요. 기본 전문검색을 대체하거나 보완하는 방식과 인덱스 비용, 지원하는 MySQL 버전은 문서로 확인하고, 실제 내 문서로 랭킹 품질을 재 보는 게 좋아요. 도구를 소개하는 VillageSQL 블로그 글이에요.
