# Natural Language Interactions in Autonomous Vehicles: Intent Detection and Slot Filling from Passenger Utterances
- **저자**: Okur, Kumar, Sahay, Arslan Esme, Nachman / CICLing 2019, arXiv 1904.10500. 후속: Audio-Visual Understanding of Passenger Intents (Challenge-HML 2020, arXiv 2007.03876)
- **문제**: 자율주행차 승객이 목적지·속도·정차를 말로 지시할 때의 의도 이해
- **방법**: 차량 안 보물찾기 게임을 Wizard-of-Oz로 진행해 발화를 수집하고 의도·슬롯을 인식. 상용 클라우드 ASR 출력으로도 실험. 후속 논문은 음성·영상 특징을 추가
- **데이터셋**: AMIE(자체). 20세션, 전체 10,590발화 중 에이전트에게 한 명령 1,331발화(승객 1명 600, 2명 731). **공개 여부 미확인**
- **결과**: 앞선 판(arXiv 1901.04899)에서 의도 F1 0.91, 슬롯 F1 0.96. 후속 논문은 음성·영상을 더해 텍스트 전용보다 개선(수치 미확인). ASR 출력 사용 시의 WER·F1은 미확인
- **Physical AI 시사점**: 전체 발화의 약 13%만 차량에게 한 말이므로, 12-24에 정리한 수신자 판별이 차량에서도 앞단에 필요함(계산·해석)
- **링크**: https://arxiv.org/abs/1904.10500 , https://arxiv.org/abs/2007.03876 (웹 검색 결과로 확인)
