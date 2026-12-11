# WHAMR!: 잡음+잔향 2화자 분리 데이터셋 (MERL, ICASSP 2020)
- **언어**: 영어 (WSJ0 낭독 음성)
- **규모**: wsj0-2mix와 같은 분할로 학습/검증/평가 혼합 20,000/5,000/3,000개. 2차 자료 기준 min 버전 약 30.4/7.7/4.8시간. 8kHz·16kHz, min·max 버전 (논문 대부분은 8kHz min 사용)
- **녹음 환경/특징**: WHAM!(wsj0-2mix 각 혼합에 샌프란시스코 베이 지역 카페·식당·바에서 바이노럴로 실녹음한 잡음을 하나씩 붙인 데이터)에 음원 잔향을 추가. 잔향은 pyroomacoustics로 RIR을 만들어 합성하며, 방 형태는 잡음 녹음에 쓴 바이노럴 장비 배치에 맞춤. RT60은 2차 자료 기준 0.1~1.0s 또는 0.2~1.0s 범위(문헌마다 다름). 잔향이 더 긴 변형 WHAMR_ext(RT60 1~3s)도 있음. 잔향 있는/없는 정답 음원을 모두 제공해 분리·잔향 제거·잡음 제거를 함께 평가 가능
- **Physical AI 활용 포인트**: 로봇·스마트 스피커 ASR 앞단(분리+잔향 제거)의 표준 시뮬레이션 벤치마크. ARImulti-mic 같은 실녹음 세트로 sim-to-real 차이를 잴 때 학습·비교 기준으로 자주 쓰임(Sep-TFAnet 계열 등)
- **라이선스/연구 이용**: WHAM! 잡음은 CC BY-NC 4.0(LibriMix 논문·DCASE 목록 기준). 음성 쪽은 WSJ0(LDC93S6A)가 필요하므로 혼합을 만들려면 LDC 라이선스 필요. WHAMR! 스크립트 자체의 라이선스 문구는 미확인
- **접근 방식**: 잡음·생성 스크립트는 공개 (wham.whisper.ai), 음성은 LDC 유료. 같은 잡음을 LibriSpeech와 섞은 무료 대안으로 LibriMix(Libri2Mix noisy)가 있음
- **주요 사용 논문**: [WHAMR!: Noisy and Reverberant Single-Channel Speech Separation (ICASSP 2020)](../papers/2020-WHAMR.md)
- **출처**: https://arxiv.org/abs/1910.10279 , https://www.merl.com/publications/TR2020-042 , https://arxiv.org/abs/2005.11262 , https://dcase-repo.github.io/dcase_datalist/datasets/scenes/whisper.html
