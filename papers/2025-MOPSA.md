# MOPSA: Mixture of Prompt-Experts Based Speaker Adaptation for Elderly Speech Recognition
- **저자**: Deng 외 / Interspeech 2025 (arXiv 2505.24224)
- **문제**: 고령 화자마다 편차가 크지만 화자별 적응 데이터를 모으고 오프라인 적응하기는 어려움
- **방법**: 군집화한 프롬프트 전문가를 라우터가 실시간으로 조합. Whisper 인코더·디코더 프롬프트를 분리해 음향·언어 편차를 각각 모델링
- **데이터셋**: [DementiaBank Pitt](../datasets/DementiaBank-Pitt.md)(영어), JCCOCC MoCA(광둥어)
- **결과**: 화자 독립 Whisper 대비 Pitt WER 0.86%p(상대 4.21%), MoCA CER 1.47%p(상대 5.40%) 감소. 오프라인 일괄 적응 대비 RTF 최대 16.12배 개선
- **Physical AI 시사점**: 등록 절차 없는 적응이라 돌봄 로봇에 맞지만 절대 개선 폭은 작음. 후속: [Decoding while Adapting](2026-Decoding-While-Adapting-Elderly-ASR.md)
- **링크**: https://www.isca-archive.org/interspeech_2025/deng25_interspeech.html , https://arxiv.org/abs/2505.24224 (웹 검색 결과로 확인)
