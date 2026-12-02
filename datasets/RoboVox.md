# RoboVox (Single/Multi-channel Far-field Speaker Recognition for a Mobile Robot)
- **언어**: 프랑스어 (영어 아님 → 참고용)
- **규모**: 화자 78명, 대화 2,219건, 녹음 대화(발화) 약 11,000개, 발화 평균 3.6초. 총 시간은 출처에 명시되지 않음(곱셈 추정 약 11시간, 직접 확인한 수치 아님 → 미확인)
- **녹음 환경**: 프랑스 ANR RoboVox 과제에서 이동 로봇(E4)으로 녹음. 로봇 모서리 마이크 3개 + 내장 마이크 1개, 근접(close-talk) 기준 마이크 별도. 거리 1/2/3 m, 녹음당 8채널. 로봇과 사람의 짧은 대화 형식
- **목적**: 원거리 단일/다채널 화자 인식(검증) 벤치마크
- **Physical AI 활용 포인트**: 로봇 본체에 달린 마이크로 실제 녹음한 몇 안 되는 공개 코퍼스. 로봇 내장 마이크(자체 잡음 근접)와 외부 마이크를 비교할 수 있고, 근접 기준 채널이 있어 향상·dereverberation 평가에도 쓸 수 있음. 화자 인식용이라 전사(ASR) 제공 여부는 미확인
- **라이선스/연구 이용**: 미확인. ELRA 학회 페이지의 CC BY-NC 4.0은 논문 저작권 표기로 보이며 데이터 라이선스인지 확인 못 함
- **접근 방식**: 신청(공식 사이트 등록 후 다운로드), Hugging Face 미러(aranemini/RoboVox)는 연락처 공유 동의 후 접근(gated)
- **주요 사용 논문**: [RoboVox (LREC-COLING 2024)](../papers/2024-RoboVox.md), [SP Cup 2024 HYU 팀](../papers/2024-SPCup2024-HYU-RoboVox.md), [등록 음성 증강(arXiv 2409.10240)](../papers/2024-RoboVox-Augmentation-Pretrained.md)
- **출처**: https://robovox.univ-avignon.fr/?p=61 , https://aclanthology.org/2024.lrec-main.1234 , https://huggingface.co/datasets/aranemini/RoboVox
