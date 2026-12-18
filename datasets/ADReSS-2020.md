# ADReSS 2020 (Alzheimer's Dementia Recognition through Spontaneous Speech)
- **언어**: 영어 (미국 고령자)
- **규모**: 156명(AD 78명·비AD 78명), 학습 108명(54/54)·테스트 48명(24/24, 2차 논문 기준). 분할 음성 세그먼트 비AD 1,955개·AD 2,122개. 총 시간은 미확인
- **녹음 환경/특징**: DementiaBank Pitt 코퍼스에서 연령·성별 균형을 맞춰 추린 부분집합. Boston Diagnostic Aphasia Examination의 Cookie Theft 그림 묘사 과제. 음향 전처리(잡음 제거·음량 정규화) 및 CHAT 전사 제공
- **Physical AI 활용 포인트**: 돌봄 로봇·스마트 스피커에서 고령 사용자의 자발 발화 ASR + 인지 상태 선별을 같은 입력으로 수행하는 연구의 표준 벤치마크. 균형 잡힌 소규모 평가셋이라 ASR 오류가 하위 분류(AD 검출)에 미치는 영향 분석에 적합
- **라이선스/연구 이용**: DementiaBank 회원 전용(연구·교육 목적). 상업 이용 조건 미확인
- **접근 방식**: 신청 (DementiaBank 회원 가입 후 TalkBank ADReSS 2020 페이지에서 학습·테스트 데이터 접근)
- **주요 사용 논문**: Luz, Haider, de la Fuente, Fromm, MacWhinney, "Alzheimer's Dementia Recognition through Spontaneous Speech: The ADReSS Challenge", Interspeech 2020 (arXiv 2004.06833) — 과제: AD/정상 분류, MMSE 회귀. 34팀 참가
- **비고**: 48명 테스트셋은 표본 하나 차이로 정확도가 약 2% 흔들려 평가가 불안정하다는 지적(arXiv 2409.16322)이 있음. 일부 2차 자료는 테스트를 54명으로 적고 있어 공식 수치는 원문 확인 필요
- **출처**: https://dementia.talkbank.org/ADReSS-2020 , https://www.isca-archive.org/interspeech_2020/luz20_interspeech.html , https://arxiv.org/abs/2004.06833 , https://www.frontiersin.org/articles/10.3389/fcomp.2021.642517/full (웹 검색 결과로 확인, 직접 접속 불가)
