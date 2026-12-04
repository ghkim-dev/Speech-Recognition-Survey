# Open-Set Ego-Noise Separation for Legged-Robot Audition via Annotation-Free Adaptation and Pretrained-Model Transfer
- **저자**: Koki Shoda 외 (The University of Tokyo, 공저자 전체 미확인) / arXiv 2609.07440 (2026-09, 게재 학회 미확인)
- **문제**: 다리형 로봇(휴머노이드·사족)의 발걸음 충격·모터 잡음(ego-noise)은 제거하되, 미리 정해지지 않은 환경음(사람 목소리 포함)은 보존해야 함. 기존 방법은 ego-noise만 따로 녹음한 깨끗한 데이터나 클립 단위 수동 라벨이 필요
- **방법**: (1) 로봇 녹음에서 텍스트 프롬프트 임베딩으로 ego-noise가 지배적인 클립을 자동 채굴(라벨 없음), (2) 대규모 음향 이벤트 데이터의 소리와 섞어 학습 쌍 생성, (3) 범용 제로샷 분리 모델(DiT 기반)을 대상 로봇에 전이 적응(Transfer-DiT). 마이크·녹음기를 충격 흡수 마운트로 로봇에 부착해 구조 진동 전달을 줄임
- **데이터셋**: Unitree G1(휴머노이드)·Go1(사족) 자체 녹음 + 공개 음향 이벤트 데이터(이름 미확인). 녹음 데이터 공개 여부·규모 미확인
- **결과**: 프로젝트 페이지 기준 -6/0/+6 dB SNR에서 G1·Go1 ego-noise로 평가, ego-noise 단독 녹음이나 수동 라벨 없이 적응이 가능함을 보임. 정량 수치·ASR(WER) 평가 여부는 원문 미확인
- **공개 여부**: 코드 GitHub(kokieto/EgoNoiseSeparation), G1·Go1 체크포인트 Hugging Face 공개(라이선스 미확인)
- **Physical AI 시사점**: 이번 조사에서 처음 확인한 **Unitree G1 탑재 마이크 ego-noise 연구**. "휴머노이드 탑재 마이크 음성 데이터" 후보에 가장 가까운 2026년 결과지만 음성 인식이 아닌 분리 과제임. 기종별 잡음 라벨 없이 범용 분리 모델을 붙이는 방식이라, 새 로봇마다 ego-noise 데이터를 따로 모아야 했던 기존 흐름([2023-Partially-Adaptive-Ego-Noise-Reduction](2023-Partially-Adaptive-Ego-Noise-Reduction.md), [2024-Drone-SE-Adapter](2024-Drone-SE-Adapter.md))의 비용 문제를 줄이는 방향
- **링크**: https://arxiv.org/abs/2609.07440 , https://huggingface.co/kokieto/EgoNoiseSeparation
