# To Whom are You Talking? A Deep Learning Model to Endow Social Robots with Addressee Estimation Skills
- **저자**: Carlo Mazzola, Marta Romeo, Francesco Rea, Alessandra Sciutti, Angelo Cangelosi / IJCNN 2023 (IEEE), DOI 10.1109/IJCNN54540.2023.10191452. 후속: Mazzola, Rea, Sciutti, iCub 실시간 배치 (arXiv 2311.05334)
- **문제**: 여러 사람이 있는 자리에서 화자가 누구에게 말하는지 로봇 시점에서 추정
- **방법**: 화자의 얼굴 영상과 2D 자세 벡터를 CNN+LSTM에 입력. 수신자를 로봇/왼쪽/오른쪽으로 분류. 음성 내용은 사용하지 않음
- **데이터셋**: [Vernissage](../datasets/Vernissage.md) (10겹 교차검증)
- **결과**: 원 논문 F1 수치 미확인. 후속 논문(2311.05334) 검색 요약에는 평균 F1 75.01%(시퀀스 단위), 76.48%(발화 단위 집계)로 나오나 코퍼스와 실배치 중 어느 쪽 값인지 미확인. 후속 논문에서 iCub에 올려 코퍼스 성능과 실배치 성능을 비교
- **Physical AI 시사점**: 음성 기반 판별과 상호 보완적인 시각 단서. ASR 앞단의 문지기로 결합하는 구성이 가능
- **링크**: https://arxiv.org/abs/2308.10757 , https://arxiv.org/abs/2311.05334 (웹 검색 결과로 확인)
