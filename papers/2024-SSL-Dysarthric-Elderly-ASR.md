# Self-supervised ASR Models and Features For Dysarthric and Elderly Speech Recognition
- **저자**: Shujie Hu, Xurong Xie, Mengzhe Geng, …, Xunying Liu 외 (CUHK) / arXiv 2407.13782 (2024). IEEE 저널 형식(IEEE/ACM TASLP 게재로 추정되나 미확인). 선행: "Exploring Self-supervised Pre-trained ASR Models For Dysarthric and Elderly Speech Recognition", ICASSP 2023 (arXiv 2302.14564, 학회 표기는 미확인)
- **문제**: wav2vec2·HuBERT 같은 SSL 모델은 정상 성인 음성으로 사전학습되어, 데이터가 적고 이질적인 구음장애·고령자 음성으로 바로 미세조정하면 성능이 불안정
- **방법**: 도메인 적응한 SSL 모델(HuBERT, wav2vec2-conformer, 다국어 XLSR)의 특징을 하이브리드 TDNN·Conformer 시스템에 입력 특징으로 결합하고, 시스템 간 결합(cross-system combination)으로 상호 보완
- **데이터셋/벤치마크**: UASpeech, TORGO(영어 구음장애), DementiaBank Pitt(영어 고령자), JCCOCC MoCA(광둥어 고령자)
- **결과**: 4개 과제에서 WER/CER 절대 6.53, 1.90, 2.04, 7.97 포인트(상대 24.10%, 23.84%, 10.14%, 31.39%) 감소(초록 기준). Pitt 인식 결과로 AD 검출 정확도도 향상. 선행 2023판은 UASpeech·Pitt에서 절대 8.22%·3.43% 감소
- **Physical AI 시사점**: 대형 SSL 모델을 고령자 음성에 그대로 미세조정하기보다 "특징 추출기"로 쓰고 소형 하이브리드 모델과 결합하는 방식이 저자원 화자군에 강건. 엣지 로봇에서는 SSL 특징 추출 비용이 병목이므로 증류·경량화와 함께 검토 필요
- **링크**: https://arxiv.org/abs/2407.13782 , https://arxiv.org/abs/2302.14564 (웹 검색 결과로 확인)
