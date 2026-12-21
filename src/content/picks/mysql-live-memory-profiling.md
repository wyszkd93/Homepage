---
title: "내 DB가 왜 메모리를 이렇게 먹지 — MySQL 라이브 메모리 프로파일링"
url: "https://www.percona.com/blog/open-the-black-box-live-memory-profiling-for-mysql-mariadb-and-mongodb/"
kind: blog
topic: db
date: 2026-12-22
tags: [MySQL, 메모리, NUMA, 성능진단]
comment: "RAM이 비싼 요즘 '메모리가 왜 이래'는 DBA의 단골 질문인데, 감이 아니라 측정으로 답하자는 글이에요. 특히 NUMA와 할당자 이야기는 멀티소켓 장비를 쓰는 곳이면 바로 와닿아요."
original: "Databases typically need a significant amount of memory to perform optimally."
card:
  site: Percona
---

한 줄로 말하면 "**'내 DB가 왜 이렇게 메모리를 먹지'를 운영을 멈추지 않고 실시간으로 들여다보는** 메모리 프로파일링 방법"이에요. RSS와 VSZ, huge pages, THP, swap, NUMA, page cache, OOM처럼 헷갈리는 지표가 뒤섞여 "프로세스가 Y만큼 쓴다"는 말이 큰 단순화가 돼 버리는데, 지금까지 MySQL이나 MongoDB의 메모리를 상세히 뜯어보려면 디버깅 도구를 깔고 프로파일을 기록하고 콜스택 그래프를 그리는 오버헤드와 리스크가 컸어요. Percona가 그 과정을 운영 중에 가볍게 하는 접근을 MySQL과 MariaDB, MongoDB를 대상으로 정리했어요.

DBA 눈으로 보면 이렇게 써 볼 수 있어요.
- **RSS 숫자 하나를 쪼개서**: 어떤 할당이 어디로 갔는지까지 들여다봐서, OOM이 터진 뒤 "왜 이만큼 늘었나"를 추측이 아니라 근거로 짚어요
- **NUMA 불균형 진단**: 메모리가 노드 간에 치우쳤는지, 마이그레이션이 잦은지 보여줘서 멀티소켓 장비에서 성능이 들쭉날쭉한 원인을 좁혀요
- **운영 중에 바로**: "쿼리 하나에 삽입한 데이터보다 훨씬 더 메모리가 늘었다" 같은 재현 어려운 사례를, 프로덕션을 멈추지 않고 라이브로 잡는 걸 노려요

써 보기 전에 알아둘 것도 있어요. 기법을 소개하는 블로그 글이라 실제 적용 전에 필요한 도구 설치와 커널, 권한 요건을 확인해야 하고, 저수준 메모리 관측에 따르는 오버헤드는 환경마다 달라요. MySQL과 MariaDB, MongoDB를 함께 다루니 쓰는 엔진에 맞는 부분을 골라 보면 돼요.
