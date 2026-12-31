# Talk2Agent: Benchmarking Voice Interfaces for Text Agents
- **저자**: Terumi Chiba, Guangzhi Sun, Zheqi Yuan, Chao Zhang / arXiv 2609.38867, 2026-09
- **문제**: 음성 인터페이스가 사용자의 지시를 에이전트에 얼마나 온전히 전달하는지 따로 재기 어려움
- **방법**: 음성 인터페이스의 텍스트 출력을 고정된 에이전트에 그대로 넣어 과제 결과로 채점. 전용 ASR, 음성 입력 LLM, 문맥 편향, LLM 기반 용어 교정을 비교. 실행 없이 채점하는 방법도 제안
- **데이터셋**: [Talk2Agent](../datasets/Talk2Agent.md)
- **결과**: WildClawBench에서 실행 없는 지표가 실제 과제 완료와의 피어슨 상관을 WER/CER보다 0.246 높임. 과제 성공률 수치는 미확인
- **Physical AI 시사점**: WER이 과제 성공을 충분히 설명하지 못한다는 근거. 로봇에도 과제 기준 ASR 지표가 필요(해석)
- **링크**: https://arxiv.org/abs/2609.38867 (웹 검색 결과로 확인)
