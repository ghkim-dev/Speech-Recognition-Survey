# Self-Supervised Voice Denoising Network for Multi-Scenario Human–Robot Interaction
- **저자**: Li, Xu, Zeng, Wang (전체 이름·소속 미확인, Sheffield Hallam 저장소 공개) / Biomimetics 10(9), 603, 2025-09 (MDPI)
- **문제**: 잡음 환경의 음성 왜곡이 LLM/VLA의 음성 명령 인식 정확도를 떨어뜨리지만 기존 연구는 이 점을 다루지 않음
- **방법**: 사람 귀처럼 같은 간격으로 둔 마이크 어레이 2개(binaural 배치)로 수음, 합성 데이터와 자기지도 학습 기반 잡음 제거 네트워크로 음성 명령 품질을 높여 VLA에 안정적으로 전달
- **데이터셋**: 합성 혼합 잡음 데이터(로봇 자기 음성·팬 잡음·동시 화자 혼합 언급). 일부 데이터 공개 예정이라고 밝힘 → 공개 여부·위치 미확인
- **결과**: 정량 수치는 확인 못 함 → 미확인
- **Physical AI 시사점**: 음성 → VLA 경로에서 전처리(잡음 제거)의 필요성을 직접 다룬 사례. Speech-π0.5·VLAS 같은 음성 직접 입력 VLA와 상호 보완(앞단 향상 vs 모델 내부 강건성). MDPI 저널로 IEEE 계열 아님(보조)
- **링크**: https://www.mdpi.com/2313-7673/10/9/603 , https://shura.shu.ac.uk/36218/
