# The CMU Kids Corpus (LDC97S63)
- **언어**: 영어 (미국 피츠버그 지역 초등학생)
- **규모**: 아동 76명(남 24, 여 52), 약 6~11세(1~3학년 중심, 11세 1명은 6학년), 문장 낭독 발화 5,180개(LDC 문서 기준). 두 하위 세트: 44명·3,333발화 / Fort Pitt School 32명·1,847발화(출처별 집계가 달라 확인 필요). 총 시간은 미확인
- **녹음 환경/특징**: 읽기 지도 소프트웨어(CMU LISTEN 프로젝트 계열) 개발용으로 수집된 문장 낭독. 읽기 오류·비유창 발화가 섞여 있음. 마이크·샘플링 레이트는 원문 미확인
- **Physical AI 활용 포인트**: 규모는 작지만 저학년(6~8세) 낭독 발화가 중심이라, 교육·소셜 로봇에서 "아동이 문장을 따라 읽는" 상호작용 평가나 MyST(8~10세)·CSLU Kids 학습 모델의 저연령 일반화 점검용 소규모 테스트셋으로 적합
- **라이선스/연구 이용**: LDC 개인용·기관용 CMU Kids Agreement. 언어학 연구·개발(음성인식, NLP 등) 목적 이용으로 한정, 개인 사용자의 접근도 소속 기관이 통제해야 함. 상업 이용 조건·비용 미확인
- **접근 방식**: LDC (LDC97S63, 회원·비회원 신청)
- **주요 사용 논문**: lhotse `cmu_kids` 레시피 제공. 아동 ASR 연구에서 보조 평가셋으로 쓰임(구체적 대표 논문 미확인)
- **출처**: https://catalog.ldc.upenn.edu/LDC97S63 , https://catalog.ldc.upenn.edu/docs/LDC97S63/KIDS.TXT , https://catalog.ldc.upenn.edu/license/cmu-kids-individual-agreement.pdf , https://lhotse.readthedocs.io/en/v1.22/_modules/lhotse/recipes/cmu_kids.html
