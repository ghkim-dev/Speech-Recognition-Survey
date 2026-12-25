# A Noise-Robust Turn-Taking System for Real-World Dialogue Robots: A Field Experiment
- **저자**: Koji Inoue 외 (교토대) / IROS 2025 (IEEE), DOI 10.1109/IROS60139.2025.11246533, arXiv 2503.06241
- **문제**: 실환경 잡음에서 차례 교환 예측이 불안정하고 ASR 종료 대기로 응답이 느림
- **방법**: VAP(Voice Activity Projection) 모델을 잡음 환경을 모사한 다조건 데이터로 학습(MC-VAP). 쇼핑몰 길 안내 로봇에 배치해 클라우드 ASR 기반 응답과 이틀간(방식당 하루) 비교
- **데이터셋**: 학습·현장 데이터 구성과 공개 여부 미확인
- **결과**: 응답 지연이 유의하게 감소. 2차 요약 기준 로봇 응답 평균 1.15초 대 기준 2.14초(원문 미확인). 방식별로 날짜가 달라 날짜 효과를 배제하기 어려움
- **Physical AI 시사점**: ASR 앞단의 음향 기반 차례 예측이 실제 로봇에서 효과를 보인 현장 근거. 잡음 다조건 학습은 바로 적용 가능한 방법
- **링크**: https://arxiv.org/abs/2503.06241 , https://sap.ist.i.kyoto-u.ac.jp/lab/bib/intl/INO-IROS25.pdf (웹 검색 결과로 확인)
