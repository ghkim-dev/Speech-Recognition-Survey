# Investigating RNN-based speech enhancement methods for noise-robust Text-to-Speech
- **저자**: Cassia Valentini-Botinhao, Xin Wang, Shinji Takaki, Junichi Yamagishi / ISCA SSW9 2016, pp. 159–165
- **문제**: 잡음 섞인 녹음으로 TTS를 학습할 때 품질 저하
- **방법**: RNN 기반 음성 향상 2종(보코더 파라미터 도메인 / 크기 스펙트럼 파라미터 도메인) 비교. 이를 위해 VoiceBank + DEMAND 병렬 잡음 DB 구축
- **데이터셋/벤치마크**: VoiceBank-DEMAND (원 목적은 TTS였으나 이후 SE 표준 벤치마크가 됨)
- **결과**: 세부 수치 미확인
- **Physical AI 시사점**: 엣지 SE 모델 비교 시 사실상 표준 수치(PESQ 등)의 기준 데이터
- **링크**: https://www.cstr.inf.ed.ac.uk/downloads/publications/2016/SSW9_Cassia_1.pdf
