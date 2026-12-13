# Libri-adhoc40: A dataset collected from synchronized ad-hoc microphone arrays
- **저자**: Shanzheng Guan, Xiao-Lei Zhang 외 (Northwestern Polytechnical University, 전체 저자 목록 미확인) / arXiv 2103.15118 (2021-03 제출), IEEE 학회 게재(IEEE Xplore 9689376, 2021-12 개최). 학회명은 미확인(ASRU 2021 또는 APSIPA 2021로 추정되나 확인 못 함)
- **문제**: 분산 마이크 배열 연구는 대부분 시뮬레이션 데이터에 의존하고, 기존 실녹음은 장치 간 동기화가 되어 있지 않아 이론·모델 비교가 어려움
- **방법**: 사무실에 동기화된 노드 40개를 배치해 LibriSpeech 재생음을 녹음하고 무향실 정답 신호를 함께 녹음. 시뮬레이션·준실제(semi-real) 데이터로 학습한 다장치 ASR(채널 선택 포함)을 10·25·40채널에서 비교
- **결과**: Scaling Sparsemax 채널 선택 모델은 실데이터 학습 조건에서 채널을 10→40개로 늘리면 WER이 상대 46.6% 감소. 단일 채널 Conformer는 가장 가까운 채널 기준 평균 WER이 스피커 위치에 따라 약 9%~29%로 크게 달라짐(검색 요약 기준). Table 2 전체 수치는 미확인
- **데이터셋**: [Libri-adhoc40](../datasets/Libri-adhoc40.md), LibriSpeech
- **Physical AI 시사점**: 마이크 수를 늘리고 좋은 채널을 고르는 것만으로 원거리 오류가 크게 줄어듦. 집 안 여러 기기·로봇의 마이크를 협력시키는 구조의 근거이며, 화자 위치에 따른 성능 편차가 커서 로봇이 화자 쪽으로 이동하는 능동 청취의 필요성도 보여 줌
- **링크**: https://arxiv.org/abs/2103.15118 , https://github.com/ISmallFish/Libri-adhoc40
