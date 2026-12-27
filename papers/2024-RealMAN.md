# RealMAN: A Real-Recorded and Annotated Microphone Array Dataset for Dynamic Speech Enhancement and Localization
- **저자**: Bing Yang, Changsheng Quan, Yabo Wang, Pengyu Wang, Yujie Yang, Ying Fang, Nian Shao, Hui Bu, Xin Xu, Xiaofei Li / NeurIPS 2024 Datasets and Benchmarks, arXiv 2406.19959
- **문제**: 다채널 음성 향상·위치 추정 모델은 대부분 시뮬레이션으로 학습해 실환경에서 성능이 떨어짐
- **방법**: 32채널 어레이로 32개 장면을 실녹음하고 직접음·위치를 주석. 부분 어레이로 배치가 달라도 동작하는 모델 학습 지원
- **데이터셋**: [RealMAN](../datasets/RealMAN.md)
- **결과**: 시뮬레이션 데이터로 학습한 경우보다 향상·위치 추정 성능이 좋음. 수치 미확인
- **Physical AI 시사점**: 이동 화자를 상대하는 로봇의 다채널 전단에 실녹음 학습이 유리하다는 근거
- **링크**: https://arxiv.org/abs/2406.19959 , https://github.com/Audio-WestlakeU/RealMAN
