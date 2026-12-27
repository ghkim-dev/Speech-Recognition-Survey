# Late Breaking Results: Audio-Language-Action Models with Direct Speech Conditioning for Robotic Manipulation (Speech-π0.5)
- **저자**: Enfu Nan 외 7명 (Pu Zhao 포함, Northeastern University·EmbodyX. 전체 저자 미확인) / arXiv 2610.33866 (2026-10-24 제출, DAC 2026 Late Breaking Results)
- **문제**: ASR → 텍스트 → VLA 파이프라인은 지연이 크고 인식 오류가 행동 오류로 전파됨
- **방법**: π0.5(Physical Intelligence) 기반. 고정(frozen) Whisper-large-v3 음성 인코더 출력을 32개 VLM 토큰으로 투영해 음성을 바로 행동으로 연결. 로봇 도메인 TTS로 약 30개 목소리, 10만 개 명령을 합성하고 과제 어휘와 섞어 학습
- **데이터셋/벤치마크**: LIBERO (음성 명령은 TTS 합성)
- **결과**: ASR 파이프라인 대비 응답 지연 약 3배 감소, LIBERO 과제 성공률은 비슷한 수준 유지(초록 기준). 처음 보는 억양에서도 강건하며, 단일 어댑터 방식은 크게 떨어짐. LIBERO 정확한 성공률 수치는 확인 못 함 → 미확인
- **Physical AI 시사점**: 11-30까지 "미검증"으로 남았던 항목의 서지 확인. VLAS(2025)를 잇는 음성 직접 입력 VLA로, 범용 VLA(π0.5)에 음성을 붙인 사례. 실녹음·로봇 자체 잡음 조건 평가는 확인되지 않음
- **링크**: https://dl.acm.org/doi/10.1145/3770743.3807726 , https://arxiv.org/abs/2610.33866 , https://arxiv.org/abs/2504.16054 (π0.5)
