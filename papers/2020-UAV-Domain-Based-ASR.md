# Unmanned Aerial Vehicle Control through Domain-Based Automatic Speech Recognition
- **저자**: Ruben Contreras, Angel Ayala, Francisco Cruz / Computers 9(3):75, 2020 (arXiv 2009.04215)
- **문제**: 범용 클라우드 음성 인식 결과를 드론 동작으로 바로 쓰면 오류가 많음
- **방법**: 클라우드 인식 결과를 48개 명령 사전과 음소 단위로 비교해 가장 가까운 명령으로 보정. 시뮬레이션 드론으로 평가
- **데이터셋**: 자체 수집(영어·스페인어). 규모·공개 여부 미확인
- **결과**: 원음 입력 정확도 영어 74.81% → 93.33%, 스페인어 97.04% → 100.00%
- **Physical AI 시사점**: 인식기를 다시 학습하지 않고도 쓸 수 있는 단순한 기준선. 다만 가장 가까운 명령으로 맞추는 방식은 명령이 아닌 말도 명령으로 바꿀 수 있어 거부 기준이 함께 필요(해석)
- **링크**: https://arxiv.org/abs/2009.04215 , https://doi.org/10.3390/computers9030075 (웹 검색 결과로 확인)
