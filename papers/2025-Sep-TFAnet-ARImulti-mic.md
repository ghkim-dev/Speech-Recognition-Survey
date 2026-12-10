# Single-microphone speaker separation and voice activity detection in noisy and reverberant environments
- **저자**: Renana Opochinsky, Mordehay Moradi, Sharon Gannot (Bar-Ilan Univ.) / EURASIP Journal on Audio, Speech, and Music Processing 2025, article 18 (arXiv 2401.03448, 2024년 1월 초판)
- **문제**: 시뮬레이션 데이터로 학습한 분리 네트워크는 잡음·잔향이 있는 실제 녹음에서 성능이 크게 떨어짐
- **방법**: TCN 기반 단일 마이크 화자 분리 네트워크 Sep-TFAnet, 그리고 분리 네트워크 안에 VAD를 넣은 변형 Sep-TFAnetVAD
- **데이터셋/벤치마크**: 시뮬레이션 잡음·잔향 혼합으로 학습하고, 실제 환경 일반화 평가용으로 [ARImulti-mic](../datasets/ARImulti-mic.md)(ARI 휴머노이드 탑재 ReSpeaker 4-mic, RT60 350/600ms, 1m/2m) 공개
- **결과**: 2차 자료 기준 ARImulti-mic에서 기존 SOTA 모델과 비슷하거나 더 좋은 성능. 구체적인 SI-SDR 수치와 거리별 결과는 미확인
- **Physical AI 시사점**: 로봇 몸체에 들어간 저가 마이크 어레이로 녹음한 실데이터를 공개해, 로봇 청각 분리/VAD의 sim-to-real 차이를 측정할 수 있게 함. 다화자 환경에서 로봇 ASR 앞단(분리+VAD)을 하나로 묶는 방향
- **링크**: https://link.springer.com/article/10.1186/s13636-025-00404-7 , https://arxiv.org/abs/2401.03448 , https://dblp.org/rec/journals/ejasmp/OpochinskyMG25
