# LibriMix: LibriSpeech 기반 잡음 다화자 분리 데이터셋 (arXiv 2020)
- **언어**: 영어 (LibriSpeech clean 부분 낭독 음성)
- **규모**: 논문 표 기준(16kHz, max 모드) Libri2Mix train-360 50,800개(212시간), train-100 13,900개(58시간), dev·test 각 3,000개(각 11시간). Libri3Mix train-360 146시간, train-100 40시간. 기본 설정으로 전부 생성하면 Libri2Mix 약 430GB, Libri3Mix 약 332GB (GitHub README)
- **녹음 환경/특징**: LibriSpeech 화자 2~3명을 섞고 WHAM! 실녹음 환경 잡음(카페·식당·바)을 더함. 8kHz/16kHz, min/max 모드, mix_clean(음성만)·mix_both(음성+잡음)·mix_single(1화자+잡음) 선택 가능. 잔향은 없음. 겹침이 적은 대화형 변형 SparseLibriMix가 따로 공개됨
- **Physical AI 활용 포인트**: WSJ0 없이 만들 수 있는 무료 분리 학습 세트. 로봇·스마트 스피커 ASR 앞단(분리·잡음 제거)을 학습한 뒤 ARImulti-mic·LibriCSS 같은 실녹음 세트로 일반화를 확인하는 조합에 쓰기 좋음. 잔향이 없으므로 로봇 실내 환경에는 RIR(예: RIR-Mega, Treble10)을 추가로 합성해야 함
- **라이선스/연구 이용**: 생성 스크립트는 MIT(GitHub LICENSE 파일 확인). 음성 원천 LibriSpeech는 CC BY 4.0(일반 정보, 이번에 원문 재확인 안 함). WHAM! 잡음은 CC BY-NC 4.0이므로 mix_both·mix_single은 사실상 비상업 연구용. 생성된 혼합 데이터 자체의 라이선스 문구는 미확인
- **접근 방식**: 공개. 데이터 파일을 배포하지 않고 스크립트(generate_librimix.sh)로 LibriSpeech와 WHAM! 잡음을 내려받아 직접 생성
- **주요 사용 논문**: [LibriMix: An Open-Source Dataset for Generalizable Speech Separation (arXiv 2005.11262)](../papers/2020-LibriMix.md)
- **출처**: https://github.com/JorisCos/LibriMix , https://arxiv.org/abs/2005.11262 , https://github.com/popcornell/SparseLibriMix
