---
title: "느린 MySQL, 손대기 전에 '시간이 어디서 새는지'부터 — 장애 진단 가이드"
url: "https://ushastry.blogspot.com/2026/12/investigating-mysql-performance-issues.html"
kind: blog
topic: db
date: 2027-01-02
tags: [MySQL, 성능진단, InnoDB, RDS]
comment: "\"느리다\"는 신고에 반사적으로 인덱스부터 추가하던 습관을 돌아보게 해요. 어디서 시간이 새는지 먼저 보라는 원칙이 진단의 절반이에요."
original: "An incident-first approach to diagnosing query latency, concurrency bottlenecks, storage pressure, and infrastructure-related performance issues."
card:
  site: Umesh Shastry
---

한 줄로 말하면 "**'DB가 느리다'는 신고에 설정부터 바꾸지 말고, 시간이 CPU와 락, 스토리지 중 어디서 새는지부터 짚자는** 사고 우선(incident-first) MySQL 진단 가이드"예요. 증상은 비슷해도 원인은 제각각이라며 네 범주로 나눠요. CPU와 쿼리 실행(나쁜 실행계획, 과도한 행 검사, 인덱스 부재, 암시적 형변환), 동시성과 직렬화(메타데이터 락, InnoDB 행 락, 긴 트랜잭션), 메모리와 스토리지(버퍼풀 미스, 임시 테이블 스필, redo 로그 압박, 스토리지 지연), 그리고 RDS나 Aurora 같은 인프라 특성이에요.

DBA 눈으로 보면 이렇게 와닿아요.
- **증상과 원인은 다르다**: 높은 CPU, 세션 증가, 락 경합, 스토리지 지연이 똑같은 '느림'으로 보여도 진단은 완전히 달라서, 지배적 병목부터 특정해야 해요
- **성급한 조치가 위험**: 원인을 모른 채 파라미터를 바꾸거나 인덱스를 더하거나 재시작하면 문제는 그대로인 채 리스크만 커져요. 바꾸기 전에 측정이 먼저예요
- **클라우드 특성까지**: RDS와 Aurora의 플랫폼 지표(스토리지 지연 등)를 함께 봐야 해서, 매니지드 DB를 쓰는 팀에 바로 맞아요

써 보기 전에 알아둘 것도 있어요. Umesh Shastry의 실무 가이드 글로 특정 도구 설치보다 진단 순서와 관점을 다뤄요. 버전과 RDS·Aurora 여부에 따라 볼 지표와 접근이 달라지니, 내 인스턴스의 관측 수단(퍼포먼스 스키마, CloudWatch 등)에 맞춰 적용해야 해요.
