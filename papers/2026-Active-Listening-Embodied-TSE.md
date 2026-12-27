# Active Listening: Learning to Move for Embodied Target Speech Extraction
- **저자**: Yuanhang Qian, Hanchen Pei, Hao Zhang, Gongping Huang / arXiv 2612.18140 (2026-12)
- **문제**: 목표 화자 추출은 보통 마이크 위치가 고정되어 있다고 가정하지만, 로봇은 더 잘 들리는 위치로 움직일 수 있음
- **방법**: 마이크 어레이의 자세 제어를 인과적 순차 의사결정으로 정식화(AL-PPO). 전문가 행동 모방 후 PPO로 미세조정, 이산 이동 행동 선택
- **데이터셋**: 미확인
- **결과**: 같은 녹음 시간 조건에서 고정 어레이보다 추출 음질이 높다고 보고. 수치와 시뮬레이션 여부 미확인
- **Physical AI 시사점**: 이동 능력을 음성 전처리의 일부로 쓰는 접근. 이동하면 ego-noise도 늘어나므로 그 손익 평가가 관건(해석)
- **링크**: https://arxiv.org/abs/2612.18140 (제3자 요약 페이지로만 확인, 원문 대조 필요)
