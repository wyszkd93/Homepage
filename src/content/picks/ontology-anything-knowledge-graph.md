---
title: "아무 데이터나 '출처가 붙은 지식 그래프'로 바꾸는 Rust 엔진, Ontology Anything"
url: "https://github.com/gogoymh/ontology-anything"
kind: github
topic: ai
date: 2026-12-12
tags: [지식그래프, 온톨로지, RAG, Rust]
license: "Apache-2.0"
comment: "흩어진 사내 문서를 '출처까지 달린 지식 그래프'로 바꿔 준다는 점이 RAG를 제대로 하려는 입장에서 반가워요. HWP까지 받는다는 건 국내 문서 자산을 다루는 사람에게 특히 실용적이에요."
original: "Turn any data (text, PDF, Office, HWP, images, audio, video) into a verified, schema-grounded ontology with provenance — stateless Rust CLI, HTTP & gRPC engine."
card:
  owner: gogoymh
  name: ontology-anything
  stats: { stars: 362, forks: 49, asOf: "2026-12-12" }
---

한 줄로 말하면 "흩어진 자료를 **누가 무엇과 어떻게 이어지는지의 지도(지식 그래프)로 엮되, 사실마다 출처 꼬리표를 붙여** 주는 엔진"이에요. 텍스트와 PDF, 오피스, HWP, 이미지, 음성, 영상을 넣으면 스키마에 맞춘 엔티티와 관계로 바꾸고, 각 사실이 원본 어디에서 왔는지 provenance를 남겨요. 상태 없는 Rust 마이크로서비스(CLI와 HTTP, gRPC)로 돌고 오프라인 모드도 있어요.

DBA·개발 눈으로 보면 이렇게 써 볼 수 있어요.
- **비정형 자료를 관계로**: 계약서나 운영 문서 더미를 사람과 조직, 이벤트 같은 엔티티와 관계로 뽑아, 그래프 DB나 관계형 테이블로 적재할 밑감을 만들어요
- **출처가 붙은 RAG**: 추출된 사실마다 원본 위치가 달려, LLM이 답할 때 "어느 문서 몇 줄에서 왔는지"를 되짚을 수 있어요
- **한국어 문서까지**: HWP 같은 국내 포맷을 입력으로 받아, 사내 문서 자산을 구조화하는 데 바로 써 볼 수 있어요

써 보기 전에 알아둘 것도 있어요. 추출 품질은 스키마 설계와 쓰는 모델에 크게 좌우되니, 뽑힌 엔티티와 관계를 사람이 검수하는 단계를 두는 게 좋아요. 구성 요소를 바꿔 끼울 수 있고 오프라인으로도 돌지만, 자료 종류마다 정확도가 다르니 내 문서로 먼저 재 보세요. 라이선스는 Apache 2.0이에요.
