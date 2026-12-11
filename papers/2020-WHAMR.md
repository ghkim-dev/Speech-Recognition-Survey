# WHAMR!: Noisy and Reverberant Single-Channel Speech Separation
- **저자**: Matthew Maciejewski, Gordon Wichern, Emmett McQuinn, Jonathan Le Roux (MERL·Whisper.ai·JHU) / IEEE ICASSP 2020, pp. 696-700 (DOI 10.1109/ICASSP40776.2020.9053327, arXiv 1910.10279)
- **문제**: wsj0-2mix 기반 분리 모델은 깨끗하고 잔향 없는 조건에서만 평가돼, 실제 방에서 쓰는 장치(스마트 스피커·로봇)의 성능을 반영하지 못함
- **방법**: WHAM!(실녹음 잡음)에 합성 잔향을 더한 WHAMR!를 제안하고, TasNet 계열 분리 모델을 잡음·잔향 조건별로 평가. 잡음 제거·잔향 제거·분리를 한 모델로 할지, 단계별로 나눌지(cascade) 비교
- **데이터셋/벤치마크**: [WHAMR!](../datasets/WHAMR.md)
- **결과**: 잔향이 들어가면 잡음만 있을 때보다 분리 성능이 크게 떨어짐. 과제별로 나눈 cascade 학습이 도움이 됨. 구체 SI-SDR 수치는 원문 미확인
- **Physical AI 시사점**: 로봇 청각 앞단에서 "잡음+잔향+겹친 발화"를 한꺼번에 다뤄야 한다는 기준을 만든 데이터셋. 이후 TF-GridNet 등 분리 모델의 표준 평가 세트가 되었고, 실녹음 로봇 데이터(ARImulti-mic)와 짝지어 sim-to-real 평가에 쓰임
- **링크**: https://arxiv.org/abs/1910.10279 , https://www.merl.com/publications/TR2020-042
