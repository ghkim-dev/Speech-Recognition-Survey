# Modality Dropout for Multimodal Device Directed Speech Detection using Verbal and Non-Verbal Features
- **저자**: Apple 연구진(개별 저자 미확인) / arXiv 2310.15261 (2023-10). 학회 게재 여부 미확인
- **문제**: 운율 등 일부 입력이 추론 시점에 빠져도 견디는 기기 지향 발화 검출
- **방법**: 언어 단서와 운율 단서의 점수·임베딩 융합, 학습 시 모달리티 드롭아웃
- **데이터셋**: 다자 영어 자료(약 1,300명·약 530시간으로 검색됨). 공개 여부 미확인
- **결과**: 운율 추가로 고정 동작점에서 오수락(FA) 최대 8.5% 감소. 입력 누락 조건에서는 드롭아웃으로 FA 7.4% 추가 개선
- **Physical AI 시사점**: 센서가 가려지거나 고장 나는 로봇에서 입력 누락을 학습 때 미리 반영하는 방법으로 참고할 만함
- **링크**: https://arxiv.org/abs/2310.15261 , https://machinelearning.apple.com/research/modality-dropout (웹 검색 결과로 확인)
