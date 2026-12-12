---
title: "PostgreSQL 두 버전 사이에 뭐가 바뀌었나 한눈에 — why-upgrade"
url: "https://www.depesz.com/2026/12/11/new-why-upgrade-depesz-com/"
kind: blog
topic: db
date: 2026-12-12
tags: [PostgreSQL, 업그레이드, 변경로그, 도구]
comment: "릴리스 노트를 버전마다 뒤지지 않고 두 버전 사이 변경을 한 번에 본다는 게 업그레이드 계획에 바로 쓸모 있어요. 여러 마이너를 건너뛰어 올릴 때 특히 빛을 봐요."
original: "why-upgrade is a site that shows you aggregated and deduplicated changelog between any versions in PostgreSQL history."
card:
  site: depesz.com
---

한 줄로 말하면 "**'지금 버전에서 올리려는 버전까지 그동안 뭐가 바뀌었지?'를 한 화면에** 모아 주는 PostgreSQL 변경 로그 도구"예요. why-upgrade는 PostgreSQL 역사(7.2부터)의 버전 사이 변경 로그를 모아 중복을 걷어내 보여 줘요. depesz가 이번에 이 도구를 Perl에서 타입스크립트로(클로드의 도움을 받아) 다시 썼다고 알렸어요.

DBA 눈으로 보면 이렇게 써 볼 수 있어요.
- **업그레이드 영향 파악**: 17.2에서 17.9처럼 마이너를 올릴 때도 그 사이 쌓인 수정과 주의사항을 한 번에 훑어, 릴리스 노트를 버전마다 뒤지는 수고를 줄여요
- **건너뛰는 업그레이드에 특히**: 여러 마이너를 한 번에 건너뛸 때 누락 없이 변경점을 모아 봐, 놓치기 쉬운 동작 변화를 미리 잡아요
- **점검 목록의 출발점**: 바뀐 항목을 뽑아 업그레이드 체크리스트와 회귀 테스트 범위를 정하는 밑자료로 써요

써 보기 전에 알아둘 것도 있어요. 변경 로그를 모아 보여 주는 참고 도구라, 실제 영향 판단은 내 확장과 설정, 쿼리로 스테이징에서 검증해야 해요. 메이저 업그레이드는 변경 로그만으로 끝나지 않으니 확장과 드라이버의 호환성도 함께 확인하세요. depesz 블로그의 소개 글이에요.
