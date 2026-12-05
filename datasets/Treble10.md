# Treble10 (Treble Technologies · Hugging Face)
- **언어**: 영어 (음성 부분은 LibriSpeech test-clean/test-other 발화를 합성)
- **규모**: 실내 10곳에서 시뮬레이션한 광대역 RIR 3,000개 이상(음원-수음 위치 조합 약 3,100개). 음성 총 시간은 미확인
- **녹음 환경**: 실제 집을 본뜬 가구 배치 방 10개(욕실 2·침실 2·거실 2 등). 파동 기반(저주파)+기하 음향(고주파) 하이브리드 시뮬레이션, 32 kHz(음성 카드에 16 kHz 버전도 안내)
- **구성(6개 하위 셋)**: RIR 3종(mono, 8차 Ambisonics, 6채널 가정용 기기 배열) + 이 RIR로 미리 합성한 잔향 음성 3종(speech_mono, speech_hoa8 추정, speech_6ch)
- **Physical AI 활용 포인트**: 가정용 로봇·스마트 스피커 같은 실내 원거리 ASR의 잔향 강건성 평가와 데이터 증강. 6채널 기기 RIR로 다채널 빔포밍·잔향 제거 학습 가능. 실측 RIR(REVERB, VOiCES 등)보다 방·위치를 촘촘히 통제할 수 있는 것이 장점
- **라이선스/연구 이용**: CC BY-NC-SA 4.0(Hugging Face 데이터 카드 커밋 기준) → 연구 이용 가능, 상업 이용 불가
- **접근 방식**: 공개 (Hugging Face Hub `treble-technologies/Treble10-RIR`, `treble-technologies/Treble10-Speech`)
- **주요 사용 논문**: Mullins, Götz, Bezzam, Zheng, Nielsen, "Treble10: A high-quality dataset for far-field speech recognition, dereverberation, and enhancement", arXiv 2510.23141 (2025). 같은 회사의 후속 벤치마크 [FFASR](FFASR.md)
- **출처**: https://arxiv.org/abs/2510.23141 , https://huggingface.co/datasets/treble-technologies/Treble10-Speech , https://huggingface.co/datasets/treble-technologies/Treble10-RIR
