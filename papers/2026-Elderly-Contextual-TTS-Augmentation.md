# Elderly-Contextual Data Augmentation via Speech Synthesis for Elderly ASR
- **저자**: Minsik Lee, Seoi Hong, Chongmin Lee, Sieun Choi, Jian Kim, Jua Han, Jihie Kim / IEEE Signal Processing Letters 2026 (arXiv 2604.24770, 2026-04)
- **문제**: 고령자 ASR용 TTS 증강에는 고령자 맥락에 맞는 텍스트가 필요하지만 그런 텍스트가 부족함
- **방법**: LLM으로 기존 전사를 고령자 생활 맥락으로 바꿔 쓰고, 고령자 참조 화자로 TTS 합성 → 합성 쌍을 원 데이터와 섞어 Whisper를 구조 변경 없이 미세조정. 증강 비율·모델 크기·참조 화자 구성 분석 포함
- **데이터셋/벤치마크**: 영어 Common Voice 18.0의 70세 이상 화자 부분집합(WER), 한국어 [VOTE400](../datasets/VOTE400.md) 10만 발화(CER)
- **결과**: 기존 증강 기준선 대비 우수, Whisper 기준선 대비 최대 58.2% 상대 오류 감소. 언어별 수치는 미확인
- **Physical AI 시사점**: 돌봄 로봇 도메인(복약·일정·호출 등) 명령 텍스트를 LLM으로 생성해 고령자 음색으로 합성하면 실데이터 부족을 보완할 수 있음. 12-20에 추가한 VOTE400의 실제 사용 사례
- **링크**: https://arxiv.org/abs/2604.24770 , https://signalprocessingsociety.org/publications-resources/ieee-signal-processing-letters/2026/10/elderly-contextual-data-augmentation-speech-synthesis-elderly-asr (웹 검색 결과로 확인)
