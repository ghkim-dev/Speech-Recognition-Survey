# When Robots Mishear Us: Mapping the Safety Risks of Voice-Controlled Embodied AI
- **저자**: Sihan Jia, Oliver Lemon (Heriot-Watt) / 2nd Workshop on Safe AI 2026, arXiv 2608.28518
- **문제**: 체화 AI의 안전 평가는 정확한 텍스트 지시를 가정하며, 음성 인식 오류가 안전에 주는 영향은 다루지 않음
- **방법**: 조절 가능한 ASR 오류 5종을 모사해 기존 안전 벤치마크에 주입. 오류 종류는 2차 자료 기준 음향 치환, 문법 혼동, 구두점 오류, 짧은 단어 누락, 환경 잡음
- **데이터셋**: SafeAgentBench, POEX(Harmful-RLBench). 텍스트에 오류를 주입하는 방식이며 실제 음성 사용 여부는 미확인
- **결과**: ASR 오류 때문에 유해한 지시가 수락·실행되는 경우가 생김. 영향은 오류 종류와 강도에 크게 좌우됨. 자동 오류 교정은 위험을 줄이지만 항상 듣지는 않음. 수치 미확인
- **Physical AI 시사점**: WER이 같아도 위험은 다름. 로봇 ASR은 부정어·대상·방향처럼 행동을 바꾸는 단어의 오류를 따로 집계할 필요(해석)
- **링크**: https://arxiv.org/abs/2608.28518 (웹 검색 결과로 확인)
