# WildASR
- **언어**: 영어·중국어·일본어·한국어
- **규모**: 미확인
- **녹음 환경/특징**: 전부 실제 사람 음성으로 구성한 진단용 벤치마크. 환경 열화 / 화자 집단 변화 / 언어적 다양성의 3축으로 강건성을 나누어 측정. 세부 조건: 잔향·원거리·전화 코덱·잡음 구간(noise gap)·클리핑 / 아동·고령자·억양 / 짧은 발화·불완전 음성·코드 스위칭
- **Physical AI 활용 포인트**: 로봇 전용은 아니지만, 배치 전에 ASR 약점을 요인별로 점검하는 용도. 부분·열화 입력에서의 환각(말하지 않은 내용 생성)은 로봇 오작동으로 직결
- **라이선스/연구 이용**: Apache 2.0 (HF 카드는 검색 결과로, 코드 저장소 LICENSE는 원문으로 확인). 카드에 "라이선스가 정리되는 대로 분할·언어 추가"라고 적혀 있어 원천 코퍼스별 조건 확인 필요
- **접근 방식**: 공개 (Hugging Face `bosonai/WildASR`, 평가 코드 GitHub `boson-ai/WildASR-public`)
- **주요 사용 논문**: [Back to Basics (arXiv 2603.25727)](../papers/2026-WildASR.md)
- **출처**: https://github.com/boson-ai/WildASR-public (README 원문 확인) , https://huggingface.co/datasets/bosonai/WildASR , https://arxiv.org/abs/2603.25727 (웹 검색 결과로 확인)
