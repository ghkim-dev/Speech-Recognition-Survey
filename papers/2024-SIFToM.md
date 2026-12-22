# Pragmatic Embodied Spoken Instruction Following in Human-Robot Collaboration with Theory of Mind (SIFToM)
- **저자**: Lance Ying, Xinyi Li, Shivam Aarya, Yizirui Fang, Yifan Yin, Jason Xinyu Liu, Stefanie Tellex, Joshua B. Tenenbaum, Tianmin Shu / arXiv 2409.10849 (2024-09, v2 2025-10). 학회 게재 여부 미확인. v1 제목은 "SIFToM: Robust Spoken Instruction Following through Theory of Mind"
- **문제**: 잡음과 불명확한 발화 때문에 음성 지시를 글자 그대로 받아쓰면 로봇이 의도를 놓침
- **방법**: VLM으로 장면 그래프·행동 순서를 구성하고, 모델 기반 심적 상태(목표·계획) 추론으로 불명확한 지시의 의도를 복원
- **데이터셋/벤치마크**: [UnclearInstruct](../datasets/UnclearInstruct.md), 실제 주방의 Stretch 로봇 평가
- **결과**: 경량 Gemini 2.5 Flash + SIFToM이 Gemini 2.5 Pro를 앞서고 사람 수준에 근접(저자 보고). 세부 수치 미확인
- **Physical AI 시사점**: ASR 자체를 개선하지 않고 상황 맥락으로 인식 오류를 복구하는 접근. 음성 직결 VLA의 대안
- **링크**: https://arxiv.org/abs/2409.10849 (웹 검색 결과로 확인)
