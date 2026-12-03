# IEEE SLT 2021 Alpha-mini Speech Challenge: Open Datasets, Tracks, Rules and Baselines
- **저자**: Fu, Yao, He 외(전체 저자 명단 미확인. 조직위원: Youjun Xiong, Lei Xie, Huan Tan, Dongyan Huang, Jean-Marc Odobez, Petr Motlicek, Weipeng He 등 — UBTECH, 서북공업대 NWPU, Idiap) / IEEE SLT 2021, arXiv 2011.02198
- **문제**: 휴머노이드 로봇에서 웨이크워드 검출과 음원 위치 추정은 로봇 자체 에코(자기 발화 재생)·관절 기계 잡음·원거리 잔향 때문에 어렵지만, 로봇 마이크로 녹음한 공개 데이터가 거의 없음
- **방법**: UBTECH Alpha-mini(4마이크 어레이)로 녹음한 KWS·SSL 데이터 공개와 두 트랙 챌린지 운영. 학습은 단일 채널 키워드·음성·잡음·에코(로봇 녹음 에코·기계 잡음 포함), 개발/평가는 스피커 재생 후 로봇 어레이 재녹음(2~4 m, 방 2~3곳)
- **베이스라인**: KWS는 DeepKWS 모델과 Hi-Mia Kaldi 레시피 기반 keyword-filler 두 가지, SSL은 가장 가까운 음원의 방향을 음성/잡음 여부에 따라 one-hot 목표로 학습하는 신경망. 코드: GitHub nwpuaslp/ASC_baseline
- **데이터셋**: [Alpha-mini ASC](../datasets/Alpha-mini-ASC.md)
- **결과**: 논문은 잡음보다 에코(로봇 자기 발화)가 KWS에 더 큰 난제라고 보고. FRR/FAR·SSL 정확도 수치는 표를 직접 확인하지 못해 미확인
- **Physical AI 시사점**: 로봇이 말하는 중에도 사용자의 호출어를 들어야 하는 barge-in 상황을 데이터 수준에서 다룬 챌린지. Pepper 자기 발화 제거([2024-Pepper-Ego-Speech-Filtering](2024-Pepper-Ego-Speech-Filtering.md)), NAO ego-noise 제거([2023-Partially-Adaptive-Ego-Noise-Reduction](2023-Partially-Adaptive-Ego-Noise-Reduction.md))와 같은 문제를 KWS·SSL 쪽에서 본 것
- **링크**: https://arxiv.org/abs/2011.02198 , https://www.idiap.ch/~odobez/publications/FuYaoHeEtAl-SLT2021.pdf , https://github.com/nwpuaslp/ASC_baseline
