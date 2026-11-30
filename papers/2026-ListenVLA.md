# Listen Before Act: Audio-Conditioned Robot Manipulation with ListenVLA
- **저자**: Jiaqi Fan, Rui Xu, Jiakun Xia, Xuyu Fan, Shuailei Ma, Yuefeng Wang, Qing Wang, Jiarui Zhang, Yili Fu, Xu Li (소속 미확인) / arXiv 2610.16313 (2026-10, 동료 심사 여부 미확인)
- **문제**: 기존 VLA는 시각+텍스트만 받아, 소리를 들어야 정할 수 있는 행동(소리 나는 쪽, 소리 종류에 따른 선택 등)을 못 함
- **방법**: GR00T N1.7 기반. 시간 축 오디오 조건화(audio modulation)와 오디오-행동 결합(audio–action binding) 학습 목표 추가. 비전-언어 백본과 CLAP 오디오 인코더는 고정하고 10만 스텝 미세조정(CLAP 사용은 검색 요약 1건 기준)
- **데이터셋/벤치마크**: 자체 [LIBERO-Audio](../datasets/LIBERO-Audio.md)(8과제, 960 시연), 실제 로봇 3과제
- **결과**: LIBERO-Audio 평균 성공률 66.25% vs HEAR 33.00%, ManiWAV 13.25%, 8과제 중 7개 최고. 오디오를 바꾸면 행동이 바뀌는 반면 오디오 없는 GR00T는 그대로(오디오를 실제로 사용함을 확인). 실제 로봇 3과제는 과제별 미세조정 후 수행. 절제 실험 수치는 확인 못 함
- **Physical AI 시사점**: 11-29에 정리한 음성 VLA(VLAS→ELLSA·RoboOmni)와 달리 "음성 명령"이 아니라 "환경 소리"를 행동 근거로 씀. 음성과 환경음을 한 VLA에서 함께 다루는 쪽으로 갈 가능성. 로봇 자기 잡음 아래에서의 평가는 없음
- **링크**: https://arxiv.org/abs/2610.16313 , https://github.com/wentaoL86/Embodied-Audio/pull/16 (제3자 목록)
