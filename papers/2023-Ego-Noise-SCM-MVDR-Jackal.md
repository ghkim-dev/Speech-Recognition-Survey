# Ego-noise Reduction of a Mobile Robot Using Noise Spatial Covariance Matrix Learning and Minimum Variance Distortionless Response
- **저자**: Lagacé, Ferland, Grondin / IEEE/RSJ IROS 2023, pp. 3533–3538, DOI 10.1109/IROS55552.2023.10342193, arXiv 2303.00829
- **문제**: 이동 로봇의 구동 잡음이 음성 인식과 소리 이벤트 검출을 떨어뜨림
- **방법**: 약 90초의 보정 녹음으로 잡음 공분산 행렬 사전을 만들고, PCA로 현재 잡음에 맞는 후보를 골라 MVDR 빔포머에 적용
- **데이터셋**: 자체 녹음. Clearpath Jackal 로봇에 16마이크 어레이 탑재. 공개 여부 미확인
- **결과**: 실시간 동작. SDR 최대 10 dB 향상, 일부 경우 WER 55% 감소, 이벤트 검출 평균 정밀도 최대 0.2 향상
- **Physical AI 시사점**: 대규모 학습 데이터 없이 짧은 보정만으로 새 로봇에 적용할 수 있어 현장 배치에 유리. 보정에 없던 바닥·속도에서는 성능 확인 필요(해석)
- **링크**: https://arxiv.org/abs/2303.00829 (웹 검색 결과로 확인)
