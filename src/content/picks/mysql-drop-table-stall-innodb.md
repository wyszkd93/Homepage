---
title: "큰 테이블 DROP 한 번에 MySQL이 멈추는 이유 — 버퍼 풀과 DROP TABLE"
url: "https://songlibing.github.io/posts/mysql-drop-table-optimization-en/"
kind: blog
topic: db
date: 2026-12-11
tags: [MySQL, InnoDB, 버퍼풀, 운영]
comment: "'메모리 넉넉한 서버가 오히려 DROP에 더 오래 멈춘다'는 대목이 직관과 반대라 기억에 남아요. 큰 테이블 정리를 아무 때나 하면 안 되는 이유를 버퍼 풀 수준에서 또렷하게 짚어 줘요."
original: "Explains why DROP and TRUNCATE TABLE stall busy InnoDB servers: buffer pool LRU and flush-list scans, adaptive hash index cleanup and file deletion."
card:
  site: Libing Song
---

한 줄로 말하면 "**테이블 하나 지웠을 뿐인데 서버 전체가 숨을 멈추는** 이유를 버퍼 풀 안에서 들여다보는 글"이에요. 바쁜 InnoDB에서 DROP이나 TRUNCATE TABLE을 하면 그 테이블이 버퍼 풀에 올려 둔 페이지를 모두 찾아 비워야 해요. 이때 버퍼 풀의 LRU와 플러시 리스트를 buf_pool 뮤텍스를 쥔 채 훑고, 적응형 해시 인덱스를 정리하고, 파일을 지우는 동안 다른 쿼리가 함께 멈춰요. 버퍼 풀이 클수록 멈춤이 길어진다는 걸 지표로 보여주고, AliSQL의 개선(공간 ID로 페이지 목록을 쪼개 해당 테이블만 훑기, 파일 삭제를 비동기로)을 소개해요.

DBA 눈으로 보면 이렇게 와닿아요.
- **큰 테이블 삭제는 작업 창에**: 운영 중 큰 테이블을 지우면 버퍼 풀 스캔 동안 인스턴스 전체가 느려질 수 있으니, 트래픽이 적은 시간에 하거나 영향 범위를 미리 가늠해요
- **버퍼 풀이 클수록 더 위험**: 메모리를 넉넉히 준 서버일수록 훑을 페이지가 많아 멈춤이 길어져요. "메모리 많으니 괜찮겠지"가 거꾸로 작동하는 지점이에요
- **지표로 미리 포착**: 빈 페이지 대기(bp_wait_free)나 플러시 지연 같은 버퍼 풀 지표가 튀면, 삭제성 작업이 스캔을 일으키는 중인지 의심할 수 있어요

써 보기 전에 알아둘 것도 있어요. InnoDB 내부 동작과 AliSQL(알리바바 MySQL 분기)의 개선을 다룬 글이라, 개선 일부는 표준 MySQL에 없을 수 있어요. 버전별로 DROP과 TRUNCATE의 동작과 완화책(파일별 테이블스페이스, 지연 삭제 등)이 다르니, 내 버전 문서로 확인하고 스테이징에서 영향 시간을 재 보는 게 좋아요. 운영 원리를 뜯어본 블로그 글이라 특정 제품이나 라이선스 이야기는 없어요.
