---
title: "LLM이 짠 코드를 '증명'하자 — 형식검증 언어 Rattle(Anthropic)"
url: "https://github.com/anthropics/rattle"
kind: github
topic: ai
date: 2026-12-18
tags: [형식검증, Rust, 정확성증명, Anthropic]
license: "Apache-2.0"
comment: "'AI가 코드를 대부분 쓰는 시대엔 테스트가 아니라 증명이 필요하다'는 문제의식을 Anthropic이 언어로 밀어붙인 게 눈에 띄어요. 당장 쓸 건 아니지만, 코딩 에이전트를 신뢰하는 방식에 대한 묵직한 신호예요."
original: "Rattle is a Rust-like, dependently-typed language for end-to-end verification of general-purpose programs."
card:
  owner: anthropics
  name: rattle
  stats: { stars: 7112, forks: 327, asOf: "2026-12-18" }
---

한 줄로 말하면 "**LLM이 코드를 대부분 쓰게 될 때를 대비해, 그 코드가 맞다는 걸 밑바닥(실행 바이트)까지 증명하자**는 생각으로 만든 러스트풍 언어"예요. Anthropic이 공개한 Rattle은 의존 타입(dependently-typed)을 갖춰, 메모리 안전은 기본이고 큰 시스템의 기능적 정확성까지 증명할 수 있어요. 빠른 컴파일(러스트보다 디버그 빌드 10배를 목표)과 LLVM O3급 성능을 함께 노리고, 증명을 쓰는 타입 이론과 증명기(AnTT), x86 프로세서의 형식 모델까지 한 저장소에 담았어요.

DBA·개발 눈으로 보면 이렇게 와닿아요.
- **왜 형식검증을 지금**: 모델이 코드를 더 많이 쓸수록 리뷰로 다 잡기 어려우니, 더 똑똑한 모델이 증명을 도와 '맞다'를 기계로 보장하자는 방향이에요
- **믿을 코어를 작게**: 신뢰해야 하는 코드를 줄이고 가정을 명시한다는 설계라, 보안과 정확성이 중요한 커널이나 런타임 같은 저수준 코드를 겨눠요
- **지금 쓸 물건은 아님**: 연구 프리뷰이고 보안 감사도 안 됐다고 명시했으니, 실무 투입이 아니라 'AI 시대의 코드 신뢰'라는 방향을 읽는 자료예요

써 보기 전에 알아둘 것도 있어요. 유지보수나 기여를 받지 않는 연구 프리뷰이고, 보안 감사가 안 돼 신뢰할 수 없는 코드의 검증이나 배포에는 쓰지 말라고 저장소가 경고해요. 의존 타입과 증명을 다루는 가파른 학습 곡선이 있고, 라이선스는 Apache 2.0이에요.
