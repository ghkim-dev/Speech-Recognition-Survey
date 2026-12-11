# PhysiOmniDuplex-Bench: A Benchmark for Embodied Interactive Agents in Real-World Physical Environments
- **저자**: Kang Feng, Yi Wang, Jian Wang, Lin Shen, Dong Liu, Weijie Wang, Mingcai Yuan, Chang Xu, Shaobo Wang, Huijun Zhang, Shaolei Yang, Xiaoye Qu 외 (총 16명, AgiBot 관련) / arXiv 2611.40424 (2026년 11월)
- **문제**: 고객 응대 로봇은 사람·음성·물체·행동에 흩어진 단서를 시간에 따라 해석해야 하는데, 기존 전이중 음성 벤치마크는 물리 공간·다화자·시각 맥락을 거의 다루지 않음
- **방법**: 같은 오디오·비디오 세션을 상용 실시간 API 5종(Qwen Omni, Doubao Seed Realtime, Gemini Live, GPT Realtime, MOSS Live)에 실시간 타임스탬프대로 스트리밍하고 과제별로 채점. 전달 조건은 M1(서비스 자체 VAD에 턴 테이킹을 맡김)과 M2(“이제 네 차례” 음성 큐 추가) 두 가지. 전이중 과제는 server VAD / semantic VAD 설정도 비교. 이벤트 지표·물체 IoU는 규칙 기반, 장면 응답은 GPT-OSS-120B 판정자가 루브릭으로 채점. 과제를 섞은 종합 점수는 일부러 만들지 않음
- **데이터셋/벤치마크**: [PhysiOmniDuplex-Bench](../datasets/PhysiOmniDuplex-Bench.md) 1,507 세션
- **결과**: 2차 자료 기준 다섯 서비스 모두 복잡한 상호작용에서는 성능을 유지하지 못했고, 모든 과제에서 꾸준히 강한 설정은 없었음. 과제별 수치(화자 귀속 정확도, CER, 원음→잡음 제거본 변화 등)는 미확인
- **Physical AI 시사점**: 로봇 음성 인터페이스를 "ASR 정확도"가 아니라 화자·청자 귀속, 개입 타이밍, 끼어들기 대응까지 포함해 평가하는 흐름. 잡음 제거본과 원음을 비교하는 설계는 로봇 앞단 음성 강화의 실제 효과를 따로 재는 데 쓸 수 있음. 다만 중국어 중심이라 영어 로봇 ASR 평가에는 바로 쓰기 어려움
- **관련 항목**: 전이중 체화 모델 계열(ELLSA, VITA-E, Embodied Interaction Policy arXiv 2611.27327)과 같은 문제를 평가 쪽에서 다룸
- **링크**: https://arxiv.org/abs/2611.40424 , https://github.com/fengkang1992/PhysiOmniDuplex-Bench
