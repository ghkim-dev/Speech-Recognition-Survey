# Building and Evaluation of a Real Room Impulse Response Dataset
- **저자**: Igor Szöke, Miroslav Skácel, Ladislav Mošner, Jakub Paliesek, Jan Černocký (Brno 공대 BUT Speech@FIT) / IEEE Journal of Selected Topics in Signal Processing, vol. 13, no. 4, pp. 863-876, 2019 (DOI 10.1109/JSTSP.2019.2917582), arXiv 1811.06795
- **문제**: 원거리 ASR 학습용 데이터 증강은 대부분 합성 RIR에 의존하며, 실측 RIR을 체계적으로 모아 ASR에서 검증한 공개 세트가 부족함
- **방법**: 실제 방 8곳에서 RIR·배경 잡음을 측정하고 LibriSpeech·HUB5·NIST SRE 음성을 재녹음한 BUT ReverbDB를 구축. 실측 RIR과 합성 RIR로 ASR 학습 데이터를 증강하는 두 갈래 실험으로 검증
- **결과**: 대상 환경에 맞게 골라 쓴 실측 RIR은 대량의 합성 RIR과 비슷한 성능을 내고, 두 종류를 합치면 가장 좋은 ASR 결과를 얻음(초록 기준). 구체적인 WER 수치는 원문 확인 못 함 → 미확인
- **데이터셋**: [BUT ReverbDB](../datasets/BUT-ReverbDB.md), LibriSpeech, HUB5 2000, NIST SRE 2010
- **Physical AI 시사점**: 로봇이 동작할 공간에서 RIR 몇 개만 실측해도 대량 합성 RIR 수준의 증강 효과를 기대할 수 있다는 근거. 배치 현장 맞춤형 원거리 ASR 적응 절차에 바로 쓸 수 있음
- **링크**: https://arxiv.org/abs/1811.06795 , https://www.fit.vut.cz/research/publication/11982
