# End-to-End Voice Intent Recognition for Spontaneous Human-Drone Interaction with Naive Users
- **저자**: Allan Henry, Solange Rossato, Christian Graff, Sylvain Huet, Jose-Ernesto Gomez-Balderas (Université Grenoble Alpes) / arXiv 2606.24910, 2026-06. IEEE RO-MAN 2026 게재로 보이나 저자 프로필로만 확인
- **문제**: 고정 명령어 방식은 비전문가의 머뭇거리고 고쳐 말하는 발화를 처리하지 못함
- **방법**: 고정한 자기지도 음향 인코더 + 가벼운 LSTM 분류기로 텍스트 변환 없이 의도를 바로 추정
- **데이터셋**: [VoiceStick](../datasets/VoiceStick.md) (프랑스어)
- **결과**: 전체 자발 발화 테스트에서 정확도 82%(12-08 기록), 추론 7 ms(2차 자료). 저자들은 텍스트를 거치는 방식보다 낫다고 주장
- **Physical AI 시사점**: 정해진 명령의 90%대 정확도와 자발 발화의 82%는 과제가 달라 직접 비교할 수 없지만, 실제 사용자 말투로 평가해야 할 필요를 보여 줌(해석)
- **링크**: https://arxiv.org/abs/2606.24910 (웹 검색 결과로 확인)
