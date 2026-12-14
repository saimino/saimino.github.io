---
tags:
  - type/concept
  - ai/llm
date: "2026-12-14"
---

# LLM Normalization

[[Transformer to SOTA LLM Architecture Evolution]]의 4번 항목이다. 정규화 함수가 LayerNorm에서 RMSNorm으로 바뀐 것과, 정규화를 놓는 위치를 정리한다.

## RMSNorm

$$
\text{RMSNorm}(x) = \frac{x}{\sqrt{\frac{1}{d}\sum_{i=1}^{d} x_i^2 + \epsilon}} \odot g
$$

- 분모: 성분 제곱의 평균에 제곱근을 씌운 값이다. 벡터의 크기를 1 근처로 맞춘다.
- $\epsilon$: 분모가 0이 되는 것을 막는 작은 수다.
- $g$: 성분마다 학습되는 배율이다.

LayerNorm과 비교하면 평균을 빼는 연산과 이동 파라미터가 없다. $x = (3, 4)$면 $\sqrt{(9 + 16)/2} = 3.54$로 나눠 $(0.85, 1.13)$이 된다.

## Pre-Norm

$$
\text{Post-Norm:}\quad x_{l+1} = \mathrm{Norm}\left(x_l + F(x_l)\right), \qquad
\text{Pre-Norm:}\quad x_{l+1} = x_l + F\left(\mathrm{Norm}(x_l)\right)
$$

- $F$: 어텐션 또는 FFN이다.

Pre-Norm에서는 $x_l$이 정규화를 거치지 않고 다음 레이어로 그대로 더해진다. 미분하면 $\frac{\partial x_{l+1}}{\partial x_l} = I + \frac{\partial F}{\partial x_l}$이므로, 레이어가 많아도 항등 행렬 $I$를 통해 그래디언트가 앞쪽 레이어까지 전달된다. Post-Norm은 깊어지면 학습률 warmup 없이 학습하기 어렵다.

## Pre-Norm과 Post-Norm을 함께 쓰는 구조 (Gemma 2, Gemma 3)

Gemma 2는 각 서브레이어의 입력과 출력을 모두 RMSNorm으로 정규화하고, Gemma 3도 이를 유지한다.

$$
x_{l+1} = x_l + \mathrm{Norm}_{\text{post}}\left(F\left(\mathrm{Norm}_{\text{pre}}(x_l)\right)\right)
$$

$F$의 출력을 residual에 더하기 전에 한 번 더 정규화하므로, 레이어 하나가 residual에 더하는 값의 크기가 제한된다. residual 경로 자체는 정규화하지 않으므로 Pre-Norm의 그래디언트 경로는 그대로 남는다.

## Qwen3-Next

Qwen3-Next 모델 카드는 사전학습과 후학습의 안정성을 위한 변경으로 zero-centered, weight-decayed layernorm을 든다. 카드에는 그 이상의 설명이 없다.
