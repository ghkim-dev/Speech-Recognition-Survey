# Investigation of Whisper ASR Hallucinations Induced by Non-Speech Audio
- **저자**: Mateusz Barański 외 5명 / ICASSP 2025, DOI 10.1109/ICASSP49660.2025.10890105, arXiv 2501.11378
- **문제**: Whisper는 말소리가 없는 소리에도 문장을 만들어냄
- **방법**: 비음성 오디오 301,317개로 추론해 자주 나오는 환각 문구 목록(Bag of Hallucinations)을 만들고, 이를 검출·제거하는 후처리에 사용
- **데이터셋**: AudioSet, MUSAN, UrbanSound8K, FSD50K의 비음성 구간
- **결과**: 후처리로 WER이 줄고 환각을 막는 데 효과. 비음성 입력의 40.3%에서 large-v3가 빈 결과가 아닌 전사를 냄(후속 논문의 인용, 원문 미확인)
- **관련 연구**: Calm-Whisper(Interspeech 2025, 2505.12969)는 환각을 주로 일으키는 디코더 헤드만 미세조정해 비음성 환각을 80% 이상 줄이고 LibriSpeech WER 손실은 0.1% 미만
- **Physical AI 시사점**: 로봇은 모터·환경 소음을 계속 들으므로, 아무도 말하지 않았는데 명령이 생기는 경우를 막아야 함. 음성 구간 검출과 환각 필터를 명령 해석 앞에 두는 구성이 필요(해석)
- **링크**: https://arxiv.org/abs/2501.11378 (웹 검색 결과로 확인)
