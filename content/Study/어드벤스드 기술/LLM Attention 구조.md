---
tags:
  - type/concept
  - ai/llm
date: "2026-12-14"
---

# LLM Attention 구조

[[Transformer to SOTA LLM Architecture Evolution]]의 2번 항목이다. KV cache를 줄이는 구조(GQA, MLA), 어텐션 로짓을 안정시키는 방법, 지역 어텐션과 선형 어텐션을 섞는 구조를 정리한다.

## GQA

추론의 디코딩 단계에서는 연산량보다 KV cache를 읽고 저장하는 메모리가 병목이 되는 경우가 많다. 캐시 크기는 KV head 수에 비례한다.

| 방식 | KV head 수 | 특징 |
| --- | --- | --- |
| MHA | Q head 수와 같음 | 캐시가 가장 크다 |
| MQA | 1개 | 캐시가 가장 작고 품질 손실이 생길 수 있다 |
| GQA | Q head를 묶은 그룹 수 | 그룹마다 K와 V를 하나씩 공유한다 |

| 모델 | Q head | KV head |
| --- | --- | --- |
| Mistral 7B | 32 | 8 |
| gpt-oss | 64 | 8 |

Qwen3는 모든 모델에서 GQA를 쓴다.

## MLA (Multi-head Latent Attention)

DeepSeek-V2에서 제안하고 DeepSeek-V3와 Kimi K2가 쓰는 구조다. K와 V를 저차원 잠재 벡터 하나로 압축해 그 벡터만 캐시에 저장한다.

$$
c_t^{KV} = W^{DKV} h_t, \qquad k_t^C = W^{UK} c_t^{KV}, \qquad v_t^C = W^{UV} c_t^{KV}
$$

- $h_t$: $t$번째 토큰의 입력이다.
- $c_t^{KV}$: 압축된 잠재 벡터다. 차원 $d_c$는 $d_h n_h$보다 훨씬 작다.
- $W^{DKV}$: 차원을 줄이는 행렬이다.
- $W^{UK}$, $W^{UV}$: 잠재 벡터에서 모든 head의 K와 V를 복원하는 행렬이다.

추론 때 $W^{UK}$는 $W^Q$에, $W^{UV}$는 $W^O$에 합칠 수 있어서 K와 V를 실제로 복원하지 않아도 된다.

**분리된 RoPE.** $k_t^C$에 RoPE를 적용하면 현재 토큰의 위치에 따라 바뀌는 회전 행렬이 $W^Q$와 $W^{UK}$ 사이에 들어간다. 행렬 곱은 교환법칙이 성립하지 않으므로 $W^{UK}$를 $W^Q$에 미리 합칠 수 없고, 추론 때 앞선 모든 토큰의 키를 다시 계산해야 한다. 그래서 위치 정보는 작은 벡터에 따로 싣는다.

$$
k_t^R = \mathrm{RoPE}\left(W^{KR} h_t\right), \qquad k_{t,i} = \left[k_{t,i}^C;\; k_t^R\right]
$$

- $k_t^R$: RoPE를 적용한 키다. 모든 head가 하나를 공유한다.
- $[\cdot\,;\cdot]$: 두 벡터를 이어 붙인다.

캐시에는 $c_t^{KV}$와 $k_t^R$만 저장한다. DeepSeek-V3는 head 128개, head 차원 128, $d_c = 512$, $d_h^R = 64$를 쓴다. 토큰 하나, 레이어 하나의 캐시는 $512 + 64 = 576$개 값이고, 같은 head 구성의 MHA라면 $2 \times 128 \times 128 = 32{,}768$개다. DeepSeek-V2 논문은 MLA의 캐시가 그룹 2.25개인 GQA와 같은 크기라고 적는다.

Kimi K2는 DeepSeek-V3와 비슷한 MLA를 쓰되 head 수를 128에서 64로 줄였다.

## 어텐션 로짓 안정화

큰 모델을 오래 학습하면 어텐션 로짓 $q^\top k$가 매우 커지고, softmax가 한 토큰에 거의 모든 가중치를 주면서 학습이 불안정해질 수 있다. 이를 막는 방법이 세 가지 쓰인다.

**QK-Norm (Qwen3, Gemma 3).** Q와 K에 각각 RMSNorm을 적용한 뒤 내적한다. Qwen3는 QK-Norm을 넣으면서 Qwen2에 있던 QKV bias를 없앴다. Gemma 3는 Gemma 2의 soft-capping 대신 QK-Norm을 쓴다.

**Logit soft-capping (Gemma 2).**

$$
\text{logits} \leftarrow c \cdot \tanh\left(\frac{\text{logits}}{c}\right)
$$

- $c$: 상한이다. Gemma 2는 어텐션 로짓에 50, 마지막 출력 로짓에 30을 쓴다.
- $\tanh$: 출력이 $-1$과 1 사이이므로 결과는 $-c$와 $c$ 사이에 들어간다. 작은 값에서는 $\tanh(x) \approx x$라서 거의 그대로 둔다.

$c = 50$일 때 로짓 10은 $50 \tanh(0.2) = 9.87$로 거의 그대로이고, 로짓 200은 $50 \tanh(4) = 49.97$로 줄어든다. 값을 잘라내는 clipping과 달리 미분이 끊기지 않는다. Qwen3 기술 보고서에는 logit clipping이나 soft-capping이 나오지 않는다.

**QK-Clip (Kimi K2).** Kimi K2는 Muon 옵티마이저에 QK-Clip을 더한 MuonClip으로 학습한다. head $h$마다 배치에서 가장 큰 어텐션 로짓 $S_{\max}^h$를 보고, 기준값 $\tau$를 넘으면 그 head의 쿼리와 키 가중치를 줄인다.

$$
\gamma_h = \min\left(1,\; \frac{\tau}{S_{\max}^h}\right), \qquad W_q^h \leftarrow \sqrt{\gamma_h}\, W_q^h, \qquad W_k^h \leftarrow \sqrt{\gamma_h}\, W_k^h
$$

쿼리와 키에 $\sqrt{\gamma_h}$씩 곱하므로 로짓은 $\gamma_h$배가 된다. Kimi K2는 $\tau = 100$을 쓰고, MLA의 RoPE 쿼리에는 $\gamma_h$를 곱하고 공유 RoPE 키는 건드리지 않는다. 15.5T 토큰 학습 동안 loss spike가 없었다고 보고한다. 로짓을 출력에서 누르는 soft-capping과 달리 가중치 자체를 고친다.

## 지역 어텐션과 전역 어텐션 섞기

모든 레이어가 전체 문맥을 보면 KV cache가 길이에 비례해 커진다. 일부 레이어는 가까운 토큰만 보게 해서 캐시를 줄인다.

| 모델 | 구성 |
| --- | --- |
| Mistral 7B | 모든 레이어가 sliding window attention(창 4,096) |
| Gemma 2 | 지역(창 4,096)과 전역(8,192)을 한 레이어씩 번갈아 둔다 |
| Gemma 3 | 지역 5개마다 전역 1개, 지역 창 1,024 |
| gpt-oss | 창 128 토큰의 지역 어텐션과 전체 어텐션을 번갈아 둔다 |
| Llama 4 | RoPE 레이어는 8,192 토큰 단위 chunked attention, NoPE 레이어는 전체 어텐션(transformers 구현 기본값) |
| Qwen3 | 모든 레이어가 전체 어텐션(GQA) |

Mistral 7B처럼 모든 레이어가 창 $W$만 봐도, 레이어 하나를 지날 때마다 정보가 $W$ 토큰씩 앞으로 전달된다. $k$개 레이어를 지나면 최대 $k \times W$ 토큰 떨어진 정보가 닿는다. Mistral 7B는 32개 레이어, $W = 4096$이라 이론상 약 131K 토큰이다.

Gemma 3 논문의 실험(2B 모델, 32K 입력)에서는 전역 어텐션만 쓰면 KV cache가 메모리의 60%를 추가로 차지했고, 지역과 전역을 3:1로 두고 창을 1,024로 줄이면 15% 미만이었다.

## 선형 어텐션 섞기

softmax 어텐션은 길이 $n$에 대해 $O(n^2 d)$ 연산이 든다. 선형 어텐션은 softmax 대신 특징 함수 $\phi$를 쓰고 곱셈 순서를 바꾼다.

$$
\mathrm{softmax}\left(Q K^\top\right) V \quad\longrightarrow\quad \phi(Q)\left(\phi(K)^\top V\right)
$$

괄호 안의 $\phi(K)^\top V$는 $d \times d$ 크기라서 연산이 $O(n d^2)$이 되고, 디코딩할 때는 길이와 무관한 고정 크기 상태만 유지하면 된다. 아래 두 모델은 선형 어텐션만 쓰지 않고, 선형 어텐션 레이어 사이에 softmax 어텐션 레이어를 일정 비율로 섞는다.

| 모델 | 구성 |
| --- | --- |
| MiniMax-01 | lightning attention 레이어 7개마다 softmax 어텐션 1개, 전체 80 레이어. 456B 전체, 토큰당 45.9B 활성 |
| Qwen3-Next-80B-A3B | Gated DeltaNet 3개마다 Gated Attention 1개를 12번 반복한 48 레이어. 80B 전체, 3B 활성 |

lightning attention은 TransNormer 계열 선형 어텐션을 I/O를 고려해 구현한 것이다. MiniMax-01은 학습 때 1M 토큰까지, 추론 때 4M 토큰까지 다룬다고 보고한다. 선형 어텐션 혼합은 Qwen3 본체가 아니라 Qwen3-Next의 구조다.

## Attention sink (gpt-oss)

gpt-oss는 head마다 softmax 분모에 학습되는 값을 하나 더한다.

$$
a_{ij} = \frac{\exp(s_{ij})}{\exp(z_h) + \sum_{j'} \exp(s_{ij'})}
$$

- $s_{ij}$: 쿼리 $i$와 키 $j$의 어텐션 점수다.
- $z_h$: head $h$마다 학습되는 값이다.

분모가 커지므로 가중치의 합이 1보다 작아질 수 있고, 볼 토큰이 없을 때 모든 토큰에 작은 가중치만 주는 것이 가능해진다.
