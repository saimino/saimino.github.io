---
title: "MIDILM"
date: "2026-12-14"
tags:
  - type/project
---

# MIDILM: A Dual-Path Model for Controllable Text-to-MIDI Generation

Shuyu Li, 최두호, 성연식. AAAI 2026 Main Track (싱가포르, 포스터 발표). Proceedings of the AAAI Conference on Artificial Intelligence 40(28), 23160~23168.

paper : <https://doi.org/10.1609/aaai.v40i28.39483>

## 한 줄 요약

자연어 설명으로 MIDI 음악을 만드는 모델이다. 텍스트와 MIDI를 한 decoder의 self-attention에서만 섞고, FFN은 텍스트는 MLP 경로, MIDI는 MoE 경로로 나눠서 조성, 박자, 템포가 텍스트와 맞는 곡을 만든다.

## 배경

MIDI는 음악을 파형이 아니라 note on과 off, pitch, velocity, 타이밍, 악기 같은 기호 이벤트로 기록하는 형식이다. 오디오와 달리 음높이, 길이, 세기, 악기 구성, 템포, 박자를 직접 고칠 수 있다.

Text-to-MIDI는 두 조건을 함께 만족해야 한다.

- 텍스트와 의미가 맞아야 한다. 텍스트에는 "4/4" 같은 명시적인 조건과 "비 오는 날의 분위기" 같은 추상적인 의도가 섞여 있다.
- MIDI 이벤트 순서가 구조적으로 맞아야 한다. 여러 음악 요소가 정확한 시간축 위에서 맞물려야 한다.

기존 최고 모델인 Text2MIDI는 고정된 FLAN-T5 인코더로 텍스트를 읽고 cross-attention으로만 조건을 넣는다. 두 모달리티의 특징이 잘 정렬되지 않아, 출력의 박자는 대부분 4/4로, 템포는 데이터에 흔한 범위로 몰리고 조성도 자주 어긋난다.

## 구조

텍스트를 별도 인코더의 cross-attention으로 넣지 않고, MIDI 토큰 앞에 prefix로 붙여 같은 decoder에 넣는다. 다만 하나의 decoder로 합치면 텍스트와 MIDI가 같은 FFN을 공유해서 서로 간섭한다. 그래서 층마다 다음과 같이 계산한다.

$$
[\,T';\, M'\,] = [\,T;\, M\,] + \mathrm{Attn}\left(\mathrm{Norm}([\,T;\, M\,])\right)
$$

$$
T'' = T' + \mathrm{MLP}\left(\mathrm{Norm}(T')\right), \qquad M'' = M' + \mathrm{MoE}\left(\mathrm{Norm}(M')\right)
$$

- $T$, $M$: 텍스트 토큰과 MIDI 토큰의 hidden state다. 텍스트는 GPT-2로 표현을 만든 뒤 MIDI의 hidden 차원으로 사영한다.
- $[\,\cdot\,;\,\cdot\,]$: 두 시퀀스를 이어 붙인다. 텍스트가 앞에 있으므로 causal self-attention에서 모든 MIDI 토큰이 텍스트 전체를 본다.
- 텍스트 경로: dense MLP다. 텍스트 표현을 안정적으로 유지한다.
- MIDI 경로: MoE다. 텍스트와 MIDI는 attention에서만 정보를 주고받는다.

두 경로의 출력은 다음 층의 attention 전에 다시 이어 붙인다. 마지막 층에서는 MIDI 쪽 hidden state만 로짓으로 바꿔 샘플링하고, REMI+ 토큰을 MIDI 파일로 디코딩한다.

### MIDI 경로의 MoE

$$
\mathrm{MoE}(x) = \sum_{i \in \mathrm{Top2}(r(x))} g_i(x)\, E_i(x), \qquad g(x) = \mathrm{softmax}\left(r(x)_{\mathrm{Top2}}\right)
$$

- $E_i$: expert다. 층마다 8개다.
- $r(x)$: 라우터 로짓이다. 상위 2개 expert만 고르고, 고른 2개의 로짓으로 softmax를 해 가중치를 만든다.

학습하면서 expert가 나뉘어, velocity와 duration을 주로 맡는 expert가 생겼다. 토큰마다 8개 가운데 2개만 계산하므로, 늘어난 expert 용량에 비해 토큰당 연산은 적게 늘어난다.

## 학습 목적 함수

$$
\mathcal{L} = \mathcal{L}_{\text{CE}} + \lambda\, \mathcal{L}_{\text{LB}}, \qquad \lambda = 0.01
$$

- $\mathcal{L}_{\text{CE}}$: 텍스트와 앞선 MIDI 토큰으로 다음 MIDI 토큰을 예측하는 교차 엔트로피다.
- $\mathcal{L}_{\text{LB}}$: load balancing 손실이다. 정규화가 없으면 라우터가 일부 expert에만 토큰을 보낸다.

$p_i$를 expert $i$에 배정된 라우팅 가중치의 평균이라 하면($\sum_i p_i = 1$), 구현은 층마다 $\sum_i p_i^2$를 더한다. expert 수를 $N$이라 하면 $\sum_i p_i^2 = \frac{1}{N}\left(1 + \mathrm{CV}^2\right)$이므로, 이 값을 줄이는 것은 expert 사용량의 변동계수 제곱 $\mathrm{CV}^2$를 줄이는 것과 같다.

## 실험 설정

| 항목 | 값 |
| --- | --- |
| 데이터 | MidiCaps, 텍스트와 MIDI 쌍 약 168k개, 공식 9:1 분할 |
| 토크나이저 | MIDI는 REMI+, 텍스트는 GPT-2 |
| 모델 | 12층 decoder, hidden 1024, GQA (Q head 16, KV head 4), RoPE, RMSNorm |
| MoE | expert 8개, top-2 |
| 학습 | cosine 학습률 스케줄, 배치 16, 100k 스텝 |
| 비교 모델 | MuseCoco, Text2MIDI-InferAlign |

## 결과

**객관 평가.** 모든 지표에서 가장 좋았고, 가장 강한 비교 모델인 InferAlign 대비 CLAP +6.07%에서 TB +144.77%까지 올랐다.

- 템포(TB, TBT): 데이터에 흔한 템포가 아니라 텍스트에 맞는 템포를 고른다.
- 박자(CT): 비교 모델은 대부분 4/4로 몰리지만 MIDILM은 요청한 박자를 맞춘다.
- 조성(CK, CKD): 나아졌지만 여전히 가장 어려운 지표다. REMI+에 조성 토큰이 없다.
- 텍스트와 음악의 의미 일치(CLAP, CLaMP 3): 정답 MIDI보다도 높다.
- 압축률(CR): 비교 모델과 정답 사이에 있어, 불필요한 padding으로 얻은 이득이 아니다.
- 어블레이션: MoE나 모달리티 분리를 빼면 성능이 내려가고, 둘 다 빼면 가장 많이 내려간다.

**주관 평가.** 평가자 15명(음악 전공 5명, 비전공 10명)이 음악성, 일관성, 텍스트 관련성을 1~5점으로 매긴 블라인드 청취 평가다.

| 프롬프트 | MIDILM | InferAlign | MuseCoco |
| --- | --- | --- | --- |
| 테스트셋 | 3.23 | 2.49 | 2.09 |
| 자유 형식 (템포, 박자, 조성 조건 없음) | 3.34 | | |

자유 형식 프롬프트에서는 평가자가 구조보다 자연스러움과 감정을 보기 때문에 차이가 줄지만, MIDILM이 가장 높았다.

**예시.** "C major, 2/4의 느린 pop rock, strings, electric bass, drums와 함께 honky-tonk piano가 이끄는 곡"을 넣으면 67 BPM, 2/4를 유지하고 피아노가 주도하며 요청한 반주 악기가 모두 들어간다.

## 기여

- 텍스트와 MIDI를 masked self-attention에서만 공유하고 FFN을 분리한 dual-path decoder
- MIDI 구조에는 MoE, 텍스트 의미에는 MLP 경로를 써서 효율적으로 구조적인 생성
- 의미 일치와 구조 정확도 모두에서 기존 모델보다 높은 성능

## 이후

- MIDILM 기반 text-to-MIDI 서비스 CoMIDI를 Gradio와 FastAPI로 데모했다.
- 과기정통부 AI Champion Program에서 630팀 가운데 상위 100팀에 선정되었고, AI Festa 2025에 전시했다.

## 연결

- [[LLM FFN 구조]], [[LLM MoE 라우팅 안정화]], [[Mixture of LoRA Experts (MoLE)]]
