# RIR-Mega-Speech (+ RIR-Mega RIR 모음)
- **언어**: 영어 (LibriSpeech 발화에 시뮬레이션 RIR을 합성)
- **규모**: 잔향 음성 약 117.5시간, 53,230개 파일(논문 기준. Hugging Face 카드는 53,200개). 사용 RIR 수는 논문 약 5,000개 vs 카드 "RIR 풀 약 10,000개"로 서로 다름 → 정확한 수 미확인
- **녹음 환경**: 실녹음 없음. RIR-Mega(Goswami, arXiv 2510.18917)의 시뮬레이션 RIR로 LibriSpeech를 컨볼루션. RIR-Mega 원본 아카이브 규모는 2차 자료에 5만 개라고 나오지만 미확인, 실측 RIR은 아직 포함 안 됨(RIR-Mega 논문 기준)
- **특징**: 파일마다 원본 RIR에서 계산한 RT60, DRR(직접음 대 잔향음 비), C50(명료도) 메타데이터 제공. 깨끗한 음성과 잔향 음성이 짝으로 있어 같은 발화로 잔향 영향만 분리해 볼 수 있음
- **Physical AI 활용 포인트**: 가정·실내 로봇 ASR이 방 음향(RT60·DRR)에 따라 얼마나 무너지는지 구간별로 분석. 잔향 증강 학습 데이터로도 사용 가능. Treble10보다 규모가 크고 라이선스가 느슨하지만, 시뮬레이션 방식이 단순한지(파동 기반 여부)는 미확인
- **라이선스/연구 이용**: 파생 잔향 음성 CC BY 4.0, RIR-Mega RIR은 MIT로 표기(HF 카드·CITATION.cff 기준). RIR-Mega 논문은 "모든 오디오·메타데이터 CC BY 4.0"이라고 적어 RIR 라이선스 표기가 엇갈림. 연구·상업 이용 모두 가능한 것으로 보이나 원문 직접 확인 못 함
- **접근 방식**: 공개 (Hugging Face `mandipgoswami/rir-mega-speech`, RIR-Mega 코드 GitHub `mandip42/rirmega`, 원본 아카이브 Zenodo)
- **주요 사용 논문**: [RIR-Mega-Speech (arXiv 2601.19949, 2026)](../papers/2026-RIR-Mega-Speech.md), 후속 벤치마크 [Whisper-RIR-Mega](Whisper-RIR-Mega.md)
- **출처**: https://arxiv.org/abs/2601.19949 , https://huggingface.co/datasets/mandipgoswami/rir-mega-speech , https://arxiv.org/abs/2510.18917
