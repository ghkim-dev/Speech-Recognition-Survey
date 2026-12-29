# Multi-Channel Acoustic Echo Cancellation Based on Direction-of-Arrival Estimation
- **저자**: Fei Zhao, Xueliang Zhang (내몽골대), Zhong-Qiu Wang (SUSTech) / Interspeech 2025, arXiv 2505.19493
- **문제**: 다채널 에코 제거에서 공간 정보를 충분히 쓰지 못함
- **방법**: 2단계. 경량 신경망이 음원 방향을 먼저 추정하고, 그 방향 정보와 다채널 마이크 신호, 단일 채널 재생 신호를 에코 제거 신경망에 함께 입력
- **데이터셋**: 미확인
- **결과**: 기준 방법보다 우수하고 다양한 음향 환경에 일반화된다고 보고. 수치 미확인
- **Physical AI 시사점**: 로봇은 스피커 위치를 이미 알고 사용자 방향도 추정하므로 방향 단서를 얻기 쉬움. 머리가 돌아 스피커-마이크 관계가 변하는 경우는 별도 검증 필요(해석)
- **링크**: https://arxiv.org/abs/2505.19493 (웹 검색 결과로 확인)
