# Joint Localization and Classification of Multiple Sound Sources Using a Multi-task Neural Network
- **저자**: Weipeng He, Petr Motlicek, Jean-Marc Odobez (Idiap, EPFL) / Interspeech 2018, Hyderabad, pp. 312-316 (DOI 10.21437/Interspeech.2018-1269)
- **문제**: 로봇 ego-noise가 크고, 음원 수를 모르며, 방향성 있는 비음성 간섭원(TV·스피커 잡음 등)이 섞인 환경에서 "어느 방향에서 사람이 말하는가"를 찾아야 함. 위치 추정 → 빔포밍 → 음성/비음성 분류를 차례로 하는 파이프라인은 앞단 오류가 누적됨
- **방법**: 4채널 STFT 원신호를 입력으로 받는 다중 과제 신경망. 공유 몸통 뒤 두 출력 갈래가 방향별 (1) 음원 존재 가능도, (2) 음성/비음성 가능도를 동시에 출력. 시간 문맥을 추가한 변형(MTNN-CTX) 포함
- **데이터셋**: Pepper 실녹음(스피커 재생 세트·사람 화자 세트) — [SSLR](../datasets/SSLR.md) 계열 녹음으로 추정(포스터 기준, 분할 세부 미확인)
- **결과**: 포스터 표 기준 음성/비음성 분류 점수(스피커/사람 세트) MTNN-CTX 0.96/0.89, MTNN 0.95/0.85, 순차 파이프라인(SSL+BF+SNS) 0.80/0.68. 지표 이름(정확도 또는 AP 등)은 원문을 직접 확인하지 못해 미확인. 음성 음원 위치 추정도 분리 방식보다 크게 우수
- **Physical AI 시사점**: 로봇이 TV·기계음이 아닌 "사람 목소리 쪽"으로 고개를 돌리게 하는 앞단을 단일 신경망으로 묶은 사례. ICRA 2018 위치 추정([2018-DNN-Multi-Speaker-Localization-Pepper](2018-DNN-Multi-Speaker-Localization-Pepper.md))의 확장이며, 방향별 VAD를 KWS·ASR 앞에 두는 Direction-Aware KWS([2026-Direction-Aware-KWS-Spatial-Priors](2026-Direction-Aware-KWS-Spatial-Priors.md)) 같은 최근 흐름의 초기 형태
- **링크**: https://www.isca-archive.org/interspeech_2018/he18b_interspeech.html , https://idiap.ch/~whe/publication/ssl-sns-multitask/ , https://infoscience.epfl.ch/record/256280
