# Detecting cognitive decline using speech only: The ADReSSo Challenge
- **저자**: Saturnino Luz, Fasih Haider, Sofia de la Fuente, Davida Fromm, Brian MacWhinney / **Interspeech 2021** (arXiv 2104.09356)
- **문제**: ADReSS 2020은 수동 전사를 제공해 실제 배포 환경(전사 없음)과 괴리가 있음
- **방법**: 오디오만 제공하는 3개 과제 — AD 분류, MMSE 회귀, 2년 내 인지 저하(MMSE 5점 이상 하락) 예측. 진단은 Cookie Theft 그림 묘사, 진행은 유창성 과제
- **데이터셋/벤치마크**: ADReSSo 2021 (진단 학습 166명·테스트 71명, 2차 자료 기준)
- **결과**: 음향+언어(ASR 전사) 결합 기준선 AD 분류 78.87%, MMSE RMSE 5.28
- **Physical AI 시사점**: "ASR → 언어 특징 → 판단" 연쇄를 그대로 평가하므로 고령자 ASR 성능이 상위 과제에 미치는 영향을 정량화할 수 있는 벤치마크. 돌봄 로봇의 상시 대화 기반 인지 모니터링 설계 근거
- **링크**: https://www.isca-archive.org/interspeech_2021/luz21_interspeech.html , https://arxiv.org/abs/2104.09356 (웹 검색 결과로 확인)
