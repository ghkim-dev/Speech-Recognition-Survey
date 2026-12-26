# Late Breaking Results: Audio-Language-Action Models with Direct Speech Conditioning for Robotic Manipulation (Speech-π0.5)
- **저자**: Enfu Nan, Pu Zhao 외 (Northeastern University, EmbodyX) / DAC 2026 Late Breaking Results, arXiv 2610.33866
- **문제**: ASR → VLA 직렬 구조의 지연과 오류 전파
- **방법**: π0.5 기반. 음성 프레임을 오디오 토큰으로 직접 투영하고, 오디오·태스크 LoRA를 분리해 2단계 학습
- **데이터셋/벤치마크**: LIBERO
- **결과**: ASR 파이프라인 대비 응답 지연 1/3 수준(초록의 3배 단축), LIBERO 성공률은 "경쟁력 있는" 수준으로 보고(구체 수치 미확인). 미등장 억양에서 단일 어댑터보다 강건
- **Physical AI 시사점**: [VLAS](2025-VLAS.md)에 이어 전사 없이 음성을 행동에 직결하는 흐름. 지연을 주요 지표로 삼음
- **링크**: https://arxiv.org/abs/2610.33866 , https://dl.acm.org/doi/10.1145/3770743.3807726
