---
title: "들어가긴 쉽고 나오긴 어렵다 — Aurora PostgreSQL이라는 꿀단지"
url: "https://www.percona.com/blog/aurora-is-the-honey-pot-for-your-postgres/"
kind: blog
topic: db
date: 2026-12-08
tags: [PostgreSQL, Aurora, 클라우드, 락인]
comment: "'PostgreSQL 호환'이라는 말에 안심하고 들어갔다가 나올 때 비용을 깨닫는 흐름이 뼈아프게 와닿아요. 관리형 DB를 고를 때 출구 전략부터 세우라는 조언이 특히 실무적이에요."
original: "Amazon Aurora PostgreSQL is not a bad product. The problem is the moment you want to get out again."
card:
  site: Percona
---

한 줄로 말하면 "**달콤해서 모여들지만 빠져나오려는 순간 발이 붙는 꿀단지**에 Aurora PostgreSQL을 빗댄 글"이에요. 글쓴이는 Aurora가 나쁜 제품이 아니라고 먼저 인정해요. 버튼 몇 번으로 고가용성에 빠른 클론, 자동 스토리지 증가, 읽기 복제본까지 얻으니 시작은 달콤하죠. 문제는 들어갈 때가 아니라 나오려 할 때 드러난다는 거예요. (글쓴이 개인 의견임을 전제로 한 글이에요.)

DBA 눈으로 보면 이렇게 와닿아요.
- **들어가기 전에 출구부터**: 관리형 DB를 고를 때 '얼마나 쉽게 시작하나'보다 '나중에 어떻게 빠져나오나'를 먼저 따져 보라는 환기예요
- **호환이 곧 이식성은 아님**: 'PostgreSQL 호환'이라도 Aurora 특유의 스토리지나 복제, 기능에 코드가 엮이면 순수 PostgreSQL로 되돌리는 비용이 숨어 있어요
- **이전 비용을 미리 견적**: 덤프와 복제, 논리 복제로 빠져나올 때의 시간과 다운타임을 지금 계산해 두면 나중에 협상력과 선택지가 생겨요

써 보기 전에 알아둘 것도 있어요. 특정 제품의 한계를 전부 나열한 글이 아니라, 락인을 경계하자는 관점의 의견 글이에요(글쓴이도 개인 의견임을 밝혀요). Aurora가 맞는 상황도 분명히 있으니, 내 워크로드와 이전 가능성을 함께 저울질하는 자료로 읽는 게 좋아요. Percona 블로그 글이에요.
