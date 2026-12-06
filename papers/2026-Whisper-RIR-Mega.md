# Whisper-RIR-Mega: A Paired Clean-Reverberant Speech Benchmark for ASR Robustness to Room Acoustics
- **저자**: Mandip Goswami / arXiv 2603.02252 (2026-03, v3까지 개정)
- **문제**: ASR 강건성 비교에서 잔향 효과만 깔끔하게 떼어 볼 수 있는 작고 재현 가능한 벤치마크가 부족
- **방법**: LibriSpeech test-clean 발화마다 RIR-Mega RIR 1개를 붙인 깨끗한-잔향 짝 2,000쌍(테스트 1,600). Whisper tiny/base/small/medium/large-v3의 WER·CER을 두 조건에서 측정하고 차이(reverb penalty)를 보고. RT60·DRR 구간별 WER 그래프와 HF Space 리더보드 제공
- **데이터셋/벤치마크**: [Whisper-RIR-Mega](../datasets/Whisper-RIR-Mega.md)
- **결과** (2차 자료 기준): v3 초록 기준 reverb penalty 2.31~15.50%p, large-v3가 가장 작고 tiny가 가장 큼. **주의**: v1 표는 tiny 1.07%p, small 0.12%p 등 전혀 다른 수치. 또 검색 요약에 나온 깨끗한 조건 WER(large-v3 29.0%~tiny 54.9%)은 LibriSpeech test-clean 통상치(수 %)와 크게 달라 정규화·디코딩 설정 문제일 가능성 → 수치 인용 시 원문 확인 필요
- **Physical AI 시사점**: 엣지 로봇에서 자주 쓰는 작은 Whisper일수록 잔향 손실이 크다는 방향성은 FFASR·RIR-Mega-Speech와 일치. 절대 수치는 신뢰하기 어렵고, 모델 순위 참고용으로만 쓰는 것이 안전
- **링크**: https://arxiv.org/abs/2603.02252 , https://huggingface.co/datasets/mandipgoswami/whisper-rirmega-bench
