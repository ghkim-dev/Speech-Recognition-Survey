# PoCaP Corpus: A Multimodal Dataset for Smart Operating Room Speech Assistant using Interventional Radiology Workflow Analysis
- **저자**: Kubilay Can Demir, May, Schmid, Uder, Breininger, Weise, Maier, Yang / TSD 2022 (arXiv 2206.12320)
- **문제**: 수술실 음성 비서를 만들 실제 시술 음성 데이터가 없음
- **방법**: 실제 시술 31건의 음성·X선·시스템 명령을 수집하고 사전학습 모델로 인식 평가
- **데이터셋**: [PoCaP](../datasets/PoCaP.md)
- **결과**: 초록 기준 WER 11.52%. 다만 검색 결과에는 **한 모델이 코퍼스 일부에서 WER 85.80%**였다는 수치도 있어, 모델·구간에 따른 차이가 매우 큼(조건 미확인). 후속 연구(Interspeech 2024)는 음성 3채널과 X선을 결합해 시술 단계 인식 정확도 92.65%(2차 자료)
- **Physical AI 시사점**: 음성은 명령 통로이면서 작업 단계를 알려 주는 신호이기도 함
- **링크**: https://arxiv.org/abs/2206.12320 , https://arxiv.org/abs/2406.14576 (웹 검색 결과로 확인)
