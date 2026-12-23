# Back to Basics: Revisiting ASR in the Age of Voice Agents (WildASR)
- **저자**: Geeyang Tay, Wentao Ma, Jaewon Lee, Yuzhi Tang, Daniel Lee, Weisu Yin, Dongming Shen, Silin Meng, Yi Zhu, Mu Li, Alex Smola / arXiv 2603.25727 (2026-03, 동료 심사 여부 미확인)
- **문제**: 기존 벤치마크 점수가 높은 ASR도 실제 음성 에이전트 조건에서는 실패하며, 원인을 요인별로 가려낼 도구가 부족
- **방법**: 환경 열화·화자 집단·언어 다양성 3축의 진단 벤치마크로 ASR 7종 평가
- **데이터셋**: [WildASR](../datasets/WildASR.md)
- **결과**: 강건성이 언어나 조건 사이에 옮겨 가지 않음. 부분·열화 입력에서 그럴듯하지만 말하지 않은 내용을 만들어내는 경우가 잦음. 기준선은 FLEURS 평균 WER 5.7%(README). 모델별 수치는 미확인
- **Physical AI 시사점**: 로봇 ASR은 평균 WER 외에 환각률과 배치 조건별 결과를 따로 보고해야 함
- **링크**: https://arxiv.org/abs/2603.25727 (웹 검색 결과로 확인)
