# Noise-Robust Speech Transcription with Quantized Language Model Correction for Industrial Settings
- **저자**: Murgia, Fontana, Pes, Recupero, Scarpi, Scintilla / ICINCO 2025, pp. 479-486, DOI 10.5220/0013704200003982
- **문제**: 공장 소음 속 받아쓰기를 적은 연산으로 처리
- **방법**: Whisper Tiny 출력을, 인식 오류→정답 쌍의 합성 데이터로 미세조정한 소형 언어 모델(Gemma)로 교정
- **데이터셋**: 자체 평가 음성(제3자 저장소에 공개되었다는 언급이 있으나 원본 미확인)
- **결과**: SNR -5 dB 수준까지 시험해 품질 향상(저자 보고). 구체 수치 미확인
- **Physical AI 시사점**: 큰 ASR 대신 작은 ASR + 교정 모델을 쓰는 엣지 구성. 교정 모델이 없던 명령을 지어낼 위험은 별도 점검 필요
- **링크**: https://scitepress.org/PublishedPapers/2025/137042 (웹 검색 결과로 확인)
