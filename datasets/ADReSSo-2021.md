# ADReSSo 2021 (ADReSS, speech only)
- **언어**: 영어 (미국 고령자)
- **규모**: 진단(diagnosis) 과제 학습 166명·테스트 71명(2차 자료 기준. 학습 내역은 AD 87/정상 79와 83/83 두 가지 보고가 엇갈림). 진행(progression) 과제 데이터 규모는 미확인. 총 시간 미확인
- **녹음 환경/특징**: DementiaBank 기반. 진단 과제는 Cookie Theft 그림 묘사, 진행 과제는 언어 유창성(fluency) 과제로 기준 시점~2년 후 MMSE 5점 이상 하락 여부를 decline/no_decline으로 라벨링. 정상 잡음 제거·음량 정규화 전처리. **수동 전사 미제공(오디오만)** — ASR을 거쳐야 언어 특징을 쓸 수 있음
- **Physical AI 활용 포인트**: 전사 없이 오디오만 주어지는 설정이라 실제 돌봄 로봇 파이프라인(ASR → 언어 특징 → 인지 선별)과 구조가 같음. ASR 품질이 하위 과제 성능을 좌우하는 정도를 측정하는 벤치마크로 활용
- **라이선스/연구 이용**: DementiaBank 회원 전용(연구·교육 목적). 상업 이용 조건 미확인. 테스트 라벨은 챌린지 당시 비공개
- **접근 방식**: 신청 (DementiaBank 회원 가입 후 TalkBank ADReSSo 2021 페이지)
- **주요 사용 논문**: Luz 외, "Detecting cognitive decline using speech only: The ADReSSo Challenge", Interspeech 2021 (arXiv 2104.09356) — 과제: AD 분류, MMSE 회귀, 인지 저하 예측. 음향+언어 결합 기준선 AD 분류 정확도 78.87%, MMSE RMSE 5.28
- **출처**: https://dementia.talkbank.org/ADReSSo-2021 , https://www.isca-archive.org/interspeech_2021/luz21_interspeech.html , https://arxiv.org/abs/2104.09356 (웹 검색 결과로 확인, 직접 접속 불가)
