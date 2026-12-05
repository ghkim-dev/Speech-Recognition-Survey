# CI-AVSR (Cantonese In-car Audio-Visual Speech Recognition)
- **언어**: 광둥어 (영어 아님 → 참고용)
- **규모**: 4,984 샘플, 8.3시간, 차량 명령 200종, 원어민 화자 30명. 차량 잡음으로 증강한 버전은 원본의 10배
- **녹음 환경**: 차량 명령 발화의 음성+입술 영상(25 fps 프레임 제공). 카메라·마이크 사양은 미확인
- **구성**: clean train/valid/test, 잡음 증강 train/valid/test, 도메인 밖 잡음 테스트(test_noisy_ood)
- **Physical AI 활용 포인트**: 차량 실내 음성 명령 인식에서 시각(입술) 정보를 더하는 시청각 접근. 영어 차량 명령 공개 데이터가 부족한 상황에서 AVICAR·AISHELL-5와 함께 비교 기준
- **라이선스/연구 이용**: GitHub 저장소 CC0-1.0 표시(데이터에도 적용되는지는 미확인). Kaggle 데이터 이용 조건 미확인
- **접근 방식**: 공개 (Kaggle `ci-avsr` 대회 데이터 페이지, 코드 GitHub)
- **주요 사용 논문**: Dai 외, "CI-AVSR: A Cantonese Audio-Visual Speech Dataset for In-car Command Recognition", LREC 2022, pp. 6786-6793. 후속 "Kaggle Competition: Cantonese Audio-Visual Speech Recognition for In-car Commands"(arXiv 2207.02663)
- **출처**: https://arxiv.org/abs/2201.03804 , https://aclanthology.org/2022.lrec-1.731 , https://github.com/HLTCHKUST/CI-AVSR , https://www.kaggle.com/c/ci-avsr/data
