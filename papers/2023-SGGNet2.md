# SGGNet²: Speech-Scene Graph Grounding Network for Speech-guided Navigation
- **저자**: Dohyun Kim, Yeseung Kim, Jaehwi Jang, Minjae Song, Woojin Choi, Daehyung Park / IEEE RO-MAN 2023 (특별 세션), arXiv 2307.07468
- **문제**: ASR이 단어를 잘못 받아쓰면 로봇이 목표 대상을 찾지 못함
- **방법**: 최종 전사만 넘기지 않고 ASR(NVIDIA NeMo)의 음성 명령 잠재 벡터를 장면 그래프 접지 네트워크에 함께 전달. 바르게 인식된 단어와 오인식 단어의 음향적 유사성을 활용
- **데이터셋**: 한국어 내비게이션 데이터(이름·규모·공개 여부 미확인)
- **결과**: 4족 보행 로봇 RBQ-3으로 음성 내비게이션 시연. 수치 미확인
- **Physical AI 시사점**: 되묻지 않고 장면 정보로 오인식을 복구하는 IEEE 계열 사례. SIFToM과 목적이 같지만 음향 표현을 직접 쓴다는 점이 다름
- **링크**: https://arxiv.org/abs/2307.07468 (웹 검색 결과로 확인)
