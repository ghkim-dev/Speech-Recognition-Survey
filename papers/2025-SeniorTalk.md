# SeniorTalk: A Chinese Conversation Dataset with Rich Annotations for Super-Aged Seniors
- **저자**: Yang Chen, Hui Wang, Shiyao Wang, Junyang Chen, Jiabei He, Jiaming Zhou, Xi Yang, Yequan Wang, Yonghua Lin, Yong Qin / NeurIPS 2025 Datasets and Benchmarks Track (arXiv 2503.16578, v1 2025-03, v2 2025-11)
- **문제**: 75세 이상 초고령자 음성 데이터가 부족해 기존 ASR·화자 처리 모델이 이 집단에서 성능이 크게 떨어짐
- **방법**: 16개 성에서 모집한 202명의 자연 대화 101건(55.53시간)을 수집하고 화자 정보·전사·타임스탬프 등을 상세 주석. 성별·지역·연령 균형 설계
- **데이터셋/벤치마크**: SeniorTalk — 화자 검증, 화자 분리, ASR, 음성 편집 4개 과제 기준선 제공. ASR은 Paraformer(WeNet)·Whisper 여러 크기를 미세조정해 CER로 평가
- **결과**: 개별 모델별 CER은 검색 요약만으로는 대응 관계를 확인하지 못함(미확인). 제3자 연구 기준 Whisper-small 제로샷 CER 56.3% → 미세조정 15.8%로, 초고령 화자에서 범용 모델 격차가 큼
- **Physical AI 시사점**: 돌봄 로봇의 핵심 사용자인 초고령층은 제로샷 ASR이 사실상 사용 불가 수준일 수 있음 → 소량이라도 대상 연령 데이터 미세조정이 필수. 비영어지만 연령 효과 근거로 참고
- **링크**: https://arxiv.org/abs/2503.16578 , https://proceedings.neurips.cc/paper_files/paper/2025/hash/9131c4dcd22daaa5ed4aa573ab5fdde8-Abstract-Datasets_and_Benchmarks_Track.html (웹 검색 결과로 확인)
