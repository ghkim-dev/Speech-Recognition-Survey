# MuVAP: Multimodal Multiparty Voice Activity Projection for Turn-taking Prediction in the Wild
- **저자**: Haotian Qi, Gabriel Skantze (KTH) / Interspeech 2026 (Long Track, pp. 5952-5961), arXiv 2606.16731
- **문제**: 다자 차례 예측은 보통 마이크 어레이나 여러 대의 카메라가 필요해 로봇 탑재가 어려움
- **방법**: 모노 음성 1채널과 카메라 1대만 사용. 고정된 VAP·능동 화자 검출(ASD) 모듈을 융합층으로 결합. 전체 대화는 "현재 화자-다음 화자" 역할 쌍 136클래스로, 각 얼굴은 개별 미래 발화로 예측. 화자를 순서 없는 집합으로 다뤄 인원수가 달라도 같은 가중치를 쓰며, 과거만 보는 인과 구조
- **데이터셋**: [AVCC](../datasets/AVCC.md), Fisher(VAP 모듈)
- **결과**: 2인·3인 조건의 shift/hold와 다음 화자 예측에서 기준 모델보다 우수(2차 요약). 정확도 수치 미확인. 공개된 ASD 모듈은 AVA-ActiveSpeaker mAP 90.50(CPC)·92.04(Mimi)
- **Physical AI 시사점**: 저가 센서 구성의 로봇에 맞는 설계이고 코드(MIT)가 공개됨. 로봇 실험은 확인되지 않음. 얼굴이 가려지는 경우의 약점은 [gMuVAP](2026-gMuVAP.md)이 다룸
- **링크**: https://doi.org/10.21437/Interspeech.2026-1381 , https://arxiv.org/abs/2606.16731 , https://github.com/Haotian-Qi/MuVAP (문서 직접 확인)
