# Implicit Acoustic Echo Cancellation for Keyword Spotting and Device-Directed Speech Detection
- **저자**: Samuele Cornell (Univ. Politecnica delle Marche), Thomas Balestri, Thibaud Sénéchal (Amazon Alexa AI) / IEEE SLT 2022, DOI 10.1109/SLT54892.2023.10022358, arXiv 2111.10639
- **문제**: 기기가 소리를 재생하는 중의 웨이크워드 검출과 기기 지향 발화 판별
- **방법**: 별도 AEC 없이 재생 참조 채널을 검출 신경망에 함께 넣어 재생음을 무시하도록 학습(iAEC)
- **데이터셋**: 증강한 Google [Speech Commands](../datasets/Speech-Commands.md) v2(KWS), Alexa 실사용 데이터(비공개)
- **결과**: 재생 중 기기 지향 발화 오거부율 56% 감소. KWS는 종단간 신경망 AEC 기준과 비슷하거나 나으면서 계산량은 두 자릿수 배(약 100분의 1) 적음
- **Physical AI 시사점**: "멈춰" 같은 짧은 명령만 필요하다면 음성을 복원할 필요가 없음. 로봇 TTS 신호를 참조로 넣은 소형 KWS가 온디바이스 정지 명령 경로로 유력(해석)
- **링크**: https://arxiv.org/abs/2111.10639 (웹 검색 결과로 확인)
