# SMS-WSJ: 공간화 다화자 WSJ 다채널 분리·인식 데이터베이스 (Paderborn, arXiv 2019)
- **언어**: 영어 (WSJ0·WSJ1 낭독 음성)
- **규모**: 2화자 혼합 학습 33,561 / 검증 982 / 평가 1,332개 (GitHub README). 총 시간은 미확인
- **녹음 환경/특징**: 시뮬레이션. Habets RIR 생성기(Python 포트 rirgen)로 무작위 방마다 6채널 마이크 배열 RIR을 만들고 T60 200~500ms 잔향을 적용, 20~30dB 백색 가우시안 잡음 추가. 8kHz. 혼합 길이는 긴 쪽 발화 기준이라 두 화자 모두 ASR 가능. 학습·검증·평가 화자 분리, 각 발화가 정확히 같은 횟수만 쓰이도록 샘플링, 구두점 낭독 발화 제외. RIR을 초기(기본 50ms)/후기로 나눈 학습 목표 신호도 제공
- **Physical AI 활용 포인트**: 로봇·스마트 스피커처럼 다채널 마이크 배열을 가진 기기의 빔포밍·공간 클러스터링·분리+ASR 결합 연구용 표준 시뮬레이션 세트. 분리 지표(SDR, PESQ)와 WER을 함께 보고하도록 설계됨. 잡음이 단순 백색 잡음이라 로봇 ego-noise·실환경 잡음은 반영되지 않음
- **라이선스/연구 이용**: 생성 코드는 MIT(GitHub LICENSE 파일 확인). 음성은 WSJ0·WSJ1(LDC 유료)이 필요. RIR은 기본으로 내려받으며 RIR 파일의 라이선스 문구는 미확인
- **접근 방식**: 스크립트 공개(GitHub fgnt/sms_wsj) + LDC(WSJ0/WSJ1). Kaldi WSJ 레시피 1단계 결과가 있어야 데이터베이스와 ASR 기준 시스템을 만들 수 있음
- **주요 사용 논문**: [SMS-WSJ: Database, performance measures, and baseline recipe for multi-channel source separation and recognition (arXiv 1910.13934)](../papers/2019-SMS-WSJ.md)
- **출처**: https://github.com/fgnt/sms_wsj , https://arxiv.org/abs/1910.13934 , https://ris.uni-paderborn.de/record/19446
