# Analyzing Multimodal Features of Spontaneous Voice Assistant Commands for Mild Cognitive Impairment Detection
- **저자**: Nana Lin 외 4인 (UMass Boston, Xiaohui Liang 그룹) / Interspeech 2024 (arXiv 2411.04158)
- **문제**: 고정 명령 낭독(reading)보다 스스로 만든 명령(generation)이 경도인지장애(MCI) 검출에 더 유용한가
- **방법**: 고령자 35명(65세 이상)이 미리 정한 의도(intent)를 보고 Alexa 명령을 자유 생성 vs 낭독. 오디오·텍스트(ASR 전사)·의도·멀티모달 융합 특징으로 MCI 분류·회귀
- **데이터셋/벤치마크**: VAS 종단 연구 데이터(2021-12~2024-01, 7세션) — DementiaBank VAS 계열(배포판과의 일치 여부 미확인)
- **결과**: 명령 생성 과제가 낭독보다 우수, 융합 특징 평균 분류 정확도 82%. 의도·오디오 특징이 텍스트 특징보다 MCI에 민감. 생성 명령이 기억·주의 하위 영역과 더 강하게 상관. 사용 ASR 엔진·WER 미확인
- **Physical AI 시사점**: 로봇·스피커에 "고정 문구"를 따라 말하게 하는 것보다 자연스러운 명령 생성을 유도하는 상호작용 설계가 인지 모니터링에 유리. 텍스트 특징이 약한 것은 ASR 오류 영향 가능성과도 연결(Cohn 2026 참고)
- **링크**: https://arxiv.org/abs/2411.04158 , https://collaborate.umb.edu/en/publications/analyzing-multimodal-features-of-spontaneous-voice-assistant-comm/ (웹 검색 결과로 확인)
