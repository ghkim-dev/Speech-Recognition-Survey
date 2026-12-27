# Multimodal Voice Activity Projection for Turn-Taking in Social Robots with Voice-Activity-Related Pretrained Encoders
- **저자**: Antonio Cano, Guillermo Pérez, Luis Merino, Randy Gomez / RO-MAN 2026 (IEEE) 채택, arXiv 2607.07294
- **문제**: 음성만으로는 다음 화자 예측이 불충분한 사회 로봇 상황
- **방법**: 사전학습 음성-영상 인코더를 LoRA로 적응하고 화자 간 어텐션과 256상태 출력에 대한 의미 일관성 손실을 추가
- **데이터셋**: [NoXi, NoXi+J](../datasets/NoXi.md), Haru EDR(영어, 공개 여부 미확인)
- **결과**: 일부 차례 교환 사건에서 기준 모델보다 개선. 수치 미확인
- **Physical AI 시사점**: 로봇 카메라를 함께 쓰는 차례 예측. 중재 로봇 Haru 상황에서 추가 평가
- **링크**: https://arxiv.org/abs/2607.07294 (웹 검색 결과로 확인), https://github.com/acano15/MM-VAP (코드 MIT)
