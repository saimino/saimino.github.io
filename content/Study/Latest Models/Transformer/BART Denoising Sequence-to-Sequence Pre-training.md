---
title: "BART Denoising Sequence-to-Sequence Pre-training"
date: "2026-12-14"
tags:
  - type/paper
---

paper : <https://arxiv.org/abs/1910.13461>

Lewis et al., "BART: Denoising Sequence-to-Sequence Pre-training for Natural Language Generation, Translation, and Comprehension", 2019.

## 한 줄 요약

BART는 문서를 여러 방식으로 망가뜨린 뒤 원래 문서를 복원하도록 사전학습한 인코더 디코더 Transformer다. 인코더는 BERT처럼 양방향으로 읽고, 디코더는 GPT처럼 왼쪽에서 오른쪽으로 생성한다.

## 구조

기본 Transformer의 인코더 디코더 구조를 그대로 쓰고, GPT를 따라 활성화 함수를 ReLU에서 GeLU로 바꿨다.

| 모델 | 인코더 층 | 디코더 층 | hidden |
| --- | --- | --- | --- |
| base | 6 | 6 | 768 |
| large | 12 | 12 | 1024 |

BERT와 다른 것은 두 가지다.

- 디코더의 각 층이 인코더 마지막 층에 cross-attention을 한다.
- BERT는 단어 예측 전에 FFN을 하나 더 두는데, BART는 두지 않는다.

같은 크기의 BERT보다 파라미터가 약 10% 많다.

## 사전학습 목적 함수

망가뜨린 문서 $\tilde{x}$를 인코더에 넣고, 디코더가 원래 문서 $x$를 한 토큰씩 복원한다.

$$
\mathcal{L} = -\sum_{t=1}^{|x|} \log p_\theta\left(x_t \mid x_{\lt t},\, \tilde{x}\right)
$$

- $x_{\lt t}$: 디코더가 이미 생성한 앞부분이다.
- $\tilde{x}$: 인코더 입력이다. 인코더는 이것 전체를 양방향으로 본다.
- 합: 원래 문서의 모든 토큰에 대한 음의 로그 우도를 더한다.

문서를 망가뜨리는 방식은 정해져 있지 않다. 논문이 비교한 방식은 다음과 같다.

| 방식 | 내용 |
| --- | --- |
| Token Masking | BERT처럼 무작위 토큰을 [MASK]로 바꾼다 |
| Token Deletion | 무작위 토큰을 지운다. 어느 위치가 비었는지도 모델이 찾아야 한다 |
| Text Infilling | 길이를 포아송 분포($\lambda = 3$)에서 뽑은 구간을 [MASK] 하나로 바꾼다. 길이 0인 구간은 [MASK]를 끼워 넣는 것이 된다. 구간에서 몇 개가 빠졌는지도 예측해야 한다 |
| Sentence Permutation | 마침표를 기준으로 문장 순서를 섞는다 |
| Document Rotation | 무작위 토큰에서 시작하도록 문서를 회전한다. 문서의 시작을 찾아야 한다 |

base 크기 비교에서 문장 섞기와 문서 회전은 단독으로는 성능이 낮았고, 토큰을 가리거나 지우는 방식이 필요했다. Text Infilling을 쓴 모델이 과제 전반에서 가장 고르게 좋았다.

## 미세조정

| 과제 | 방법 |
| --- | --- |
| 문장 분류 | 같은 입력을 인코더와 디코더에 넣고, 디코더 마지막 토큰의 hidden state로 분류한다. 마지막 토큰은 입력 전체를 본 상태라서 BERT의 [CLS] 역할을 한다 |
| 토큰 분류 (SQuAD 답 위치) | 문서 전체를 인코더와 디코더에 넣고 디코더 각 위치의 hidden state로 분류한다 |
| 생성 (요약, 생성형 QA) | 입력을 인코더에 넣고 디코더가 출력을 생성한다 |
| 번역 (다른 언어에서 영어로) | 인코더 임베딩 층을 새로 학습하는 인코더로 바꾸고, BART 전체를 영어 디코더처럼 쓴다. 처음에는 새 인코더와 일부만, 다음에는 전체를 학습한다 |

## 대규모 학습

- large 모델, 배치 8,000, 500,000 스텝, GPT-2와 같은 BPE 토크나이저.
- Text Infilling과 Sentence Permutation을 함께 쓰고, 문서마다 토큰의 30%를 가리고 모든 문장을 섞는다.
- RoBERTa와 같은 160GB 규모의 뉴스, 책, 이야기, 웹 텍스트로 학습한다.

결과는 SQuAD와 GLUE에서 같은 자원으로 학습한 RoBERTa와 비슷하고, 요약에서는 XSum 기준 이전 최고 결과보다 ROUGE가 약 6 높다.

## GPT, BERT와 비교

| 모델 | 구조 | 사전학습 |
| --- | --- | --- |
| BERT | 인코더 | 가린 토큰 예측 |
| GPT | 디코더 | 다음 토큰 예측 |
| BART | 인코더 + 디코더 | 망가뜨린 문서 복원 |

BART는 이해(분류)와 생성을 한 모델로 모두 잘하는 것을 목표로 했다. 입력과 출력의 길이가 달라도 되므로 요약처럼 입력을 고쳐 쓰는 과제에 맞는다.

## 연결

- [[Attention Is All You Need (Attention Mechanism & Transformers)]]
- [[Improving Language Understanding by Generative Pre-Training (GPT1)]]
- [[트랜스포머]]
