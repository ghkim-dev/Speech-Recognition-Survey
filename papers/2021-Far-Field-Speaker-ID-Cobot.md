# Why Talk to People When You Can Talk to Robots? Far-Field Speaker Identification in the Wild
- **저자**: Galadrielle Humblot-Renaux, Chen Li, Dimitrios Chrysostomou (Aalborg University) / IEEE RO-MAN 2021 (DOI 10.1109/RO-MAN50785.2021.9515482)
- **문제**: 산업 현장 협동 로봇이 원거리·잡음 조건에서 말한 사람을 식별해야 개인화와 권한 제어가 가능
- **방법**: 스펙트로그램 이미지 분류로 화자 식별. 얕은 3층 CNN과 ResNet-18 비교, 신뢰도(calibration)까지 평가
- **데이터셋**: 자체 [AAU 원거리 화자 식별 데이터](../datasets/BotX-Far-Field-SpeakerID.md)(6명, 3시간 이상, 마이크 어레이)
- **결과**: 정확도는 ResNet-18이 가장 높고, 가벼운 CNN은 신뢰도 점수가 더 믿을 만함(정확 수치는 확인 못 함 → 미확인). 실제 협동 로봇에 탑재해 비인가 사용자 명령 차단 시연
- **Physical AI 시사점**: IEEE 로봇 학회(RO-MAN) 논문. 음성 명령 로봇에서 "명령 권한" 문제를 다룬 드문 사례로, KWS/ASR 앞단에 화자 검증을 두는 구조 설계 참고
- **링크**: https://vbn.aau.dk/files/580089818/ROMAN21_botx_speaker_identification.pdf
