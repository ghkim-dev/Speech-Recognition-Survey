# Decoding while Adapting: Zero-Shot Online Speaker Adaptation via Audio-Textual Prompts for Elderly Speech Recognition
- **저자**: Chengxi Deng, Xurong Xie, …, Xunying Liu 외 (총 10명, CUHK 계열) / Interspeech 2026 (arXiv 2606.16539, 2026-06)
- **문제**: 고령자 음성은 화자 간 편차가 커서 화자 적응이 효과적이지만, 오프라인 배치 적응은 지연이 크고 등록 데이터가 필요함
- **방법**: 현재 발화와 직전 몇 개 발화의 음성·텍스트 임베딩을 융합해 화자 프롬프트를 만들고 디코딩 중에 온라인으로 적응(제로샷). i-vector·x-vector·ECAPA-TDNN보다 일관된 화자 표현이라고 보고. 같은 그룹의 MOPSA(Interspeech 2025, arXiv 2505.24224) 계열로 보임
- **데이터셋/벤치마크**: 영어 [DementiaBank Pitt](../datasets/DementiaBank-Pitt.md), 광둥어 JCCOCC MoCA
- **결과**: 화자 독립 모델 대비 WER/CER 절대 0.61%·1.22% 감소(통계적 유의), 오프라인 배치 적응 대비 실시간 계수 최대 9.83배 개선
- **Physical AI 시사점**: 로봇은 사용자 등록 없이 대화를 이어가며 적응해야 하므로, 직전 발화 몇 개로 즉시 적응하는 구조가 실사용 조건에 맞음. 개선 폭은 작지만 지연 비용이 낮음
- **링크**: https://arxiv.org/abs/2606.16539 (웹 검색 결과로 확인)
