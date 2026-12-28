# IHBench: Evaluating Post-Interruption Recovery in Voice Agents with Structured Workflows
- **저자**: Ahmad Salimi, Wentao Ma, Yuzhi Tang, Dongming Shen, Mu Li, Alex Smola (Boson AI) / AAAI 2027 채택(README), arXiv 2606.19595 (2026-06)
- **문제**: 기존 평가는 끼어들기의 시점 검출에 집중. 멈춘 뒤 업무를 제대로 이어가는지는 측정하지 않음
- **방법**: 끼어들기 6종을 발화 중간에 넣고 작업 진행(TA)과 복구 품질(RQ) 두 축을 LLM 심판으로 채점
- **데이터셋**: [IHBench](../datasets/IHBench.md)
- **결과**: 음성 언어 모델 27개 구성을 평가. 비공개 모델이 공개 모델보다 일관되게 강건했고, 차이는 작업 수행과 긴 대화에서의 성능 저하 속도에서 나타남. 개별 수치 미확인
- **Physical AI 시사점**: 공개 모델을 로봇에 탑재할 때는 끼어들기 검출기만 바꿔서는 부족하고 작업 상태를 별도로 관리하는 편이 안전해 보임(해석)
- **링크**: https://arxiv.org/abs/2606.19595 (웹 검색 결과로 확인), https://github.com/boson-ai/ihbench (README 직접 확인)
