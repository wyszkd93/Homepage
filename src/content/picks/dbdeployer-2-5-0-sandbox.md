---
title: "여러 버전의 MySQL을 샌드박스로 뚝딱 띄우는 dbdeployer, 2.5.0으로 이어지다"
url: "https://github.com/ProxySQL/dbdeployer"
kind: github
topic: db
date: 2026-11-28
tags: [MySQL, 테스트, 샌드박스, 도구]
license: "Apache-2.0"
comment: "운영 DB에는 함부로 못 하는 실험을 격리된 샌드박스에서 마음껏 해 볼 수 있게 해 주는 도구예요. 여러 버전을 동시에 띄워 비교할 일이 잦은 DBA라면 손에 익혀 둘 만해요."
original: "DBdeployer is a tool that deploys MySQL database servers easily."
card:
  owner: ProxySQL
  name: dbdeployer
---

한 줄로 말하면 "여러 버전의 MySQL을 한 대에 **장난감 블록처럼 꽂았다 뺐다** 하는 도구"예요. 서버 타르볼만 있으면 특정 버전의 MySQL(및 Percona·MariaDB 계열)을 서로 격리된 샌드박스로, 단일이나 복제, 다중 구성으로 몇 초 만에 띄우고 지워요. 2.5.0이 나오면서 MySQL 9.7과 26.7까지 샌드박스로 올려 볼 수 있게 됐고, 원작자(datacharmer)의 손을 떠나 ProxySQL에서 이어서 개발돼요.

DBA 눈으로 보면 이렇게 써 볼 수 있어요.
- **업그레이드 리허설**: 지금 쓰는 버전과 올리려는 버전을 나란히 샌드박스로 띄워, 쿼리 결과와 동작 차이를 미리 재어 봐요
- **버그 재현**: "이 버전에서만 나는 문제"를 정확히 그 버전의 샌드박스에서 되살려, 가설을 빠르게 좁혀요
- **복제 연습**: 소스와 레플리카 구성을 한 명령으로 띄워, 복제 설정이나 장애 조치 절차를 운영과 떨어진 곳에서 연습해요

써 보기 전에 알아둘 것도 있어요. MySQL 서버 타르볼(바이너리)은 따로 받아 와야 하고, 리눅스나 맥 로컬 환경에서 테스트와 학습용으로 쓰는 도구예요(운영 배포용은 아니에요). 원 저장소 datacharmer/dbdeployer는 개발 종료를 알리고 ProxySQL 쪽으로 넘어갔으니, 새로 쓴다면 ProxySQL 저장소의 2.5.0 이후를 받는 게 좋아요. 라이선스는 Apache 2.0이에요.
