# DuplexWorld-Omni
- **언어**: 미확인
- **규모**: 3단계로 된 과제 360개, 시뮬레이션 환경 5종. 논문의 평가는 시스템 9종, 실시간 1,133시간
- **환경/특징**: 컴퓨터 사용, 스마트홈, Minecraft, 보행 내비게이션, 차량 내 보조. 영상과 음성을 실시간으로 흘려보내고, 에이전트의 도구 실행이 이후 장면을 바꿈
- **Physical AI 활용 포인트**: 스마트홈·보행·차량 과제가 로봇·차량 음성 인터페이스와 직접 겹침. 말하고 들으면서 행동까지 해야 하는 폐루프 평가. 시뮬레이션이라 실제 마이크·잔향·ego-noise는 다루지 않는 것으로 보임(미확인)
- **차량 과제(README 확인)**: 45개(쉬움 13·중간 17·어려움 15). 샌프란시스코·오클랜드 공개 지도 기반 도로에서 운전자가 길 안내, 차량 제어, 주차를 차례로 요청. 라디오 광고나 차 밖 목소리처럼 무시해야 할 소리도 나옴. 사용자 음성은 합성음(ElevenLabs)
- **라이선스/연구 이용**: 자체 코드 MIT. 포함된 지도·3D·미디어는 CC0/CC BY/CC BY-SA/ODbL 등 개별 조건. Hugging Face 녹음 데이터의 라이선스는 미확인
- **접근 방식**: 공개 — GitHub(duplexworld/duplexworld-benchmark), Hugging Face(CentificResearchLab/duplex-world-omni)
- **주요 사용 논문**: [DuplexWorld-Omni (arXiv 2026)](../papers/2026-DuplexWorld-Omni.md)
- **출처**: https://arxiv.org/abs/2612.14354 , https://github.com/duplexworld/duplexworld-benchmark (2026-12-30 README·LICENSE 직접 확인)
