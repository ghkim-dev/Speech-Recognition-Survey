# When De-noising Hurts: A Systematic Study of Speech Enhancement Effects on Modern Medical ASR Systems
- **저자**: Sujal Chondhekar 외 (Eka Care) / arXiv 2512.17562, 2025-12
- **문제**: 잡음 제거가 ASR에 도움이 된다는 통념을 최신 대형 모델에서 검증하지 않음
- **방법**: MetricGAN-plus-voicebank로 잡음을 제거한 음성과 원래 잡음 음성을 4개 모델(Whisper Large-v3, Parakeet, Gemini Flash 2.0, Parrotlet-a)에 넣어 비교
- **데이터셋**: [Denoising Impact Evaluation](../datasets/Denoising-Impact-Evaluation.md)
- **결과**: 의미 기준 WER(semWER)이 40개 조합 모두에서 잡음 제거 후 나빠짐(증가폭 1.1~46.6%p). **저자 공개 CSV에서 40개 조합을 직접 대조해 확인**. 저장소 README에는 30개 조합으로 적혀 있음. 병원 배경음 10 dB 기준:

| 모델 | 잡음 그대로 semWER | 잡음 제거 후 semWER |
|---|---|---|
| Whisper Large-v3 | 8.82% | 25.83% |
| Parakeet | 10.86% | 16.79% |
| Gemini Flash 2.0 | 7.34% | 12.32% |
| Parrotlet-a | 4.22% | 9.24% |

- **해석 주의**: 잡음 제거 모델 1종, 가산 합성 잡음, SNR 10 dB 이상만 시험함. 로봇 ego-noise처럼 SNR이 더 낮은 조건이나 다채널 빔포밍에 그대로 적용할 수 없음
- **Physical AI 시사점**: 단일 채널 잡음 제거를 대형 ASR 앞에 기본으로 넣지 말고, 넣기 전과 후를 반드시 비교해야 함
- **링크**: https://arxiv.org/abs/2512.17562 (웹 검색 결과로 확인), https://github.com/eka-care/when-denoising-hurts (직접 확인)
