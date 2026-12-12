# LibriMix: An Open-Source Dataset for Generalizable Speech Separation
- **저자**: Joris Cosentino, Manuel Pariente, Samuele Cornell, Antoine Deleforge, Emmanuel Vincent (Inria 등) / arXiv 2005.11262 (2020). 학회 게재 여부 미확인 (HAL hal-03354695에 등록)
- **문제**: 분리 연구의 표준인 wsj0-2mix·WHAM!은 LDC 유료 음성(WSJ0)에 묶여 있고, 여기서 학습한 Conv-TasNet이 비슷한 다른 데이터셋에서 성능이 크게 떨어진다는 보고가 있음(일반화 문제)
- **방법**: LibriSpeech 음성과 WHAM! 잡음으로 2·3화자 혼합(Libri2Mix·Libri3Mix)을 만들고, 겹침이 적은 SparseLibriMix도 함께 공개. Conv-TasNet을 train-100·train-360으로 학습해 SI-SDR 향상량으로 평가하고, WHAM!과 교차 평가
- **결과**: train-360으로 학습하면 train-100보다 좋음. 교차 데이터셋 평가에서 LibriMix로 학습한 모델의 일반화 손실이 WHAM!로 학습한 모델보다 작음(깨끗한·잡음 조건 모두). 구체적인 SI-SDR 수치는 원문 확인 못 함 → 미확인
- **데이터셋**: [LibriMix](../datasets/LibriMix.md), WHAM!, [WHAMR!](../datasets/WHAMR.md)와 비교
- **Physical AI 시사점**: 학습 데이터 규모·다양성이 앞단 분리 모델의 일반화에 직접 영향을 준다는 근거. 로봇 탑재 분리 모델을 무료 데이터로 학습할 때 출발점이 되며, 실제 로봇 환경과의 차이(잔향·자기 소음)는 별도 보강이 필요
- **링크**: https://arxiv.org/abs/2005.11262 , https://hal.science/hal-03354695
