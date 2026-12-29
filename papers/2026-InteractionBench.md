# InteractionBench: Measuring Timing, Task Accuracy, Whisper and Volume, and Grounding in Real-Time Voice Systems
- **저자**: He 외(전체 저자 미확인) / arXiv 2611.02430, 2026-11
- **문제**: 실시간 음성 시스템의 응답 시점과 과제 수행을 같은 조건에서 비교하기 어려움
- **방법**: 같은 사용자 음성을 7개 실시간 시스템에 입력해 공통 도구로 채점
- **데이터셋**: [InteractionBench](../datasets/InteractionBench.md)
- **결과**: 대부분의 과제·근거성 문항은 처리. 직렬 연결(ASR→LLM→TTS) 기준은 쉼·맞장구·끼어들기에서 부진. 한 시스템의 시점 점수는 클라이언트 측정 86%, 서버 시계 기준 56%로 측정 위치에 따라 크게 다름
- **Physical AI 시사점**: 클라우드 음성 엔진을 로봇에 붙일 때는 서버가 아니라 로봇에서 잰 지연으로 비교해야 함
- **링크**: https://arxiv.org/abs/2611.02430 (웹 검색 결과로 확인)
