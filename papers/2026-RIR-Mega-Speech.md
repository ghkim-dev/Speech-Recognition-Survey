# RIR-Mega-Speech: A Reverberant Speech Corpus with Comprehensive Acoustic Metadata and Reproducible Evaluation
- **저자**: Mandip Goswami / arXiv 2601.19949 (2026-01)
- **문제**: 기존 잔향 음성 코퍼스는 파일별 음향 메타데이터(RT60·DRR 등)가 없어 "어떤 방 조건에서 ASR이 무너지는지" 사후 분석이 어려움
- **방법**: LibriSpeech 발화를 RIR-Mega 시뮬레이션 RIR 약 5,000개로 컨볼루션해 약 117.5시간 코퍼스 구축. 파일마다 RT60, DRR, C50을 붙이고, 깨끗한/잔향 짝 평가 스크립트를 공개해 재현 가능하게 함
- **데이터셋/벤치마크**: [RIR-Mega-Speech](../datasets/RIR-Mega-Speech.md)
- **결과** (2차 자료 기준): Whisper-small, 짝 1,500개에서 WER 깨끗 5.20%(95% CI 4.69–5.78) → 잔향 7.70%(7.04–8.35), 짝 차이 +2.50%p(상대 48% 악화). RT60 0.2–0.4 s 구간 WER 약 6% → 1.0–1.2 s 약 10%. DRR이 0 dB 아래일 때 악화가 가장 큼(고 RT60·저 DRR 조합이 최악)
- **Physical AI 시사점**: 로봇이 화자에게서 멀어질수록 DRR이 떨어지므로, "거리"보다 DRR을 직접 추정해 ASR 신뢰도·재질문 판단에 쓰는 설계가 가능. 다만 시뮬레이션 RIR만 쓰므로 실측 방에서의 수치는 별도 검증 필요
- **링크**: https://arxiv.org/abs/2601.19949 , https://huggingface.co/datasets/mandipgoswami/rir-mega-speech
