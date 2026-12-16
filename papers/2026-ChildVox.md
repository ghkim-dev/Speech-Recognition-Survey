# ChildVox: A Speech, Audio, and Large Audio-Language Model Benchmark in Understanding and Characterizing Sound across Childhood
- **저자**: Tiantian Feng 외 (USC ISI 등) / arXiv 2605.29257 (2026-05 제출, 심사 중 프리프린트)
- **문제**: 출생~학령기 아동의 음향 의사소통(생리음, 비언어 발성, 옹알이 음절, 말)을 통합 평가하는 벤치마크가 없음
- **방법**: 아동 중심 오디오·음성 데이터셋 17개(HF 페이지는 15개 이상으로 표기)에서 20개 이상 하위 과제를 묶어 SSL(SSAST), ASR(Whisper-Small·Large v3), 대형 오디오-언어 모델(Qwen2-Audio-Instruct, AudioFlamingo 3)을 비교
- **결과**: 음성 수준 과제는 Whisper Large가 우세하고, 비언어 발성 등은 오디오 SSL 모델이 음성 모델이 놓치는 정보를 포착. 세부 수치·포함 데이터셋 목록은 원문 미확인
- **데이터셋**: 17개 아동 데이터셋 통합(목록 미확인)
- **Physical AI 시사점**: 가정·돌봄 로봇이 아동의 말뿐 아니라 울음·비언어 발성까지 이해해야 하는 경우, ASR 단독이 아니라 오디오 SSL+LALM 조합이 필요함을 보여주는 근거. 영유아 대상 로봇의 청각 인식 평가 틀로 참고 가능
- **링크**: https://arxiv.org/abs/2605.29257 , https://tiantiaf0627.github.io/childvox/ , https://huggingface.co/papers/2605.29257
