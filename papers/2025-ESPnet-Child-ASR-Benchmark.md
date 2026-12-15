# Benchmarking Training Paradigms, Dataset Composition, and Model Scaling for Child ASR in ESPnet
- **저자**: Anyu Ying, Natarajan Balaji Shankar, Chyi-Jiunn Lin, Mohan Shi, Pu Wang, Hye-jin Shim 외 / WOCCI 2025 (Interspeech 2025 위성 워크숍, pp. 6–10), arXiv 2508.16576
- **문제**: 아동 ASR에서 성인 음성으로 사전학습한 SSL·음성 기반 모델을 미세조정하는 방식이 최선인지, 데이터 구성·모델 규모가 어떤 영향을 주는지 재현 가능한 공개 벤치마크가 부족
- **방법**: ESPnet 기반으로 flat-start(아동 데이터만으로 처음부터 학습, 12층 E-Branchformer CTC)와 SSL(WavLM 등)·OWSM 미세조정을 비교. 데이터: MyST 약 179시간(8~10세) + OGI(CSLU Kids) Script·Spontaneous 약 100시간(5~15세). Whisper-large-v2 기준 WER>50% 발화, 0.5~30초 범위 밖, 3단어 미만 발화 제거. 단일 코퍼스·통합 학습 비교
- **결과**: SSL 표현이 성인 음성 쪽으로 편향되어 있고, 아동 음성 flat-start 학습이 이 편향을 줄임. 모델 규모는 약 1B 파라미터까지 성능이 오르다 이후 정체. 코퍼스별 세부 WER 표는 원문 미확인
- **데이터셋**: [MyST](../datasets/MyST.md), [CSLU Kids (OGI)](../datasets/CSLU-Kids.md)
- **Physical AI 시사점**: 소셜·교육 로봇의 아동 ASR을 만들 때 "큰 성인 모델 미세조정"만이 답은 아님을 보여줌. 1B 근처에서 성능이 포화하므로 엣지 로봇 배치에서는 더 작은 모델+아동 데이터 flat-start가 비용 대비 유리할 수 있음. 공개 레시피라 12-13 JIBO Kids(같은 UCLA 그룹의 Shankar 참여)·12-14 OCSC를 평가셋으로 추가하는 확장이 쉬움
- **링크**: https://arxiv.org/abs/2508.16576
