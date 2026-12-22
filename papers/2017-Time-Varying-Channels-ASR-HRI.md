# Robustness over Time-Varying Channels in DNN-HMM ASR Based Human-Robot Interaction
- **저자**: José Novoa, Jorge Wuth, Juan Pablo Escudero, Josué Fredes, Rodrigo Mahu, Richard M. Stern, Néstor Becerra Yoma / Interspeech 2017
- **문제**: 로봇이 움직이면 화자-마이크 거리와 각도가 계속 변해 음향 채널이 시간에 따라 달라짐
- **방법**: PR2에 Kinect를 달고 머리 회전·접근·후퇴 중 Aurora-4 평가셋을 재녹음. 학습은 Clean / 1-IR / 33-IR(여러 거리·머리 각도의 임펄스 응답 합성곱) 비교, 국소 정규화 필터뱅크(LNFB) 특징 제안
- **데이터셋**: Aurora-4 로봇 재녹음. 같은 그룹이 뒤에 공개한 [MChRSR](../datasets/MChRSR.md)와 설정이 유사하나 동일 데이터인지는 미확인
- **결과**: 33-IR 학습은 Clean 학습 대비 WER 50% 이상 감소, 33-IR + LNFB는 Clean + Mel 필터뱅크 대비 64% 감소
- **Physical AI 시사점**: 로봇에서 실측한 다양한 위치의 RIR로 증강하는 것만으로 이동 중 인식이 크게 개선됨
- **링크**: https://www.isca-archive.org/interspeech_2017/novoa17_interspeech.html (웹 검색 결과로 확인)
