---
tags:
  - type/concept
  - ai/llm
date: "2026-12-14"
---

# LLM MoE 라우팅 안정화

[[Transformer to SOTA LLM Architecture Evolution]]의 7번 항목이다. MoE에서 토큰이 일부 expert에 몰리지 않게 하는 방법을 정리한다. MoE의 기본 구조는 [[LLM FFN 구조]]에 있다.

## 부하 쏠림

라우터를 제약 없이 학습하면 소수의 expert에 토큰이 몰린다. 많이 선택된 expert가 더 많이 학습되어 점수가 더 높아지기 때문이다. 나머지 expert는 거의 학습되지 않고, expert를 여러 GPU에 나눠 둔 경우에는 일부 GPU에만 계산이 몰린다. DeepSeek-V3 논문은 이를 routing collapse라고 부른다.

## 보조 손실

$$
\mathcal{L}_{\text{Bal}} = \alpha \sum_{i=1}^{N_r} f_i P_i, \qquad
f_i = \frac{N_r}{K_r T} \sum_{t=1}^{T} \mathbf{1}\left[i \in \mathcal{T}_t\right], \qquad
P_i = \frac{1}{T} \sum_{t=1}^{T} s'_{i,t}
$$

- $N_r$, $K_r$: routed expert 수와 토큰당 선택 수다.
- $T$: 손실을 계산하는 범위의 토큰 수다.
- $f_i$: expert $i$가 실제로 선택된 비율이다. 고르게 선택되면 1이 되도록 $\frac{N_r}{K_r}$을 곱한다.
- $P_i$: 라우터가 expert $i$에 준 점수의 평균이다. $s'_{i,t}$는 토큰마다 합이 1이 되게 정규화한 점수다.
- $\alpha$: 손실의 가중치다.

$f_i$가 큰 expert일수록 $P_i$를 줄이는 방향의 그래디언트가 커서, 많이 쓰이는 expert의 점수가 낮아진다. $\alpha$가 크면 균형은 좋아지지만 모델 성능이 떨어질 수 있다.

## 계산 범위: global batch (Qwen3)

$f_i$를 어느 범위의 토큰으로 계산하느냐에 따라 제약의 강도가 달라진다. 시퀀스나 micro-batch마다 계산하면 한 시퀀스 안에서도 expert를 고르게 쓰도록 강제된다. Qwen3는 global batch 전체에서 계산하는 load balancing loss를 쓰고, 그 목적을 expert 전문화를 돕기 위해서라고 적는다. 특정 분야의 시퀀스가 일부 expert에 몰리는 것은 허용하고, 전체 배치에서만 고르게 맞춘다.

## 보조 손실 없는 균형 (DeepSeek-V3)

expert마다 편향 $b_i$를 두고, expert를 고를 때만 점수에 더한다.

$$
g'_{i,t} =
\begin{cases}
s_{i,t}, & s_{i,t} + b_i \in \mathrm{TopK}\left(\{s_{j,t} + b_j\}_{j=1}^{N_r},\, K_r\right) \\
0, & \text{그 외}
\end{cases}
$$

- $s_{i,t} + b_i$: 선택에만 쓴다.
- $s_{i,t}$: expert 출력에 곱하는 가중치는 편향 없는 원래 점수에서 만든다.

매 스텝이 끝나면 배치 전체의 부하를 보고, 많이 쓰인 expert는 $b_i$를 $\gamma$만큼 줄이고 적게 쓰인 expert는 $\gamma$만큼 늘린다. DeepSeek-V3는 처음 14.3T 토큰 동안 $\gamma = 0.001$, 마지막 500B 토큰 동안 $\gamma = 0$을 쓴다. 손실 함수에 균형 항을 넣지 않으므로 그래디언트가 모델 성능 쪽 목표와 섞이지 않는다. 한 시퀀스 안의 극단적인 쏠림만 막으려고 위의 보조 손실을 $\alpha = 0.0001$로 아주 작게 함께 쓴다.

## Node-limited routing (DeepSeek-V3)

expert가 여러 노드에 나뉘어 있으면 토큰을 다른 노드로 보내는 통신이 든다. DeepSeek-V3는 토큰 하나가 최대 4개 노드의 expert에만 가도록 제한한다.

## 라우터 노이즈

Shazeer et al. (2017)의 noisy top-k gating은 라우터 점수에 학습되는 크기의 노이즈를 더해 선택을 다양하게 한다.

$$
H(x)_i = (x W_g)_i + \epsilon_i \cdot \mathrm{Softplus}\left((x W_{\text{noise}})_i\right), \qquad \epsilon_i \sim \mathcal{N}(0, 1)
$$

Qwen3 기술 보고서에는 라우터 노이즈가 나오지 않는다. Qwen3가 명시한 균형 방법은 global batch load balancing loss다.
