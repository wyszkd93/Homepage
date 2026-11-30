---
title: "PostgreSQL 19, 이제 INSERT가 '있던 행'을 돌려준다 — ON CONFLICT DO SELECT"
url: "https://postgr.es/p/9EP"
kind: blog
topic: db
date: 2026-11-30
tags: [PostgreSQL, PG19, upsert, SQL]
comment: "get-or-create 하나 하자고 DO UPDATE로 자기 행을 덮어쓰던 군더더기를 PG19가 드디어 걷어내 줘요. 오라클의 MERGE나 RETURNING에 익숙한 사람도 '덮어쓰지 않고 돌려받는다'는 점이 특히 반가울 거예요."
original: "PostgreSQL 19 finally lets INSERT hand back the row that already exists, no dummy update, no exception block, no second round trip."
card:
  site: Planet PostgreSQL
---

한 줄로 말하면 "**'있으면 그거 주고 없으면 만들어 줘'**를 쓸데없는 덮어쓰기 없이 한 문장으로 끝내는 PostgreSQL 19의 새 기능"이에요. 거의 모든 애플리케이션이 쓰는 get-or-create, 이를테면 이메일로 사용자 등록하기, 태그를 찾거나 만들기, 외부 피드로 들어온 고객 참조를 해석하기에서, 지금까지 `INSERT ... ON CONFLICT`는 깔끔한 답을 못 줬어요. `DO NOTHING`은 충돌하면 아무것도 돌려주지 않고, `DO UPDATE`는 행을 돌려주되 굳이 다시 써야 했죠. PG19의 `DO SELECT`는 이미 있던 행을 그대로 돌려줘요.

DBA 눈으로 보면 이렇게 와닿아요.
- **헛된 쓰기를 없앰**: 행을 돌려받자고 `DO UPDATE`로 자기 자신을 덮어쓰면 트리거가 돌고 죽은 튜플이 쌓여 블로트가 늘었는데, `DO SELECT`는 읽기만 하니 그 비용이 사라져요
- **왕복을 한 번으로**: "있나 보고 없으면 넣고 다시 읽기"를 애플리케이션에서 두세 번 오가던 걸 한 문장으로 줄여, 경합과 지연을 함께 줄여요
- **예외 블록 걷어내기**: PL/pgSQL에서 unique_violation을 잡아 되읽던 패턴을 걷어내, 코드가 단순해지고 경쟁 상황의 빈틈도 줄어요

써 보기 전에 알아둘 것도 있어요. PostgreSQL 19 전용 기능이라 그 아래 버전에는 없어요. 애플리케이션 개발자를 위한 PG19 신기능 시리즈의 첫 글이고, 충돌 판정은 여전히 유니크 제약이나 인덱스를 전제로 하니 대상 제약을 정확히 지정해야 해요. 운영 사례를 정리한 블로그 글이라 특정 제품이나 라이선스 이야기는 없어요.
