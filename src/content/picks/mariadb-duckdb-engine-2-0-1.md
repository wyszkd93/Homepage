---
title: "MariaDB 안에서 컬럼나 분석을 — DuckDB 스토리지 엔진 2.0.1"
url: "https://mariadb.org/mariadb-duckdb-2-0-1-safer-sql-execution-and-easier-data-loading/"
kind: blog
topic: db
date: 2026-12-20
tags: [MariaDB, DuckDB, 분석, HTAP]
comment: "트랜잭션 DB 옆에 분석 창고를 따로 세우지 않고 MariaDB 하나로 OLTP와 OLAP를 섞는다는 접근이 반가워요. Parquet를 바로 읽어 InnoDB로 옮기는 흐름도 데이터 적재에 쓸모 있습니다."
original: "The DuckDB storage engine adds persistent columnar tables and vectorized analytics to MariaDB."
card:
  site: MariaDB Foundation
---

한 줄로 말하면 "트랜잭션용 MariaDB 옆에 **분석용 컬럼나 테이블(DuckDB)을 같은 DB 안에** 두고 둘을 조인까지 하게 해 주는 스토리지 엔진"이에요. ENGINE=DuckDB 테이블은 영속 컬럼나 저장과 벡터화 분석을 제공하고, 보통의 MariaDB 커넥션으로 접근해 InnoDB 테이블과 조인돼요. 2.0.1은 내장 DuckDB 라이브러리를 올리고 SQL 안전성과 호환성, 파일 적재를 손봤어요.

DBA 눈으로 보면 이렇게 써 볼 수 있어요.
- **분석을 위해 창고를 따로 안 두고**: 집계나 리포트성 쿼리를 컬럼나 엔진에 맡기고 결과를 InnoDB와 조인해, 별도 OLAP 시스템으로 ETL하지 않고도 한 DB에서 풀어요
- **파일을 바로 적재**: Parquet과 CSV, JSON을 DuckDB 테이블로 읽어들인 뒤 INSERT … SELECT로 InnoDB에 옮길 수 있어, 데이터 로딩 파이프라인이 단순해져요
- **주입을 막는 파서 손질**: 텍스트 재작성 대신 MariaDB 전용 PEG 파서로 AST를 넘겨, 서로 다른 파서 해석이 만드는 SQL 주입 여지를 줄였어요(모호하면 푸시다운을 포기)

써 보기 전에 알아둘 것도 있어요. 서버 트리 밖(Foundry)에서 빌드하는 플러그인이라 내 MariaDB 서버 빌드에 맞는 패키지를 깔아야 해요. 완전한 SQL 모드 호환은 아니고 TIMESTAMP 업그레이드 주의와 복제 제한이 있으니, 문서를 확인하고 분석 워크로드부터 조심스레 얹어 보세요. MariaDB 재단 글이에요.
