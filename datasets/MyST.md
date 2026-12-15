# MyST – My Science Tutor Children's Conversational Speech (LDC2021S05)
- **언어**: 영어 (미국 초등 3~5학년, 대략 8~10세)
- **규모**: LDC 카탈로그 기준 약 470시간, 학생 1,371명, 8개 과학 단원. 출처별 수치가 다름: LREC-COLING 2024 논문 약 400시간·약 23만 발화, arXiv 프리프린트 393시간, 2021년 논문 499시간·244,069발화. 전사된 분량은 약 197시간(Kid-Whisper 기준), 필터링 후 학습셋 약 179시간(WER>50%·길이 0.5~30초 외 제거, ESPnet 벤치마크·Kid-Whisper 공통)
- **녹음 환경/특징**: 학생이 가상 과학 튜터(Marni)와 음성으로 대화하는 지능형 튜터링 시스템 세션(교실·학교 환경). 자발적 설명 발화 중심, 전사·발음 사전 포함. 공식 train/dev/test 분할 제공(화자 비중복). 마이크 종류·샘플링 레이트는 미확인
- **Physical AI 활용 포인트**: 현재 공개된 아동 대화 음성 중 최대 규모. 12-13 JIBO Kids·12-14 OCSC처럼 로봇 녹음 세트는 수~수십 시간 수준이라, MyST로 아동 음향 모델을 사전 적응한 뒤 로봇 상호작용 세트로 평가·미세조정하는 구성이 현실적. 다만 튜터 대화(헤드셋/근접 추정) → 로봇 원거리 마이크 간 채널 불일치는 별도 검증 필요
- **라이선스/연구 이용**: 저자 측 설명은 비상업 연구용 무료(크리에이티브 커먼즈 라이선스, 정확한 CC 종류 미확인), 상업 이용은 Boulder Learning 통해 별도 라이선스. LDC 배포본은 "MyST Children's Conversational Speech Agreement"(비회원도 신청 가능, 비용 미확인)
- **접근 방식**: LDC(LDC2021S05) / 저자 측 무료 배포 경로는 미확인
- **주요 사용 논문**: [MyST – A Large Corpus of Children's Conversational Speech (LREC-COLING 2024)](../papers/2024-MyST-Corpus.md), [Child ASR in ESPnet 벤치마크 (WOCCI 2025)](../papers/2025-ESPnet-Child-ASR-Benchmark.md), Kid-Whisper (arXiv 2309.07927: Whisper-Small 13.93→9.11%, Medium 13.23→8.61% WER)
- **출처**: https://catalog.ldc.upenn.edu/LDC2021S05 , https://aclanthology.org/2024.lrec-main.1052/ , https://arxiv.org/abs/2309.13347 , https://arxiv.org/pdf/2309.07927
