---
title: "PostgreSQL 진단을 zip 하나로 모아 LLM이 짚어 주기 — radar와 radar-analyst"
url: "https://postgr.es/p/9Hu"
kind: blog
topic: db
date: 2026-12-14
tags: [PostgreSQL, 진단, 관측, 운영]
comment: "장애가 터졌을 때 뭘 모아야 할지부터 막막한데, 'zip 하나로 스냅샷 + 영역별 위험 판정'이라는 묶음이 실무적이에요. DB 진단에 LLM을 붙이되 가드레일을 명시적으로 다룬 점도 눈에 띄어요."
original: "radar + radar-analyst: Agentless Diagnostic Snapshots for PostgreSQL."
card:
  site: Planet PostgreSQL
---

한 줄로 말하면 "**장애 난 PostgreSQL의 상태를 통째로 zip 하나에 담아, 그걸 읽고 어디가 위험한지 짚어 주는** 진단 도구 짝"이에요. radar는 에이전트를 심지 않고(agentless) 호스트와 OS, PostgreSQL 설정과 상태를 스냅샷으로 모아요. radar-analyst는 그 스냅샷을 분석해 'Host & OS'나 'PostgreSQL 설정' 같은 영역에 치명(CRITICAL) 같은 판정과 근거가 되는 findings를 내줘요. 이 글은 그 분석에 쓴 LLM에 어떻게 가드레일을 둘렀는지를 다뤄요.

DBA 눈으로 보면 이렇게 와닿아요.
- **장애 현장을 한 번에 포착**: 문제가 날 때 여기저기 명령을 치는 대신 스냅샷 zip 하나로 상태를 모아, 나중에 떼어 분석하거나 공유할 수 있어요
- **점검 항목을 판정으로**: 호스트와 OS, 설정 같은 영역별로 위험도를 매겨 줘, 무엇부터 봐야 할지 우선순위를 잡기 좋아요
- **LLM에 재갈 물리기**: 진단에 LLM을 쓰되 무엇을 보게 하고 무엇을 막을지 가드레일을 둔 접근이라, DB 진단에 AI를 붙일 때의 참고가 돼요

써 보기 전에 알아둘 것도 있어요. PGConf.EU 2026 발표에 딸린 글이고 슬라이드와 영상이 함께 공개돼 있어요. 스냅샷을 뜰 때 민감 정보가 섞일 수 있으니 공유 전에 걸러야 하고, LLM 판정은 참고일 뿐 최종 조치는 사람이 확인해야 해요. 도구와 그 LLM 가드레일을 소개하는 블로그 글이에요.
