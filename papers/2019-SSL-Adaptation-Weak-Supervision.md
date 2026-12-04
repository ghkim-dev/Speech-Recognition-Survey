# Adaptation of Multiple Sound Source Localization Neural Networks with Weak Supervision and Domain-Adversarial Training
- **저자**: Weipeng He, Petr Motlicek, Jean-Marc Odobez (Idiap, EPFL) / **IEEE ICASSP 2019**, Brighton, pp. 770-774 (DOI 10.1109/ICASSP.2019.8682655)
- **문제**: 로봇 다중 음원 위치 추정 신경망은 실녹음 정답(3D 위치) 수집 비용이 커서 시뮬레이션으로 학습하는데, 실제 로봇 환경과의 도메인 차이로 성능이 떨어짐
- **방법**: 두 가지 적응 방법 비교 — (1) **약지도(weak supervision)**: 실녹음의 위치 정답 없이 "음원 개수"만 알려 주고 출력 가능도의 피크 수가 맞도록 학습, (2) **도메인 적대 학습(DANN)**: 시뮬레이션/실제 구분이 안 되는 특징을 학습
- **데이터셋**: 학습은 시뮬레이션 음성 + Pepper 팬 잡음(약 100만 프레임), 적응은 [SSLR](../datasets/SSLR.md) 스피커 재생분(약 50만 프레임, 위치 정답 미사용), 평가는 SSLR 스피커·사람 화자 세트. 프레임 170 ms, 음원 0~2개, 오차 5° 이내를 정답으로 판정(포스터 기준)
- **결과**: 음원 개수만 쓰는 약지도 적응이 미적응 모델을 **유의하게 개선**, 도메인 적대 학습은 이 문제에서 **유의한 개선 없음**(초록 기준). 조건별 정확 수치는 원문 미확인
- **Physical AI 시사점**: 새 로봇·새 방에 위치 추정기를 옮길 때 "몇 명이 말하고 있었는지" 정도의 값싼 라벨만으로 적응할 수 있다는 결과. 기종 고유 잡음은 미리 학습하고 현장 차이만 적은 감독으로 맞추는 설계(12-02 메모의 NAO VAE-NMF → 드론 어댑터 흐름)와 같은 방향이며, DANN이 항상 통하지는 않는다는 부정적 결과도 실무에 유용
- **링크**: https://ieeexplore.ieee.org/abstract/document/8682655 , https://idiap.ch/~whe/publication/weak-supervision/ , https://publications.idiap.ch/publications/show/4048 , https://infoscience.epfl.ch/record/264114
