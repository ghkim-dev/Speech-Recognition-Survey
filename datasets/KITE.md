# KITE (드론 제어 음성 명령 + 카메라 이미지)
- **언어**: 영어(논문 기준 추정, 검색 결과에 언어 표기 없음)
- **규모**: 평가 세트(KITE eval) 명령-이미지 쌍 2,880개. 명령당 평균 5단어, 약 3.5초(곱하면 약 2.8시간, 계산값). 화자 16명(2차 자료). 학습 세트(KITE train) 규모 미확인
- **녹음 환경**: 조용한 환경에서 녹음한 뒤 MUSAN 실외 잡음을 SNR 10 dB로 합성. **로터 잡음이나 비행 중 녹음은 아님**
- **구성**: 명령 텍스트, 발화 음성, 명령할 때 보일 법한 이미지의 3개 모달리티. 명령은 이동·카메라·시나리오별로 구분. 평가 세트는 사람이 주석·선별, 학습 세트는 더 자동화된 방식으로 구축
- **Physical AI 활용 포인트**: 로봇이 보고 있는 장면을 언어 모델의 문맥으로 써서 명령 인식을 보정하는 실험. DroneAudioSet·DREGON의 로터 잡음을 섞으면 더 현실적인 평가가 됨(해석)
- **라이선스/연구 이용**: 미확인. 같은 연구실의 다른 코퍼스 일부는 CC BY-NC-ND 3.0이지만 KITE에는 표기가 없어 적용 여부를 알 수 없음
- **접근 방식**: 논문은 http://kite.speed.pub.ro 에서 데이터와 코드를 공개한다고 안내. 현재 내려받을 수 있는지는 미확인(접속 차단)
- **주요 사용 논문**: [Kite (Interspeech 2019)](../papers/2019-KITE-UAV-ASR.md), [Multimodal speech recognition for UAVs (2021)](../papers/2021-Multimodal-ASR-UAV.md)
- **출처**: https://arxiv.org/abs/1907.01195 , https://www.isca-archive.org/interspeech_2019/oneata19_interspeech.html , https://speed.pub.ro/downloads/speech-datasets/ , https://arxiv.org/abs/2409.03245 (화자 수 출처로 추정되는 서베이) (모두 웹 검색 결과로 확인)
