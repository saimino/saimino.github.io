---
tags:
  - type/concept
  - ai/llm
date: "2026-12-14"
---

# LLM FFN 구조

[[Transformer to SOTA LLM Architecture Evolution]]의 3번 항목이다. FFN의 활성화 함수가 SwiGLU로 바뀐 것과, FFN을 여러 expert로 나누는 MoE의 구조를 모델별로 정리한다.

## SwiGLU

$$
\text{SwiGLU}(x) = \left(\text{Swish}(x W_1) \odot x W_3\right) W_2
$$

- $x W_1$: Swish를 거쳐 게이트 역할을 한다.
- $x W_3$: 게이트와 성분별로 곱해지는 값이다.
- $\odot$: 같은 위치의 성분끼리 곱한다.
- $W_2$: 원래 차원으로 되돌린다.

행렬이 2개에서 3개로 늘어나므로, 중간 차원을 줄여 파라미터 수를 ReLU FFN과 맞춘다. LLaMA 이후 대부분의 오픈소스 LLM이 쓴다. gpt-oss는 SwiGLU에 clamping과 residual 연결을 더한 변형을 쓴다고 적는다.

## MoE

Dense FFN 하나를 여러 expert로 나누고, 토큰마다 일부 expert만 계산한다. 모델이 가진 전체 파라미터와 토큰 하나를 처리하는 연산량이 분리된다.

### 라우터

$$
y = \sum_{i \in \mathcal{T}} g_i\, E_i(x), \qquad \mathcal{T} = \mathrm{TopK}\left(\{s_i\}_{i=1}^{N}, K\right)
$$

- $E_i$: $i$번째 expert다. 작은 SwiGLU FFN이다.
- $s_i$: 라우터가 토큰 $x$에 매긴 expert $i$의 점수다.
- $\mathcal{T}$: 점수 상위 $K$개 expert의 집합이다.
- $g_i$: 선택된 expert의 출력에 곱하는 가중치다.

점수와 가중치를 만드는 방식이 모델마다 다르다.

| 모델 | 점수 | 가중치 |
| --- | --- | --- |
| gpt-oss | 라우터 projection | 선택된 expert의 점수만으로 softmax |
| DeepSeek-V3 | $s_i = \mathrm{sigmoid}(u^\top e_i)$ | 선택된 expert의 $s_i$를 합이 1이 되게 나눈다 |
| Llama 4 | 라우터 로짓 | 선택된 expert의 로짓에 sigmoid를 씌운 값 (transformers 구현) |

DeepSeek-V3의 $e_i$는 expert $i$마다 학습되는 중심 벡터이고, $u$는 FFN 입력이다.

### Shared expert

$$
y = \sum_{i=1}^{N_s} E_i^{(s)}(x) + \sum_{i \in \mathcal{T}} g_i\, E_i^{(r)}(x)
$$

- $E^{(s)}$: 모든 토큰이 거치는 shared expert다.
- $E^{(r)}$: 라우터가 고르는 routed expert다.

DeepSeekMoE(DeepSeek-V2, V3)는 expert를 잘게 나누는 것과 shared expert를 따로 두는 것을 함께 쓴다. 논문은 잘게 나눈 expert는 더 전문화되고, shared expert는 routed expert들이 같은 지식을 중복해서 담는 것을 줄인다고 설명한다. 반대로 Qwen3 MoE는 Qwen2.5-MoE에 있던 shared expert를 없앴다.

### 모델별 구성

| 모델 | 전체 / 활성 파라미터 | routed expert | 토큰당 routed | shared expert |
| --- | --- | --- | --- | --- |
| Mixtral 8x7B | 47B / 13B | 8 | 2 | 없음 |
| Qwen3-235B-A22B | 235B / 22B | 128 | 8 | 없음 |
| DeepSeek-V3 | 671B / 37B | 256 | 8 | 1 |
| Kimi K2 | 1T / 32B | 384 | 8 | 1 |
| Llama 4 Maverick | 400B / 17B | 128 | 1 | 1 |
| gpt-oss-120b | 116.8B / 5.1B | 128 | 4 | 보고서에 언급 없음 |
| Qwen3-Next-80B-A3B | 80B / 3B | 512 | 10 | 1 |

- DeepSeek-V3는 처음 3개 레이어를 제외한 모든 FFN을 MoE로 바꾼다. expert 하나의 중간 차원은 2,048이다.
- Llama 4는 dense 레이어와 MoE 레이어를 번갈아 둔다.
- Qwen3-30B-A3B는 전체 30B 가운데 토큰당 3B만 계산한다.

expert 사이의 부하를 고르게 하는 방법은 [[LLM MoE 라우팅 안정화]]에 정리했다.
