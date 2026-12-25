# Training Intelligent Voice Assistant Wakeup with Controllable Synthetic Conversations
- **저자**: TCL Research Europe, 바르샤바대(개별 저자 미확인) / arXiv 2609.27037, 2026
- **문제**: 호출어를 반복하지 않고 맥락으로 활성화되는 비서를 학습할 공개 자료 부족
- **방법**: 제어 가능한 합성 대화 생성 파이프라인으로 Whisper·Zipformer 기반 모델 학습
- **데이터셋**: [Intelligent Wakeup](../datasets/Intelligent-Wakeup.md)
- **결과**: 인코더별 F1: Whisper-base 0.894, Zipformer-small 0.889, Whisper-small 0.885, AudioSet 사전학습 Zipformer 0.797. 기준 모델 gpt-realtime-mini는 F1 0.179, 시간당 오수락 516.6회. 합성 데이터 기준 수치임. 자연스러움 평가에서 합성 시나리오는 그럴듯하지만 실녹음과 큰 차이가 남는다고 저자들이 밝힘
- **Physical AI 시사점**: 데이터·코드·모델이 모두 공개되어 재현 가능한 출발점. 로봇 적용에는 실제 음향·ego-noise 증강이 필요
- **링크**: https://arxiv.org/abs/2609.27037 (웹 검색 결과로 확인)
