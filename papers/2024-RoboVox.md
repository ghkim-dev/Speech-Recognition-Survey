# RoboVox: A Single/Multi-channel Far-field Speaker Recognition Benchmark for a Mobile Robot
- **저자**: MohammadAmini 외 (Avignon 대학 등, 전체 저자 미확인) / LREC-COLING 2024, pp. 14152–14156
- **문제**: 로봇은 사람과 떨어져서 듣고, 자체 잡음·잔향·이동 때문에 화자 인식 성능이 떨어지지만 로봇 본체 녹음 공개 벤치마크가 없었음
- **방법**: 이동 로봇 E4에 마이크 4개(모서리 3 + 내장 1)와 근접 기준 마이크를 두고 1/2/3 m 거리에서 로봇-사람 대화를 녹음해 단일/다채널 화자 인식 벤치마크 구성
- **데이터셋**: [RoboVox](../datasets/RoboVox.md)
- **결과**: 기준 시스템 EER 등 구체 수치는 확인 못 함 → 미확인. 후속으로 IEEE SP Cup 2024 과제 데이터로 쓰임([HYU 팀](2024-SPCup2024-HYU-RoboVox.md), [등록 음성 증강](2024-RoboVox-Augmentation-Pretrained.md))
- **Physical AI 시사점**: 로봇 탑재 마이크 실녹음 데이터. 화자 인식뿐 아니라 거리별·마이크 위치별 열화 분석에 활용 가능. 프랑스어라 영어 ASR 평가에는 제약
- **링크**: https://aclanthology.org/2024.lrec-main.1234 , https://arxiv.org/abs/2409.10240
