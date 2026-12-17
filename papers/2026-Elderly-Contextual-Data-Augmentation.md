# Elderly-Contextual Data Augmentation via Speech Synthesis for Elderly ASR
- **저자**: Minsik Lee, Seoi Hong, Chongmin Lee, Sieun Choi, Jian Kim, Jua Han, Jihie Kim / **IEEE Signal Processing Letters 2026** (IEEE SPS 사이트 2026년 10월 목록, arXiv 2604.24770, CC BY 4.0)
- **문제**: 70세 이상 후기 고령자 음성 데이터가 매우 적고(Common Voice에도 소수), Whisper 등 범용 ASR의 고령자 WER이 높음
- **방법**: (1) LLM으로 기존 전사를 "고령자 맥락"에 맞게 패러프레이즈, (2) 선별한 고령 화자 참조 음성으로 조건화한 TTS로 합성 음성 생성, (3) 원본 + 합성 쌍으로 Whisper를 구조 변경 없이 미세조정
- **데이터셋/벤치마크**: 70세 이상 화자의 영어·한국어 고령자 음성 데이터셋(영어는 Common Voice 고령 화자 부분집합 7,480발화·12개 억양으로 요약된 2차 자료가 있으나 원문 미확인, 한국어는 VOTE400 등 언급 — 실제 사용 여부 미확인)
- **결과**: Whisper 기준 대비 WER 최대 58.2% 감소(초록 기준). 세부 모델 크기별 수치는 미확인
- **Physical AI 시사점**: 고령 사용자 데이터를 대량 수집하기 어려운 돌봄 로봇에서, 소수의 고령자 참조 음성 + LLM 텍스트 생성 + TTS로 도메인 데이터를 만드는 현실적 경로. 로봇 명령어·생활 대화 문장을 패러프레이즈 대상으로 쓰면 과제 특화 증강으로 확장 가능
- **링크**: https://arxiv.org/abs/2604.24770 , https://signalprocessingsociety.org/publications-resources/ieee-signal-processing-letters/2026/10/elderly-contextual-data-augmentation-speech-synthesis-elderly-asr (웹 검색 결과로 확인)
