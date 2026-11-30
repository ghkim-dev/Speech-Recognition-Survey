# End-to-End Multi-Look Keyword Spotting
- **저자**: Meng Yu, Xuan Ji, Bo Wu, Dan Su, Dong Yu (Tencent AI Lab) / Interspeech 2020 (arXiv 2005.10386)
- **문제**: 원거리·잡음 환경에서 KWS 오경보·미검출이 크게 늘어남. 빔포머 기반 multi-beam KWS는 방향 수만큼 고정 빔을 만들어야 하고 KWS와 따로 최적화됨
- **방법**: 여러 "바라보는 방향(look direction)"의 향상 신호를 한 번에 내는 신경망 음성 향상 모델을 만들고, KWS 모델과 공동 학습. 어텐션으로 믿을 만한 방향 신호에 가중. 다방향 향상 단계에 지도 학습 목표를 어떻게 줄지가 핵심
- **데이터셋/벤치마크**: 자체 대규모 잡음·원거리 평가셋(Tencent 내부, 비공개). 키워드·마이크 수·평가 시간은 확인 못 함 → 미확인
- **결과**: 기본 KWS와 최근 빔포머 기반 multi-beam KWS 대비 크게 개선(논문 요지). 구체 미검출률 수치는 확인 못 함
- **Physical AI 시사점**: 화자 방향을 모르는 상태에서 여러 방향을 동시에 듣는 구조. 11-28의 Direction-Aware KWS(방향 사전 정보 입력)와 대비되는 "방향을 모를 때"의 기준선으로, 로봇 다채널 KWS 설계 비교에 유용. 데이터 비공개라 재현은 어려움
- **링크**: https://arxiv.org/abs/2005.10386 , https://www.aminer.cn/pub/5ec7a32791e0118397f3ee2b/end-to-end-multi-look-keyword-spotting
