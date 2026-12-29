# Joint NN-Supported Multichannel Reduction of Acoustic Echo, Reverberation and Noise
- **저자**: Guillaume Carbajal, Romain Serizel, Emmanuel Vincent, Eric Humbert / IEEE/ACM TASLP 28, pp. 2158–2173, 2020, arXiv 1911.08934
- **문제**: 에코·잔향·잡음이 동시에 있을 때 단계별로 따로 제거하면 서로 간섭함
- **방법**: 다채널 가우시안 틀에서 목표 음성과 잔여 신호를 함께 모델링. 신경망이 스펙트럼을 추정하고 블록 좌표 상승으로 모든 필터를 번갈아 갱신
- **데이터셋**: 스마트 스피커로 여러 상황에서 실녹음한 에코·잔향·잡음. 공개 여부 미확인(녹음 조건은 HAL 보조 문서 hal-02372431)
- **결과**: 개별 방법의 직렬 연결과, 스펙트럼 모델이 없는 통합 방법보다 전체 왜곡이 낮음. 구체 수치와 ASR 성능은 미확인
- **Physical AI 시사점**: 말하는 로봇의 세 문제를 한 목적함수로 푸는 다채널 기준 방법. 반복 계산이라 온디바이스 실시간성은 별도 확인 필요(해석)
- **링크**: https://arxiv.org/abs/1911.08934 (웹 검색 결과로 확인)
