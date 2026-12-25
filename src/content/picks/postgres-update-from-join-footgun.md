---
title: "PostgreSQL UPDATE … FROM이 모든 행을 바꾸는 함정 (SQL Server 이관)"
url: "https://postgr.es/p/9Iy"
kind: blog
topic: db
date: 2026-12-26
tags: [PostgreSQL, SQL, 마이그레이션, UPDATE]
comment: "\"돌아는 가는데 결과가 틀린\" 부류라 운영에서 가장 무서운 종류예요. 이관 프로젝트를 한 번이라도 해 봤다면 등골이 서늘해지는 함정이에요."
original: "This is one of the most dangerous differences between the two databases."
card:
  site: Guy Drori
---

한 줄로 말하면 "**SQL Server의 UPDATE … FROM을 PostgreSQL로 그대로 옮기면, 한 행만 바꿔야 할 게 전부 바뀌어 버리는** 위험한 차이"예요. VIP 한 명에게만 15% 할인을 주려는 쿼리가 SQL Server에서는 1행만, 그대로 변환한 PostgreSQL에서는 주문 3행 모두를 바꿔요. T-SQL에서 UPDATE 뒤의 `o`와 FROM의 `orders o`는 같은 테이블이지만, PostgreSQL은 FROM의 `orders`를 별개의 두 번째 사본으로 보고, 둘을 잇는 조건이 없으면 조인이 한 행이라도 맞는 순간 전 행을 갱신하기 때문이에요.

DBA 눈으로 보면 이렇게 와닿아요.
- **에러 없이 틀린다**: 문법 오류가 안 나고 조용히 잘못된 행을 바꾸니, 이관 테스트에서 '성공'처럼 보여 더 위험해요. 영향 받은 행 수를 반드시 확인해야 해요
- **이관 리뷰 체크리스트**: SQL Server나 MySQL에서 넘어온 UPDATE…FROM과 멀티테이블 UPDATE는 일괄 점검 대상이에요. 대상 테이블을 FROM에서 빼고 조인 조건을 WHERE로 옮겼는지 보세요
- **안전장치로 감싸기**: 대량 UPDATE는 트랜잭션으로 열고 영향 행 수를 먼저 본 뒤 커밋하거나, RETURNING으로 바뀐 행을 확인하는 습관이 사고를 줄여요

써 보기 전에 알아둘 것도 있어요. PostgreSQL의 UPDATE…FROM은 표준이 아닌 확장 문법이라, FROM에 대상 테이블을 중복으로 넣으면 자기조인이 돼 의도치 않은 카테시안 결과가 나와요. 고치는 법은 FROM에 대상 테이블을 다시 쓰지 말고 조인 조건을 WHERE로 옮기는 것이고, 조인이 여러 개라 재배치가 어렵다면 두 번째 사본을 기본키로 원본에 묶어야 해요.
