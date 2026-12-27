# Triadic Multi-party Voice Activity Projection for Turn-taking in Spoken Dialogue Systems
- **저자**: Mikey Elmers, Koji Inoue, Divesh Lala, Tatsuya Kawahara (교토대) / Interspeech 2025, arXiv 2507.07518
- **문제**: VAP는 2인 대화에만 적용되어 옴. 3인 대화로 확장한 첫 연구라고 기술
- **방법**: 화자별 분리 채널 음성으로 3인 대화 VAP 모델을 학습
- **데이터셋**: [TEIDAN](../datasets/TEIDAN.md) 일본어
- **결과**: 3인 대화로 학습한 모델이 모두 기준 모델보다 우수하고, 정확도는 대화 유형에 따라 달라짐. 수치 미확인
- **Physical AI 시사점**: 화자별 채널이 필요해 로봇에는 분리 전단이 있어야 함. 모노 입력으로 이 제약을 없앤 것이 [MuVAP](2026-MuVAP.md)
- **링크**: https://www.isca-archive.org/interspeech_2025/elmers25_interspeech.html , https://arxiv.org/abs/2507.07518 (웹 검색 결과로 확인)
