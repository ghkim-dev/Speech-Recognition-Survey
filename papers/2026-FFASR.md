# FFASR: Benchmarking Far-Field Automatic Speech Recognition using High-Fidelity Simulated RIRs
- **저자**: 미확인 (Treble Technologies · Hugging Face 공동 리더보드) / arXiv 2609.38897 (2026-09-30 제출)
- **문제**: 기존 ASR 리더보드는 근접 음성 위주라 모델 간 차이가 포화. 원거리·잡음·이동 화자 강건성을 공정하게 비교할 고정 테스트셋이 없음
- **방법**: 새로 녹음한 원천 음성을 고충실도 시뮬레이션 RIR로 배치하고, 조건 사이에 하나의 음향 요인(SNR, 화자 이동)만 바뀌도록 9개 조건 구성. 테스트 오디오는 비공개, 실측 녹음으로 sim-to-real 기준점 측정
- **데이터셋/벤치마크**: [FFASR](../datasets/FFASR.md) (15,637 발화, 논문 기준)
- **결과** (2차 자료 기준): 저 SNR 원거리 WER이 같은 내용의 근접 WER보다 수 배 높음. 작은 Whisper 계열은 저 SNR에서 WER 100% 초과 사례 인용(whisper-base 117%, tiny 137%, 선행 연구 수치). 리더보드 상위권 수치는 업체 발표(Cohere Transcribe 평균 WER 17.9 등)뿐이라 독립 확인 못 함
- **Physical AI 시사점**: 로봇 탑재 ASR 모델 선택 시 근접 벤치마크 대신 원거리·이동 화자 조건의 WER·RTFx 파레토를 봐야 함. 단, 정규화 규칙(Whisper 정규화기)이 특정 모델 계열에 유리할 수 있다는 지적 있음
- **링크**: https://arxiv.org/abs/2609.38897 , https://huggingface.co/blog/ffasr-leaderboard
