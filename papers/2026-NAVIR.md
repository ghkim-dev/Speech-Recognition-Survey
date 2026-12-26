# NAVIR: Neuromorphic Audio-Visual Speech Recognition for Robust Human-Robot Interaction on Edge Hardware
- **저자**: Leonidas Delimpasis, Panagiota Moraiti, Antonis Porichis, Panos Chatzakos, Michail Karamousadakis / arXiv 2609.24391, 2026-09
- **문제**: 산업 현장 소음에서 음성 단독 로봇 명령 인식의 성능 저하
- **방법**: BrainChip Akida(AKD1000) 뉴로모픽 칩의 연산 제약에 맞춘 end-to-end 시청각 ASR. Raspberry Pi 5 + AKD1000 구성
- **데이터셋**: 공개 GRID, 자체 NAVIR 코퍼스(로봇 조작 명령 183종, 약 39단어, 화자 2명, 내부용·공개 여부 미확인)
- **결과(양자화 모델)**: NAVIR 코퍼스 명령 정확도 98.6%, WER 1.5%. GRID 잡음 조건 WER은 미등장 화자 14.0%, 중복 화자 3.3%
- **해석 주의**: NAVIR 코퍼스는 화자 2명에 문장 단위 분할이라 새로운 화자에 대한 일반화를 보여주지 않음
- **Physical AI 시사점**: 제한 어휘 로봇 명령을 저전력 엣지 칩에서 처리하는 시청각 접근
- **링크**: https://arxiv.org/abs/2609.24391
