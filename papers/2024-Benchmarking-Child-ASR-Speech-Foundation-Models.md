# Benchmarking Children's ASR with Supervised and Self-supervised Speech Foundation Models
- **저자**: Ruchao Fan, Natarajan Balaji Shankar, Abeer Alwan (UCLA) / Interspeech 2024, arXiv 2406.10507
- **문제**: 음성 기반 모델(SFM)의 아동 ASR 성능이 체계적으로 비교된 적이 없고, 표준 평가 설정이 없어 새 기법 간 비교가 어려움
- **방법**: OGI(CSLU Kids) 낭독과 MyST 자발 발화로 Whisper(tiny~large-v3)와 wav2vec2.0·HuBERT·WavLM 미세조정을 비교. Whisper-small에서 pitch·speed perturbation, VTLP, SpecAugment 등 증강 비교, 전체 미세조정 vs PEFT 비교. 증강 데이터 미세조정을 안정화하는 perturbation invariant finetuning(PIF) 손실 제안
- **결과**: 모델이 커질수록 기법별 효과가 달라짐. PEFT는 큰 모델에서 전체 미세조정과 비슷하지만 작은 모델에서는 더 나쁨. 모델·코퍼스별 세부 WER은 원문 미확인(arxiv.org 직접 접속 차단). 코드 공개: github.com/Diamondfan/SPAPL_KidsASR
- **데이터셋**: [MyST](../datasets/MyST.md), [CSLU Kids (OGI)](../datasets/CSLU-Kids.md)
- **Physical AI 시사점**: 엣지 로봇에 들어갈 작은 모델(Whisper tiny/base/small급)은 PEFT보다 전체 미세조정이 유리하다는 실무 지침. 같은 UCLA 그룹의 WOCCI 2025 ESPnet 벤치마크(12-15)와 함께 보면 "작은 모델 + 아동 데이터 전체 학습"이 로봇 탑재형 아동 ASR의 기본 출발점
- **링크**: https://arxiv.org/abs/2406.10507 , https://par.nsf.gov/biblio/10582852
