# SID-Bench
- **언어**: 영어, 중국어
- **규모**: 총 3,700개. 영어 1,600(끼어들기 1,100/비끼어들기 500), 중국어 1,600(동일 비율), 무음·잡음 500. 영어 클립 0.36~22.0초(평균 3.74초), 무음·잡음 클립 평균 13.0초
- **녹음 환경/특징**: 합성 혼합이 아닌 실제 사람 간 대화 기반. 진짜 끼어들기, 단순 맞장구, 모호한 경우를 구분하고 무음·잡음 음성을 부정 예로 포함
- **Physical AI 활용 포인트**: 로봇이 말하는 중 들린 소리가 멈춰야 할 끼어들기인지 판별하는 평가용. 잡음 부정 예가 있어 오정지율 점검에 적합
- **라이선스/연구 이용**: 미확인(README에도 표기 없음). 원천에 Switchboard(LDC)가 포함되며, 영어 원천이 MagicData의 English Duplex Conversation Training Dataset(MDT-AF069)이므로 원천 조건도 확인 필요
- **접근 방식**: 공개 (Hugging Face `kxxia/SID-bench`, GitHub `xkx-hub/SID-bench`)
- **주요 사용 논문**: [Semantic-Aware Interruption Detection (arXiv 2603.24144)](../papers/2026-SID-Bench-Interruption-Detection.md)
- **출처**: https://github.com/xkx-hub/SID-bench (README 직접 확인), https://huggingface.co/datasets/kxxia/SID-bench , https://arxiv.org/abs/2603.24144 (웹 검색 결과로 확인)
