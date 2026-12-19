# Challenges in Automatic Speech Recognition for Adults with Cognitive Impairment
- **저자**: Michelle Cohn 외 5명 / **CHI 2026** (DOI 10.1145/3772318.3791581, arXiv 2602.23436)
- **문제**: 음성 비서·대화형 에이전트가 고령자 돌봄에 쓰이지만, 인지 장애가 있는 사용자의 발화에서 ASR이 얼마나 실패하는지와 그 음향적 원인이 불분명
- **방법**: 고령자 83명(인지 정상·MCI·치매)이 Amazon Alexa에 낭독한 명령을 ASR로 인식하고, 집단별 오류와 음향 특징(강도, 음질, 쉼 비율 등)의 관계를 분석
- **데이터셋/벤치마크**: DementiaBank Voice Assistant(VAS) 코퍼스(2차 자료 기준)
- **결과**: 치매 집단에서 ASR 오류가 유의하게 높음. 발화 강도·음질(voice quality)·쉼 비율(pause ratio)이 ASR 정확도를 예측. 사용 ASR 모델과 집단별 WER 수치는 미확인
- **Physical AI 시사점**: 돌봄 로봇 설계 시 (1) 화자 개인화 ASR, (2) 사람 개입형(human-in-the-loop) 전사 수정, (3) 상호작용 수준 개인화(재질문·확인 전략)를 제안. 12-18 Escolano 2024(로봇 거리·억양 열화)와 함께, 고령자 ASR 열화 요인을 "화자 측 음향 특성"으로 정량화한 근거
- **링크**: https://arxiv.org/abs/2602.23436 , https://api.crossref.org/works/10.1145%2F3772318.3791581 (웹 검색 결과로 확인, arxiv.org 직접 접속 불가)
