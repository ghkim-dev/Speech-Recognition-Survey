# End-to-end Listen, Look, Speak and Act (ELLSA)
- **저자**: Siyin Wang, Wenyi Yu, Xianzhao Chen, Xiaohai Tian, Jun Zhang, Lu Lu, (Yuxuan Wang), Chao Zhang — Tsinghua / ByteDance / ICLR 2026 (arXiv 2510.16756)
- **문제**: 음성 대화와 로봇 행동을 동시에 처리하는 전이중(full-duplex) 체화 에이전트 부재
- **방법**: 시각·음성·텍스트·행동을 하나의 스트리밍 구조에서 처리하는 SA-MoE(Self-Attention Mixture-of-Experts). 입력을 계속 받으면서 발화와 행동을 병렬 생성
- **데이터셋/벤치마크**: LIBERO (음성 조건 조작)
- **결과**: LIBERO 평균 성공률 89.4%(논문 보고치). 행동 시작 시점까지 스스로 결정해야 해 텍스트 조건 VLA보다 어려운 설정
- **Physical AI 시사점**: 말하면서 행동하는 실시간 휴머노이드/서비스 로봇 인터페이스 방향
- **링크**: https://arxiv.org/abs/2510.16756 , https://proceedings.iclr.cc/paper_files/paper/2026/hash/6d8af672c0bca7a4be6f0cd0d229c05c-Abstract-Conference.html
