# On Robustness of Vision-Language-Action Model against Multi-Modal Perturbations (RobustVLA)
- **저자**: Jianing Guo 외 15명 (Beihang University 등) / ICLR 2026 (arXiv 2510.00037). 같은 약칭의 arXiv 2511.01331(강화학습 후학습)과는 다른 논문
- **문제**: VLA가 관측·행동·환경·지시 교란에 얼마나 약한지 통합 평가가 부족
- **방법**: 4개 모달리티 17종 교란으로 평가. 교란 선택을 다중 슬롯머신 문제로 보고 UCB로 가장 해로운 교란을 골라 학습
- **데이터셋/벤치마크**: LIBERO, 실제 FR5 로봇
- **결과**: 17종 교란에서 π0 대비 +12.6%p, OpenVLA 대비 +10.4%p(절대값). 실제 로봇(시연 25개)에서 π0보다 성공률 65.6% 높음(저자 보고). 행동 모달리티가 가장 취약
- **음성 관련**: 지시 잡음의 일부를 방언·특이 어순·무관한 내용이 섞인 사람 음성을 ASR에 통과시켜 만들었다는 본문 발췌가 검색됨. 해당 조건만의 수치는 미확인
- **Physical AI 시사점**: 텍스트 VLA 앞단에 ASR을 둘 때 생기는 오류를 교란으로 다룬 드문 사례
- **링크**: https://arxiv.org/abs/2510.00037 , https://iclr.cc/virtual/2026/poster/10008503 (웹 검색 결과로 확인)
