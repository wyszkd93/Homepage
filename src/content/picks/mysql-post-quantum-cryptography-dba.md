---
title: "'지금 가로채 저장했다 나중에 푼다'에 대비 — MySQL DBA의 양자내성암호 준비"
url: "https://blogs.oracle.com/mysql/mysql-and-post-quantum-cryptography-what-dbas-should-do-now"
kind: blog
topic: db
date: 2026-12-05
tags: [MySQL, 보안, 암호화, 양자내성암호]
comment: "이번 주 내내 양자암호 뉴스가 쏟아졌는데, DBA 입장에서 '그래서 내 DB는 뭘 하지'를 정리해 줘서 눈이 가요. 당장 교체보다 '오래 사는 비밀'부터 목록화하라는 결이 현실적이에요."
original: "The NSA's December 2 advisory urges National Security Systems owners, operators and vendors to accelerate their transition to post-quantum cryptography (PQC)."
card:
  site: Oracle MySQL Blog
---

한 줄로 말하면 "**오늘 가로채 저장해 둔 암호문을 나중에 양자컴퓨터로 푼다**는 위협에 대비해, MySQL DBA가 지금부터 할 일을 짚는 글"이에요. NSA가 12월 2일 국가안보시스템 운영자와 공급자에게 양자내성암호(PQC) 전환을 서두르라고 권고하면서 '지금 수집해 두었다 나중에 복호화'하는 위험을 강조했어요. 이 글은 MySQL DBA가 지금 준비를 시작할 수 있다고 보고, 서버 지원이 이미 이노베이션 릴리스에 들어와 있으며 LTS 반영이 예정돼 있다고 전해요.

DBA 눈으로 보면 이렇게 와닿아요.
- **오래 사는 비밀부터**: 지금 TLS로 보호하는 트래픽도 가로채 저장됐다가 훗날 풀릴 수 있어, 오래 보존하는 민감 데이터와 장기 유효한 비밀을 먼저 점검 대상으로 둬요
- **버전 로드맵 확인**: PQC 지원이 어느 MySQL 릴리스(이노베이션이 먼저, LTS는 예정)에 들어오는지 파악해, 업그레이드 계획에서 자리를 가늠해요
- **서두르기보다 준비**: 당장 전면 교체가 아니라, 어디에 무엇이 쓰이는지(암호 스위트와 드라이버, 커넥터)를 목록으로 만들고 검증 환경부터 맞춰 두는 단계예요

써 보기 전에 알아둘 것도 있어요. NSA 권고와 MySQL의 PQC 지원 현황을 짚는 글이라, 구체적인 적용 방법보다 '무엇을 준비할지'에 초점이 있어요. 실제 전환은 드라이버와 커넥터, 운영체제의 PQC 지원이 함께 맞아야 하니 버전별 지원 범위는 원문과 릴리스 노트로 확인하세요. Oracle MySQL 블로그 글이에요.
