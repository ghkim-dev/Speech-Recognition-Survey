# SMS-WSJ: Database, performance measures, and baseline recipe for multi-channel source separation and recognition
- **저자**: Lukas Drude, Jens Heitkaemper, Christoph Boeddeker, Reinhold Haeb-Umbach (Paderborn 대학) / arXiv 1910.13934 (2019-10 제출). 학회 게재 여부 미확인
- **문제**: 다화자 ASR 연구가 wsj0-2mix(및 공간화 버전)를 쓰지만 WSJ 사전학습 여부·부분 목록이 연구마다 달라 비교가 어렵고, 다채널 분리+인식 도구가 부족함
- **방법**: WSJ0+1 전체 발화를 고정 목록으로 사용해 추가 음성 없이 ASR까지 학습 가능한 6채널 잔향 2화자 데이터베이스를 정의. 확률적 공간 모델(공간 클러스터링) 분리 기준 시스템과 Kaldi ASR 기준 레시피, 성능 지표를 함께 공개
- **결과**: Kaldi 레시피가 경쟁력 있는 WER을 낸다고 보고. 구체적인 WER·SDR 수치는 원문 확인 못 함 → 미확인
- **데이터셋**: [SMS-WSJ](../datasets/SMS-WSJ.md)
- **Physical AI 시사점**: 마이크 배열 기반 로봇·기기에서 "분리 → 인식" 파이프라인을 재현 가능하게 비교하는 기준. 실녹음 다채널 세트(LibriCSS, ARImulti-mic, DiPCo)와 짝지어 sim-to-real 차이를 볼 수 있음
- **링크**: https://arxiv.org/abs/1910.13934 , https://github.com/fgnt/sms_wsj
