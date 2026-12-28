# A Near-Real-Time Processing Ego Speech Filtering Pipeline Designed for Speech Interruption During Human-Robot Interaction
- **저자**: Yue Li, Florian A. Kunneman, Koen V. Hindriks / IEEE RO-MAN 2024, pp. 1370-1377, arXiv 2405.13477
- **문제**: 소셜 로봇은 말하는 동안 마이크를 끄는 것이 보통이라 사용자가 끼어들 수 없음. 스피커가 마이크와 가까워 로봇 음성이 사람 음성보다 훨씬 큼
- **방법**: CNN과 스펙트럼 차감을 결합해 로봇 내장 단일 채널 마이크에서 겹친 사람 음성을 추출. 로봇의 TTS 출력을 학습 데이터로 사용
- **데이터셋**: 자체(공개 여부 미확인)
- **결과**: 참가자가 로봇을 끊는 상황에서 1초 단위 스트리밍 버퍼로 사람 음성을 추출. WER 수치 미확인
- **Physical AI 시사점**: 하드웨어를 바꾸지 않고 끼어들기를 허용하는 방법. 다만 1초 버퍼는 즉시 정지가 필요한 명령에는 길 수 있음(해석)
- **관련**: [선행 연구(2403.02918)](2024-Pepper-Ego-Speech-Filtering.md), [후속 연구(2409.06274)](2024-Spectral-Oversubtraction-Ego-Speech.md)
- **링크**: https://arxiv.org/abs/2405.13477 (웹 검색 결과로 확인)
