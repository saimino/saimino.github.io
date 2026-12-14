---
tags:
  - type/concept
  - ai/llm
---

# Transformer to SOTA LLM Architecture Evolution

기본 Transformer에서 최근 오픈소스 LLM(Qwen3, Qwen3-Next, DeepSeek-V3, Kimi K2, Llama 4, Gemma 2, Gemma 3, Mistral, Mixtral, gpt-oss, MiniMax-01)까지 구조가 어떻게 바뀌었는지 정리한 노트다. 항목마다 한 줄 요약을 두고, 자세한 내용은 항목별 문서에 있다.

관련 노트는 [[LLM Glossary]], [[LLM Tech Stack]], [[Attention Is All You Need (Attention Mechanism & Transformers)]], [[LoRA Low-Rank Adaptation of Large Language Models|LoRA]], [[QLoRA]]다.

## 0. 기준점: 기본 Transformer

Vaswani et al. (2017)의 구조와, 각 구성 요소가 이후 모델에서 무엇으로 바뀌었는지다.

| 기본 Transformer | 현재 세대 |
| --- | --- |
| Absolute positional embedding | RoPE, 일부 레이어 NoPE |
| Dense FFN (ReLU) | SwiGLU, MoE |
| Full self attention (MHA) | GQA, MLA |
| 모든 레이어가 전체 문맥을 봄 | 일부 레이어를 지역 어텐션이나 선형 어텐션으로 |
| LayerNorm | RMSNorm |
| Post-LN | Pre-LN, 또는 Pre와 Post를 함께 |
| 고정 컨텍스트 길이 | ABF, YaRN 등으로 확장 |
| Dense parameter activation | Sparse activation (MoE) |

## 1. Position Encoding

절대 위치 임베딩 대신 Q와 K를 회전시키는 RoPE로 상대 거리를 표현하고, RoPE base 조정과 YaRN으로 학습 길이보다 긴 입력을 다룬다. [[LLM Position Encoding]]

## 2. Attention 구조

KV head를 줄이거나(GQA) K와 V를 잠재 벡터로 압축해(MLA) 캐시를 줄이고, QK-Norm 같은 방법으로 어텐션 로짓을 제한하며, 지역 어텐션이나 선형 어텐션을 섞어 긴 문맥의 비용을 줄인다. [[LLM Attention 구조]]

## 3. FFN 구조

FFN은 게이트가 있는 SwiGLU로 바뀌었고, expert 일부만 계산하는 MoE로 전체 파라미터 수와 토큰당 연산량을 분리한다. [[LLM FFN 구조]]

## 4. Normalization

평균을 빼지 않는 RMSNorm을 서브레이어 앞에 두고, Gemma는 서브레이어 출력에도 한 번 더 둔다. [[LLM Normalization]]

## 5. Scaling

연산 예산에 맞춰 모델 크기와 토큰 수를 정하고, 고품질 데이터, 지식 증류, MTP, FP8 학습으로 같은 예산에서 더 많이 학습한다. [[LLM Scaling]]

## 6. Long Context 학습 전략

대부분의 토큰은 짧은 길이로 학습하고 마지막 단계에서만 길이를 늘린 뒤, 추론 때 RoPE 스케일링으로 한 번 더 늘린다. [[LLM Long Context 학습 전략]]

## 7. MoE 라우팅 안정화

보조 손실, global batch 단위 계산, 선택에만 쓰는 편향으로 토큰이 일부 expert에 몰리지 않게 한다. [[LLM MoE 라우팅 안정화]]

## 8. 추론 최적화

KV cache를 줄이는 구조, MoE 가중치의 4비트 저장, MTP를 이용한 speculative decoding, thinking budget으로 추론 메모리와 시간을 줄인다. [[LLM 추론 최적화]]

## 9. 한 장 요약

> **위치는 더하지 않고 회전으로 넣고(RoPE), 캐시는 줄이고(GQA, MLA, 지역 어텐션), FFN은 게이트를 쓰고(SwiGLU), 필요한 expert만 계산하고(MoE), 정규화는 가볍게 앞에 두고(Pre-RMSNorm), 어텐션 로짓은 제한하고(QK-Norm), 컨텍스트는 단계적으로 늘린다(단계적 길이 학습 + YaRN).**

각 변화가 노린 것을 분류하면 다음과 같다.

| 목적 | 해당 기법 |
| --- | --- |
| 표현력 | RoPE, SwiGLU, MoE, shared expert |
| 메모리 | GQA, MLA, 지역 어텐션, 선형 어텐션 혼합, MXFP4 |
| 학습 안정성 | RMSNorm, Pre-LN, Pre와 Post를 함께 쓰는 정규화, QK-Norm, soft-capping, QK-Clip, load balancing loss, 보조 손실 없는 균형 |
| 길이 확장 | ABF, YaRN, DCA, iRoPE, 단계적 길이 학습 |
| 학습 효율 | 지식 증류, MTP, FP8 학습 |
| 추론 속도 | MTP speculative decoding, thinking budget |

## 남은 정리 항목

- [ ] YaRN 논문 읽고 별도 노트로 분리하기
- [ ] Qwen3-Next의 Gated DeltaNet 식 정리하기
- [ ] DeepSeek-V3.2의 DeepSeek Sparse Attention 원문 확인하기
