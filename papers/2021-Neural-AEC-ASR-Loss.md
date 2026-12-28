# A Neural Acoustic Echo Canceller Optimized Using An Automatic Speech Recognizer and Large Scale Synthetic Data
- **저자**: Nathan Howard, Alex Park, Turaj Zakizadeh Shabestary, Alexander Gruenstein, Rohit Prabhavalkar (Google) / ICASSP 2021 (IEEE), arXiv 2106.00856. 저자 순서는 자료마다 달라 미확인
- **문제**: 기기가 소리를 재생하는 동안 들어온 음성 명령의 인식
- **방법**: 시퀀스 변환 방식 신경망 AEC. 사전 학습된 ASR 모델을 겨냥한 손실을 더하고, 대규모 합성 데이터를 실데이터에 추가. 참조 채널에 SpecAugment형 마스크를 적용해 합성→실제 적응을 개선
- **데이터셋**: 자체(비공개로 추정, 미확인)
- **결과**: 신호처리 기준 대비 57%, 변경 전 신경망 AEC 대비 45% 개선(초록 요약. WER 상대 개선으로 보이나 원문 미확인)
- **Physical AI 시사점**: 로봇별 에코 실녹음이 적어도 합성 데이터와 ASR 손실로 보완할 수 있다는 근거
- **링크**: https://arxiv.org/abs/2106.00856 (웹 검색 결과로 확인)
