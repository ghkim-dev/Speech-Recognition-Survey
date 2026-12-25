# Gated Multimodal Fusion with Contrastive Learning for Turn-taking Prediction in Human-robot Dialogue
- **저자**: Jiudong Yang 외 5명 / ICASSP 2022 (IEEE), DOI 10.1109/ICASSP43922.2022.9747056, arXiv 2204.10172
- **문제**: 발화 종료와 끼어들기 상황 모두에서 차례를 넘길지 판단해야 하며 클래스 불균형이 큼
- **방법**: 음성·텍스트를 게이트로 융합하고, 비지도로 만든 부정 예에 대조 학습을 적용
- **데이터셋**: 자체 5,000건 이상의 대화. **여기서 "로봇"은 전화 자동응답(IVR)이며 물리 로봇이 아님**. 데이터 공개 여부 미확인
- **결과**: 여러 기준 모델보다 우수하다고 보고. 수치 미확인
- **Physical AI 시사점**: 발화 종료와 끼어들기를 한 모델로 처리하는 구성은 참고할 만하나, 전화 음성이라 음향 조건은 다름
- **링크**: https://arxiv.org/abs/2204.10172 (웹 검색 결과로 확인)
