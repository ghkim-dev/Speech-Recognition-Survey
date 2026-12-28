# Spectral Oversubtraction? An Approach for Speech Enhancement after Robot Ego Speech Filtering in Semi-Real-Time
- **저자**: Yue Li, Koen V. Hindriks, Florian A. Kunneman (VU Amsterdam, Utrecht Univ.) / arXiv 2409.06274 (2024-09). ICASSP 2025 투고로 표기되어 있으며 채택 여부 미확인
- **문제**: Pepper 자기 발화를 스펙트럼 차감으로 지우면 기본 주파수 대역까지 과하게 깎여 사람 말을 잘못 인식
- **방법**: 마스크 2개를 쓰는 Conformer 기반 CMGAN. 먼저 깎인 대역을 고주파 정보와 장기 특징으로 보상하고, 이어서 잡음을 제거
- **데이터셋**: 2종(학습에 없던 잡음 조건 포함), 이름·공개 여부 미확인
- **결과**: 인식 정확도가 유의하게 향상됐다고 보고. WER 수치 미확인
- **Physical AI 시사점**: 에코를 많이 지울수록 좋은 것이 아니라, 제거 뒤 음성 복원까지 ASR 기준으로 맞춰야 함
- **링크**: https://arxiv.org/abs/2409.06274 (웹 검색 결과로 확인)
