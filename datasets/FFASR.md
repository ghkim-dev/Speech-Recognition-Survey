# FFASR (Far-Field ASR Benchmark, Treble Technologies · Hugging Face)
- **언어**: 영어
- **규모**: 논문 기준 비공개 테스트 15,637 발화, 9개 조건. Hugging Face 블로그는 "무향 음성 2,000개 × 가구 배치 방 14개(20~470 m³) × SNR 3단계"로 설명 → 출처 간 수치가 달라 정확한 구성은 미확인
- **녹음 환경**: 새로 녹음한 무향(dry) 원천 음성을 Treble 고충실도 시뮬레이션 RIR로 방에 배치. 조건은 근접(dry), 원거리 고·중·저 SNR(정지 화자), 같은 SNR의 이동 화자(시간에 따라 변하는 RIR, 간섭원은 고정) 등. 실측 녹음으로 sim-to-real 차이를 재는 기준점 포함(논문 설명, 세부 미확인)
- **평가 방식**: 테스트 오디오는 공개하지 않음. Hub 모델을 Hugging Face Jobs에서 숨은 테스트셋으로 돌려 채점. 순위 지표는 근접+정지 원거리 3단계 평균 WER, 속도는 NVIDIA L4 기준 RTFx. 이동 화자 분할은 베타
- **Physical AI 활용 포인트**: 로봇·가정 기기가 마주치는 "멀리서, 잡음 속에서, 움직이며 말하는" 조건을 한 번에 한 요인씩 바꿔 ASR 모델을 비교. 근접 음성에서는 포화된 모델 간 차이가 원거리 저 SNR에서 크게 드러남(저 SNR 원거리 WER이 근접의 수 배)
- **라이선스/연구 이용**: 테스트 데이터 비공개(리더보드 제출로만 이용). 리더보드 이용 조건은 미확인
- **접근 방식**: 리더보드 제출 (Hugging Face Space `treble-technologies/ffasr`)
- **주요 사용 논문**: "FFASR: Benchmarking Far-Field Automatic Speech Recognition using High-Fidelity Simulated RIRs", arXiv 2609.38897 (2026-09, 저자 미확인)
- **출처**: https://arxiv.org/abs/2609.38897 , https://huggingface.co/spaces/treble-technologies/ffasr , https://huggingface.co/blog/ffasr-leaderboard
