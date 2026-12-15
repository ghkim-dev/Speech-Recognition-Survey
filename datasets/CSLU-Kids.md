# CSLU: Kids' Speech Version 1.1 (LDC2007S18, "OGI Kids")
- **언어**: 영어 (미국 오리건주 Forest Grove 학군)
- **규모**: 유치원~10학년 아동 약 1,100명(학년별 약 100명). LDC 배포본 1,017개 파일, 화자당 약 8~10분. 총 시간은 공식 수치 미확인(화자 수×분량으로 추산하면 150~180시간이나 파일 수와 화자 수가 맞지 않아 미확인 처리). ESPnet 벤치마크에서는 OGI Script+Spontaneous 합계 약 100시간(5~15세, 필터링 후)을 사용
- **녹음 환경/특징**: 학교에서 녹음한 낭독(prompted, 단어·문장·숫자열)과 자발 발화(spontaneous) 두 부분. 16 kHz. 마이크 종류는 미확인
- **Physical AI 활용 포인트**: 유치원생부터 고등학생까지 연령 범위가 넓어, 소셜·교육 로봇에서 연령별 인식 성능 편차를 점검하는 기준 세트. 낭독 부분은 짧은 명령어형 발화에 가까워 아동 음성 명령 인식(KWS·제한 명령) 평가에 응용 가능. MyST(8~10세)가 다루지 못하는 저연령 구간을 보완
- **라이선스/연구 이용**: LDC "CSLU Agreement". 회원·비회원 모두 신청 가능, 비용은 로그인 후 표시(미확인). 상업 이용 조건 미확인
- **접근 방식**: LDC (유료 가능성, 미확인)
- **주요 사용 논문**: Shobaki 외 (ICSLP 2000, "The OGI Kids' Speech Corpus and Recognizers", 원문 미확인), [Child ASR in ESPnet 벤치마크 (WOCCI 2025)](../papers/2025-ESPnet-Child-ASR-Benchmark.md), lhotse `cslu_kids` 레시피 제공
- **출처**: https://catalog.ldc.upenn.edu/LDC2007S18 , https://lhotse.readthedocs.io/en/v1.22/_modules/lhotse/recipes/cslu_kids.html , https://en.wikipedia.org/wiki/List_of_children%27s_speech_corpora
