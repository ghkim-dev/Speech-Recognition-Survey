# Monaural Speech Enhancement on Drone via Adapter Based Transfer Learning
- **저자**: Xingyu Chen, Hanwen Bi, Wei-Ting Lai, Fei Ma / IWAENC 2024 (pp. 85–89), arXiv 2405.10022
- **문제**: 드론 모터·프로펠러 잡음 때문에 탑재 마이크 SNR이 매우 낮고, 공개 드론 잡음 데이터가 작아 모델이 과적합됨
- **방법**: 사전학습된 FRCRN(일반 음성 향상 모델)을 고정하고, 드론 잡음의 조화(harmonic) 구조를 고려한 주파수 영역 bottleneck adapter(및 attention 블록)만 학습
- **데이터셋**: 드론 잡음 데이터 사용(구체 데이터셋 이름·규모는 확인 못 함 → 미확인)
- **결과**: 드론 녹음에서 음질·명료도 향상, 전체 미세조정보다 파라미터 효율적이고 여러 드론 기종 적응에 유리(초록 기준). 정확한 PESQ/STOI 수치는 미확인
- **Physical AI 시사점**: 11-30 후보 처리. "큰 일반 모델 + 기종별 소형 어댑터" 구조는 로봇·드론마다 다른 ego-noise에 맞추는 실용적 방법. 11-25의 rotor-conditioned 드론 청각과 함께 드론 음성 처리 계열
- **링크**: https://arxiv.org/abs/2405.10022 , https://opus.cloud1.lib.uts.edu.au/handle/10453/184878
