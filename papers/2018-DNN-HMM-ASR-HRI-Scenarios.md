# DNN-HMM based Automatic Speech Recognition for HRI Scenarios
- **저자**: José Novoa, Jorge Wuth, Juan Pablo Escudero, Josué Fredes, Rodrigo Mahu, Néstor Becerra Yoma / ACM/IEEE HRI 2018, pp. 150–159 (DOI 10.1145/3171221.3171280)
- **문제**: 로봇이 쓰일 모든 음향 환경에서 학습 데이터를 녹음하는 것은 비현실적
- **방법**: 깨끗한 음성에 PR2 시험 환경에서 측정한 채널 응답과 잡음을 합쳐 학습(환경 기반 학습). 머리 회전·이동 중 로봇 위 Kinect로 스피커 재생과 실제 사람 발화를 각각 녹음해 평가
- **데이터셋**: 자체 PR2 녹음 (공개 여부 미확인)
- **결과**: 공개 음성 인식 API 대비 WER이 재생 음성에서 26% 이상, 사람 발화에서 38% 이상 낮음(2018년 당시 API 기준)
- **Physical AI 시사점**: 범용 API보다 대상 로봇의 음향에 맞춘 소량 적응이 유리하다는 초기 근거. 현재의 대형 모델에도 성립하는지는 재검증 필요
- **링크**: https://doi.org/10.1145/3171221.3171280 (웹 검색 결과로 확인)
