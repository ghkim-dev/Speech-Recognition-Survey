# Semantic-Aware Interruption Detection in Spoken Dialogue Systems: Benchmark, Metric, and Model
- **저자**: Kangxiang Xia, Bingshen Mu, Xian Shi, Jin Xu, Lei Xie (Alibaba Qwen Team 공동) / arXiv 2603.24144 (2026-03)
- **문제**: 끼어들기에 빨리 반응하는 것과 오검출을 줄이는 것이 상충
- **방법**: 응답 지연과 오경보 비용을 합친 지표 APT(Average Penalty Time)를 제안하고 LLM 기반 검출 모델을 학습
- **데이터셋**: [SID-Bench](../datasets/SID-Bench.md)
- **결과**: 주류 기준 모델 대비 APT를 거의 3분의 1로 줄였다고 보고. 평균 APT(낮을수록 좋음): 제안 모델 0.711, Freeze-Omni 2.129, FireRedChat 2.627, Moshi 3.192, FSMN-VAD 3.627. 제안 모델 오경보율 0.124·지연 0.389초. VAD 방식은 오경보가 많고 Moshi는 지연이 2.517초로 김
- **Physical AI 시사점**: APT는 로봇의 발화 정지 정책을 조정할 때 쓸 수 있는 단일 지표. 단 안전 관련 정지 명령은 의미 판별을 기다리지 않는 별도 경로가 바람직함
- **링크**: https://arxiv.org/abs/2603.24144 (웹 검색 결과로 확인), https://github.com/xkx-hub/SID-bench (README 직접 확인)
