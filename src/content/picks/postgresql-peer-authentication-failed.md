---
title: "PostgreSQL 'Peer authentication failed'는 왜 나고 어떻게 푸나"
url: "https://postgr.es/p/9EH"
kind: blog
topic: db
date: 2026-11-29
tags: [PostgreSQL, 인증, pg_hba, 운영]
comment: "`sudo -u postgres`로는 되는데 앱에서는 막히는 그 오류, 한 번쯤 안 겪어 본 사람이 없죠. 원인을 'peer 인증이 OS 계정을 본다'는 한 줄로 또렷하게 짚어 줘서, 급할 때 바로 꺼내 볼 만한 글이에요."
original: "PostgreSQL's Peer authentication failed, measured on the Debian and Ubuntu packages: why sudo -u postgres works, -h localhost, pg_ident.conf and psycopg2."
card:
  site: Planet PostgreSQL
---

한 줄로 말하면 "열쇠가 아니라 **문 앞에서 이름을 확인**하는 PostgreSQL 기본 인증이 왜 막히는지 푸는 글"이에요. 데비안과 우분투 패키지로 깐 PostgreSQL에서 흔히 만나는 "Peer authentication failed for user" 오류를 두고, `sudo -u postgres`로는 되는데 애플리케이션에서는 왜 안 되는지, `-h localhost`를 붙이면 왜 달라지는지, 그리고 pg_ident.conf와 psycopg2까지 얽힌 실마리를 풀어요.

DBA 눈으로 보면 이렇게 와닿아요.
- **peer는 OS 계정이 곧 신분**: peer 방식은 접속한 리눅스 계정 이름과 DB 롤 이름이 같아야 통과라, `sudo -u postgres psql`은 되고 다른 계정에서 `psql -U postgres`는 막혀요
- **소켓과 TCP는 다른 줄을 탄다**: `-h localhost`를 붙이면 유닉스 소켓 대신 TCP로 붙어 pg_hba.conf의 다른 줄(보통 scram이나 md5)을 타니, 애플리케이션 연결과 로컬 psql이 서로 다르게 동작해요
- **이름을 이어 주는 pg_ident.conf**: OS 계정과 DB 롤 이름이 다를 수밖에 없을 때, pg_ident.conf로 매핑을 걸어 peer를 유지하면서도 통과시킬 수 있어요

써 보기 전에 알아둘 것도 있어요. 데비안과 우분투의 기본 패키지 구성을 전제로 한 이야기라, 다른 배포판이나 컨테이너 이미지에서는 기본 pg_hba.conf가 달라요. 인증 방식을 바꾸면 pg_hba.conf를 고치고 reload해야 하고, 로컬 편의로 trust로 열어 두는 건 피하는 게 안전해요. 운영 사례를 정리한 블로그 글이라 특정 제품이나 라이선스 이야기는 없어요.
