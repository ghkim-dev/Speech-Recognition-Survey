# Talking to Robots: A Practical Examination of Speech Foundation Models for HRI Applications
- **저자**: Theresa Pekarek Rosin, Julia Gachot, Henri-Leon Kordt, Matthias Kerzel, Stefan Wermter (함부르크대 WTM) / ICSR 2025 FoMoSR 워크숍, arXiv 2508.17753 (2025-08)
- **문제**: 로봇 앞 실제 사용자는 억양, 잡음, 연령(아동·고령), 발화 장애, 자발 발화 등 여러 난점이 겹치는데, 표준 벤치마크(LibriSpeech 등) 점수로는 HRI 현장 성능을 예측하기 어려움
- **방법**: 최신 ASR 4종(Whisper-large v3, CrisperWhisper, Canary-1B, Parakeet-TDT-1.1B)을 공개 데이터셋 8종에서 비교. 난점 6가지(도메인 특화, 억양, 잡음, 연령, 장애, 자발 발화)로 나눠 정규화 전사 기준 WER 측정. 환각(hallucination)·언어 오인식 분석 포함
- **데이터셋/벤치마크**: 공개 데이터셋 8종(Cleft 발화, Pitt Corpus 등 포함. 전체 목록은 원문 표 미확인). 새 데이터 공개 없음
- **결과** (2차 자료 기준): Parakeet-TDT-1.1B가 평균적으로 다른 모델보다 약 10~50% 낮은 WER, 자발·잡음 발화에서는 Canary-1B가 근소 우위. 난점이 겹치면(잡음+장애) 급격히 악화. 짧은 단어 발화(Cleft)와 장애 발화(Pitt)에서 환각으로 WER 100% 초과 사례, 아랍어·한국어 등으로 언어 오인식해 엉뚱한 문자를 출력하는 경우 있음. Transducer 계열(Parakeet)이 환각이 적음. 데이터셋별 표 수치는 추출본마다 달라 미확인
- **Physical AI 시사점**: 로봇 탑재 ASR은 Whisper 기본값보다 Parakeet/Canary 계열이 유리할 수 있으며, 짧은 명령어("멈춰", "여기") 환각 대책(언어 고정, VAD, 신뢰도 기반 재질문)이 필요. 실시간 지연은 평가하지 않았음
- **링크**: https://arxiv.org/abs/2508.17753 , https://wtmbib.informatik.uni-hamburg.de/Basilic/publis/963/
