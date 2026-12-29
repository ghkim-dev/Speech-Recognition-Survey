# iPhonMatchNet: Zero-Shot User-Defined Keyword Spotting Using Implicit Acoustic Echo Cancellation
- **저자**: Yong-Hyeok Lee, Namhyun Cho (NCSOFT) / arXiv 2309.06096, 2023. 학회 게재 여부 미확인
- **문제**: 기기가 재생하는 소리와 사용자 음성이 겹치면 KWS가 자기 재생음에 반응함(self-referencing)
- **방법**: PhonMatchNet(Interspeech 2023)에 암묵적 에코 제거(iAEC)를 결합. 혼합 신호, 재생 신호, 키워드 텍스트를 입력하며 깨끗한 정답 신호 없이 학습
- **데이터셋**: 미확인
- **결과**: 평균 절대 오차 95% 감소, 모델 크기 증가 0.13%
- **Physical AI 시사점**: [iAEC](2022-Implicit-AEC-KWS-DDD.md)를 고정 키워드에서 **텍스트로 정하는 키워드**로 확장. 로봇이 말하는 중의 정지 명령을 재학습 없이 바꾸는 구성에 참고 가능(해석)
- **링크**: https://arxiv.org/abs/2309.06096 (웹 검색 결과로 확인)
