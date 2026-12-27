# Multimodal Voice Activity Projection for Social Robot Mediation: Expected Behavior and Deployment Constraints
- **저자**: Antonio Cano, Guillermo Pérez, Luis Merino, Randy Gomez / arXiv 2609.28317 (2026-09)
- **문제**: 차례 예측 모델을 중재 로봇에 실제로 탑재할 때의 출력 형식과 제약이 정리되지 않음
- **방법**: 사전학습 시청각 인코더 + LoRA + 화자 간 어텐션 구조의 MM-VAP을 로봇의 상태 인식 층으로 두고, 예측된 미래 발화에서 사건을 zero-shot으로 추론. 로봇 쪽 출력 인터페이스 정의
- **데이터셋**: 이 논문의 사용 데이터는 미확인. 전작은 [NoXi](../datasets/NoXi.md), NoXi+J, Haru EDR 사용
- **결과**: 정량 결과 미확인. 탑재 제약으로 실시간 추론, 전처리 지연, 모달리티 동기화, 입력 품질 감시를 제시
- **Physical AI 시사점**: 모델 정확도보다 전처리 지연과 동기화가 실제 병목이 될 수 있음을 짚은 배치 관점 논문. [전작 (RO-MAN 2026)](2026-Multimodal-VAP-Social-Robots.md)의 후속이며 전작 코드는 MIT로 공개
- **링크**: https://arxiv.org/abs/2609.28317 (웹 검색 결과로 확인), https://github.com/acano15/MM-VAP
