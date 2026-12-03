# Deep Neural Networks for Multiple Speaker Detection and Localization
- **저자**: Weipeng He, Petr Motlicek, Jean-Marc Odobez (Idiap, EPFL) / IEEE ICRA 2018, arXiv 1711.11565
- **문제**: 로봇 ego-noise와 겹친 발화가 있는 실제 환경에서, 화자 수를 모른 채 여러 화자를 동시에 검출·위치 추정해야 함. 기존 공간 스펙트럼 방법(MUSIC·SRP 계열)은 이런 조건에서 약함
- **방법**: GCC-PHAT(및 GCC 필터뱅크) 특징을 입력으로, 방향별 음원 존재 가능도(likelihood)를 출력하는 신경망. 구조 3종 비교: MLP-GCC, CNN-GCCFB, 2단계 TSNN-GCCFB. 출력 가능도에서 피크를 찾아 화자 수와 방향을 동시에 결정
- **데이터셋**: [SSLR](../datasets/SSLR.md) — Pepper 머리 4마이크 실녹음(약 24시간 이상, 동시 화자 최대 2명)을 직접 수집·공개
- **결과**: 오차 5° 이내를 정답으로 하는 precision-recall 평가에서 제안 방법들이 공간 스펙트럼 기반 방법보다 크게 우수, 2단계 네트워크(TSNN)가 가장 좋음. 포스터 요약 기준 recall·precision 90% 이상(조건별 정확 수치는 미확인)
- **Physical AI 시사점**: 휴머노이드형 로봇에서 "누가 어디서 말하는가"를 학습 기반으로 푼 초기 대표 연구이자 공개 실녹음 데이터. 후속 연구(He 외 Interspeech 2018 멀티태스크 위치+분류, ICASSP 2019 도메인 적응)로 이어졌고, 코드(idiap/nnsslm, BSD-3)가 공개돼 로봇 청각 앞단 베이스라인으로 쓰기 좋음. ODAS·HARK 같은 고전 신호처리 파이프라인([2022-ODAS](2022-ODAS.md), [2017-HARK](2017-HARK.md))과 비교 대상
- **링크**: https://arxiv.org/abs/1711.11565 , https://publications.idiap.ch/downloads/papers/2019/He_ICRA_2018.pdf , https://github.com/idiap/nnsslm
