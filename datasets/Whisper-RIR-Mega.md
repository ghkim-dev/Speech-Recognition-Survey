# Whisper-RIR-Mega Benchmark
- **언어**: 영어 (LibriSpeech test-clean, 16 kHz)
- **규모**: 깨끗한-잔향 짝 2,000쌍. 검증 20%(400)·테스트 80%(1,600), 학습 분할 없음
- **녹음 환경**: 발화마다 RIR-Mega의 시뮬레이션 RIR 1개를 컨볼루션. RT60·DRR 메타데이터가 있으면 구간별 WER 그래프를 함께 출력
- **Physical AI 활용 포인트**: 로봇·스마트 기기에 올릴 ASR 모델이 잔향에 얼마나 민감한지 빠르게 비교하는 작은 벤치마크. 같은 발화의 깨끗한/잔향 버전 차이(reverb penalty)만 보므로 모델 간 비교가 간단함
- **한계**: 영어·LibriSpeech 한정, 발화당 RIR 1개, 잡음·이동 화자 없음(논문이 직접 밝힌 한계). 잡음·이동 조건은 [FFASR](FFASR.md)이 보완
- **라이선스/연구 이용**: 데이터 카드 직접 확인 못 함 → 미확인. 같은 저자의 RIR-Mega-Speech(CC BY 4.0, RIR MIT)와 같은 원천이라 비슷할 것으로 추정
- **접근 방식**: 공개 (Hugging Face `mandipgoswami/whisper-rirmega-bench`, 리더보드·제출용 HF Space)
- **주요 사용 논문**: [Whisper-RIR-Mega (Goswami, arXiv 2603.02252, 2026)](../papers/2026-Whisper-RIR-Mega.md)
- **출처**: https://arxiv.org/abs/2603.02252 , https://huggingface.co/datasets/mandipgoswami/whisper-rirmega-bench
