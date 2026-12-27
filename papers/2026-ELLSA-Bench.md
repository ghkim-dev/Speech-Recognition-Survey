# ELLSA-Bench: Towards Omnimodal Benchmarking of Closed-Loop Human-Scene-Robot Interaction
- **저자**: Renrui Zhang, Siyin Wang, Lei Ding, Siyuan Hou, Jun Wang, Chao Zhang / arXiv 2612.11226 (2026-12)
- **문제**: 보고 듣고 말하고 움직이는 일을 동시에 하는 로봇을 폐루프로 평가할 기준이 부족
- **방법**: 시뮬레이션에서 사람의 음성·몸짓·입술 움직임을 모델링. 4개 계열·3개 상호작용 수준의 기본 시나리오 40개. 말하거나 움직이면서도 계속 듣는 전이중 과제 포함. 기준 모델로 스트리밍 end-to-end 모델과 비동기 에이전트 방식 Robo-Harness 제시
- **데이터셋/벤치마크**: ELLSA-Bench (배포·라이선스 미확인)
- **결과**: 현재 모델은 시각·음성·행동을 각각은 처리하나 상호작용 중 조율에 어려움을 겪음. 과제별 수치 미확인
- **Physical AI 시사점**: [ELLSA](2025-ELLSA.md)의 평가 쪽 후속. 끼어들기를 음성만이 아니라 진행 중인 로봇 동작의 중단·수정까지 포함해 평가하는 방향. 시뮬레이션이라 실제 음향 에코·ego-noise 검증은 별개
- **링크**: https://arxiv.org/abs/2612.11226 (웹 검색 결과로 확인)
