# Vision-Language Models on the Edge for Real-Time Robotic Perception
- **저자**: Sarat Ahmad, Maryam Hafeez, Syed Ali Raza Zaidi (University of Leeds) / arXiv 2601.14921 (2026-01-21, cs.RO)
- **문제**: 휴머노이드 음성·시각 대화에서 클라우드 VLM 추론은 지연이 커 실시간 상호작용이 어려움
- **방법**: Unitree G1을 데이터 원천으로, 머리 4마이크 배열로 사용자 음성을 받아 ASR로 텍스트화 → WebRTC로 영상·질의를 ORAN/MEC 엣지 서버의 VLM에 전송 → 응답을 TTS로 재생하는 양방향 음성 파이프라인
- **데이터셋/벤치마크**: 표준 벤치마크 + G1로 실험실에서 수집한 Q&A 200쌍(HRI 5개 영역). 데이터 공개 여부 미확인
- **결과** (초록 기준): LLaMA-3.2-11B-Vision을 엣지에 두면 정확도는 클라우드 수준을 유지하며 종단 지연 5% 감소. Qwen2-VL-2B는 1초 미만 응답, 지연 절반 이상 감소, 대신 정확도 하락. ASR 모듈 종류·인식 오류율은 검색 결과로 확인 못 함(미확인)
- **Physical AI 시사점**: G1 탑재 4마이크 → ASR → VLM 구조의 실제 배치 사례. 다만 ASR은 블랙박스로 쓰여 로봇 ego-noise나 원거리 인식 평가는 없음 → 음성 직접 입력 VLA(VLAS, Speech-π0.5)와 대비되는 계단식 구조의 기준점
- **링크**: https://arxiv.org/abs/2601.14921
