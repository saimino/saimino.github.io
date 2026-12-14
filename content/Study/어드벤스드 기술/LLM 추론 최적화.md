---
tags:
  - type/concept
  - ai/llm
date: "2026-12-14"
---

# LLM 추론 최적화

[[Transformer to SOTA LLM Architecture Evolution]]의 8번 항목이다. 추론 메모리와 속도를 줄이는 구조와, 추론 길이를 조절하는 방법을 정리한다.

## KV cache 크기

$$
\text{KV cache} = 2 \times L \times n_{kv} \times d_h \times n_{\text{tok}} \times b
$$

- 2: K와 V를 모두 저장한다.
- $L$: 레이어 수다.
- $n_{kv}$: KV head 수다.
- $d_h$: head 차원이다.
- $n_{\text{tok}}$: 캐시에 담긴 토큰 수다.
- $b$: 값 하나의 바이트 수다. BF16이면 2다.

$L = 32$, $n_{kv} = 8$, $d_h = 128$, BF16이면 토큰 하나에 $2 \times 32 \times 8 \times 128 \times 2 = 131{,}072$바이트(128KiB)이고, 32K 토큰이면 4GiB다. 같은 구성에서 KV head가 32개인 MHA라면 4배인 16GiB다.

| 줄이는 방법 | 줄이는 항 | 예 |
| --- | --- | --- |
| GQA | $n_{kv}$ | Qwen3, Mistral 7B, gpt-oss |
| MLA | $2 n_{kv} d_h$를 $d_c + d_h^R$로 | DeepSeek-V3, Kimi K2 |
| 지역 어텐션 | 일부 레이어의 $n_{\text{tok}}$를 창 크기로 | Mistral 7B, Gemma 2, Gemma 3, gpt-oss |
| 선형 어텐션 | 일부 레이어의 캐시를 고정 크기 상태로 | MiniMax-01, Qwen3-Next |

각 구조의 식은 [[LLM Attention 구조]]에 있다.

## Rolling buffer cache (Mistral 7B)

sliding window attention은 창 $W$ 밖의 키와 값을 다시 보지 않으므로 캐시를 $W$ 크기로 고정할 수 있다. 위치 $i$의 키와 값을 캐시의 $i \bmod W$ 자리에 저장하고, $i \ge W$부터는 오래된 값을 덮어쓴다. Mistral 7B 논문은 32K 토큰에서 캐시 메모리가 8분의 1이 된다고 보고한다.

## MoE 가중치 4비트 저장 (gpt-oss)

gpt-oss는 전체 파라미터의 90% 이상인 MoE 가중치를 MXFP4로 양자화한 상태로 후학습하고 배포한다. MXFP4는 값 32개가 8비트 스케일 하나를 공유하고 각 값은 4비트 부동소수점이라, 파라미터 하나에 $4 + 8/32 = 4.25$비트다. 이 덕분에 gpt-oss-120b는 80GB GPU 하나에, gpt-oss-20b는 16GB 메모리에서 돌아간다.

## MTP를 이용한 speculative decoding (DeepSeek-V3)

학습 때 붙인 MTP 모듈이 다음다음 토큰을 미리 제안하고, 본 모델이 한 번의 순전파로 이를 검증한다. DeepSeek-V3는 두 번째 토큰의 채택률이 주제에 따라 85~90%였고, 초당 생성 토큰 수가 1.8배가 되었다고 보고한다. MTP의 학습 목적 함수는 [[LLM Scaling]]에 있다.

## Thinking mode와 thinking budget (Qwen3)

Qwen3는 thinking mode와 non-thinking mode를 한 모델에 넣었고, 입력의 `/think`와 `/no_think` 표시로 바꾼다. 기본은 thinking mode다. 생각에 쓸 토큰 수의 상한(thinking budget)을 정할 수 있고, 상한에 닿으면 지금까지의 생각으로 바로 답하라는 지시문을 넣어 답을 생성하게 한다. 구조 변경이 아니라 후학습과 추론 제어의 변화다.
