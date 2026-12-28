# IHBench (Interruption Handling Benchmark)
- **언어**: 영어로 추정(미확인)
- **규모**: 업무 영역 10개, 끼어들기 유형 6종. 대화 수·시간 미확인
- **녹음 환경/특징**: 단계가 정해진 업무 대화의 발화 중간에 끼어들기를 넣고, 끼어들기마다 채점 기준을 제공. 음성이 합성인지 실녹음인지 미확인
- **Physical AI 활용 포인트**: 멈춘 뒤 **올바른 단계로 돌아가는지**, 이미 들은 내용을 반복하지 않는지 평가. 작업 순서를 안내하는 로봇의 대화 관리 평가에 응용 가능. 기업용 음성 에이전트 대상이라 로봇 동작·음향은 다루지 않음
- **라이선스/연구 이용**: 데이터 CC BY 4.0(2차 확인), 평가 코드 Apache 2.0(README 확인) → 연구 이용 가능
- **접근 방식**: 공개 (Hugging Face `bosonai/ihbench`)
- **주요 사용 논문**: [IHBench (AAAI 2027 채택)](../papers/2026-IHBench.md)
- **출처**: https://github.com/boson-ai/ihbench (README 직접 확인), https://huggingface.co/datasets/bosonai/ihbench , https://arxiv.org/abs/2606.19595
