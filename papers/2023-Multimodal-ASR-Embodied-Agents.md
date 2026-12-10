# Multimodal Speech Recognition for Language-Guided Embodied Agents
- **저자**: Allen Chang 외 (USC 계열, 저자 전체 목록 미확인) / Interspeech 2023 (arXiv 2302.14030)
- **문제**: 체화 에이전트 벤치마크는 대부분 텍스트 명령을 가정함. 실제 음성 명령은 ASR 오류가 생기는데, 음성 입력이 있는 체화 학습 데이터셋이 부족함
- **방법**: 에이전트가 보는 시각 정보를 ASR에 함께 넣는 멀티모달 ASR. 음향 잡음은 발화 단어를 체계적으로 가리는(masking) 방식으로 흉내 냄
- **데이터셋/벤치마크**: ALFRED 가정 작업 명령을 TTS로 합성한 음성 명령 세트(자체 구축). 코드 공개(GitHub Cylumn/embodied-multimodal-asr), 합성 음성 세트 공개 범위는 미확인
- **결과**: 가려진 단어를 단일 모달 대비 최대 30% 더 복원. 멀티모달 ASR 전사를 따르면 텍스트로 학습한 에이전트의 작업 완료율이 올라감(초록 기준, 조건별 수치 미확인)
- **Physical AI 시사점**: 로봇이 보고 있는 장면으로 ASR 오류를 줄이는 방향. 음성 직결 VLA(VLAS·SVA)와 달리 ASR을 남겨 두고 시각으로 보강하는 cascade 계열의 기준점
- **링크**: https://arxiv.org/abs/2302.14030 , https://www.isca-archive.org/interspeech_2023/chang23c_interspeech.html , https://github.com/Cylumn/embodied-multimodal-asr
