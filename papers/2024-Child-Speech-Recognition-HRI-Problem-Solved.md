# Child Speech Recognition in Human-Robot Interaction: Problem Solved?
- **저자**: Ruben Janssens, Eva Verhelst, Giulio Antonio Abbo, Qiaoqiao Ren, Maria Jose Pinto Bernal, Tony Belpaeme (Ghent University – imec, IDLab-AIRO) / ICSR 2024 (Odense, LNCS Social Robotics, DOI 10.1007/978-981-96-3519-1_43), arXiv 2404.17394
- **문제**: 2017년 Kennedy 외(HRI 2017, DOI 10.1145/2909824.3020229)는 당시 상용 ASR이 아동 발화를 거의 인식하지 못한다고 보고(최고인 Google이 제한 발화 11.8%, 자발 발화 약 6% 문장 정답). 7년 사이 음성 기반 모델 등장 후 상황이 달라졌는지 재평가
- **방법**: 2017년 연구의 아동 녹음(스튜디오 마이크 Rode NT1-A, 휴대 녹음기 Zoom H1, NAO 로봇 전면 마이크 2개, 수작업 전사)을 Microsoft Azure, Google Cloud Speech-to-Text, OpenAI Whisper(faster-whisper)로 다시 평가. 구조화된 상호작용에서는 예상 문구로 프라이밍(prompt)하는 효과도 측정
- **결과**: Whisper가 상용 클라우드 서비스보다 뚜렷이 우수. 최고 모델이 문장의 60.3%를 정확히 인식(사소한 문법 차이 허용), 로컬 GPU에서 1초 미만 전사. 특정 문구 프라이밍 시 추가 향상(초록 기준, 세부 WER은 원문 미확인)
- **데이터셋**: 2017년 연구의 아동 녹음(NAO 마이크 포함). 공개 여부는 확인 못 함 → 미확인
- **Physical AI 시사점**: 로봇 탑재 마이크 조건을 포함한 아동 ASR의 7년간 개선 폭을 정량화. 로컬 GPU에서 실시간 수준으로 동작해 클라우드 없는 소셜 로봇 배치가 가능해졌으나, 60% 수준이라 대화 설계(제한 응답, 프라이밍)가 여전히 필요함
- **링크**: https://arxiv.org/abs/2404.17394 , https://imec-publications.be/entities/publication/031c266c-ea25-4084-866b-f1136601d21c/full
