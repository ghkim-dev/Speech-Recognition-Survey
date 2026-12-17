# Conformer Based Elderly Speech Recognition System for Alzheimer's Disease Detection
- **저자**: Tianzi Wang 외 (CUHK, Xunying Liu 그룹) / **Interspeech 2022** (arXiv 2206.13232)
- **문제**: 고령자(특히 인지 저하) 발화는 음향·언어 특성이 일반 성인과 달라 기존 ASR 오류율이 높고, 데이터가 적어 대형 E2E 모델 학습이 어려움
- **방법**: DementiaBank Pitt로 학습한 Conformer. (1) 신경망 구조 탐색(NAS)으로 Conformer 하이퍼파라미터 자동 설정, (2) LHUC 기반 화자 적응, (3) 하이브리드 TDNN과 결합한 2-pass 재점수화(cross-system rescoring)
- **데이터셋/벤치마크**: DementiaBank Pitt (평가 고령 화자 48명)
- **결과**: 기준 대비 WER 13.6%p 절대(34.8% 상대) 감소. 인식 결과에서 추출한 텍스트 특징으로 AD 검출 정확도 91.7%(ASR 기반 최고 보고치). 후속 논문(arXiv 2302.14564)은 이 시스템 계열의 Pitt 전체 테스트 최저 WER을 18.17%로 인용(원문 표 미확인)
- **Physical AI 시사점**: 데이터가 적은 고령자 도메인에서 "작은 E2E + 화자 적응 + 하이브리드 재점수화"로 실용 WER에 접근. 돌봄 로봇에서 사용자별 적응(LHUC)과 인지 상태 모니터링을 한 파이프라인으로 묶는 구성의 근거
- **링크**: https://www.isca-archive.org/interspeech_2022/wang22k_interspeech.html , https://arxiv.org/abs/2206.13232 (웹 검색 결과로 확인)
