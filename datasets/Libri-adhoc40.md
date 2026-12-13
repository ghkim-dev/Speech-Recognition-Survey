# Libri-adhoc40: 동기화된 분산(ad-hoc) 마이크 40개 실녹음 코퍼스
- **언어**: 영어 (LibriSpeech train-clean-100 / dev-clean / test-clean 재생, 331화자)
- **규모**: 채널당 약 110시간 × 41채널(사무실 40 + 무향실 1) ≈ 4,510시간. 학습 100시간(251화자, 스피커 위치 9곳), dev 5시간(40화자), test 5시간(40화자, 각 4개 위치) (GitHub README)
- **녹음 환경/특징**: 실제 사무실(높이 4.2m, T60 약 900ms, 잡음 적음, 16kHz)에 같은 기종 무지향 마이크 40개를 흩어 놓고 강하게 동기화해 녹음. 학습과 dev/test의 마이크 배치가 다름. 무향실에서 40cm 거리로 다시 녹음한 깨끗한 정답 신호 제공. 후속 논문 기준 방 크기 약 9.8×10.3×4.2m, 화자-마이크 거리 0.8~7.4m
- **Physical AI 활용 포인트**: 스마트홈 기기·로봇 여러 대에 흩어진 마이크를 묶어 쓰는 분산 원거리 ASR, 채널 선택, 다채널 화자 인증 연구용. 강한 잔향(T60 0.9초) 실내 조건이라 로봇 실내 인식 평가에 적합
- **라이선스/연구 이용**: GitHub 저장소 GPL-3.0 표기. 원천 음성 LibriSpeech는 CC BY 4.0(일반 정보). 데이터 자체에 GPL을 적용한 것이어서 재배포 조건 해석은 미확인
- **접근 방식**: 공개(GitHub → Dropbox). README 캡처 시점에는 dev·test만 내려받을 수 있고 학습·무향실 데이터는 "곧 공개"로 표기 → 현재 공개 여부 미확인
- **주요 사용 논문**: [Libri-adhoc40: A dataset collected from synchronized ad-hoc microphone arrays (arXiv 2103.15118, IEEE 2021)](../papers/2021-Libri-adhoc40.md)
- **출처**: https://github.com/ISmallFish/Libri-adhoc40 , https://arxiv.org/abs/2103.15118
