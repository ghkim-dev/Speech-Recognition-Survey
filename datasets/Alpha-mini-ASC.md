# Alpha-mini Speech Challenge (ASC) 데이터셋 — IEEE SLT 2021
- **언어**: 중국어(키워드 "悟空悟空/Wukong Wukong", 음성은 AISHELL-1 기반) → 영어 아님, 참고용
- **규모**: 키워드 학습 데이터 9.4시간(검색 결과 요약 기준). 일반 음성·잡음·에코 학습 데이터와 전체 합계 시간은 미확인(논문 Table 1 직접 확인 못 함)
- **녹음 환경**: UBTECH 소형 휴머노이드 Alpha-mini 머리의 4마이크 어레이. 학습 데이터는 단일 채널(키워드는 무향실에서 성인·어린이 녹음, 로봇 자체 에코·기계 잡음 녹음 포함). 개발/평가 데이터는 Hi-Fi 스피커로 깨끗한 음성과 잡음을 재생해 로봇 내장 어레이로 재녹음, 16 kHz·16 bit·6채널 wav, 마이크-스피커 거리 2~4 m. 개발 세트는 방 2곳, 평가 세트는 방 3곳(출처마다 KWS/SSL 구분이 엇갈림 → 세부 미확인)
- **과제**: (1) 키워드 검출(KWS), (2) 음원 위치 추정(SSL, 가장 가까운 음원이 음성인지 잡음인지 구분)
- **Physical AI 활용 포인트**: 휴머노이드 로봇 본체 마이크로 녹음한 KWS·SSL 데이터 중 공개 챌린지로 배포된 드문 사례. 로봇이 말하는 동안의 에코(자기 발화)와 관절 기계 잡음을 별도 학습 자료로 제공해 ego-noise·barge-in 강건 웨이크워드 연구에 직접 쓸 수 있음. 영어 데이터가 아니므로 기법·실험 설계 참고용
- **라이선스/연구 이용**: 미확인(챌린지 사이트·논문에 "open" 데이터로 소개되나 라이선스 조문 확인 못 함)
- **접근 방식**: 챌린지 사이트(asc.ubtrobot.com) 등록 후 배포로 추정, 현재 다운로드 가능 여부 미확인. 베이스라인 코드는 GitHub 공개(nwpuaslp/ASC_baseline: SSL, DeepKWS, Kaldi keyword-filler)
- **주요 사용 논문**: [IEEE SLT 2021 Alpha-mini Speech Challenge](../papers/2021-Alpha-mini-Speech-Challenge.md)
- **출처**: https://arxiv.org/abs/2011.02198 , http://asc.ubtrobot.com/ , https://github.com/nwpuaslp/ASC_baseline , http://2021.ieeeslt.org/challenges.html
