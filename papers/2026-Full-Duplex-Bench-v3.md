# Full-Duplex-Bench-v3: Benchmarking Tool Use for Full-Duplex Voice Agents Under Real-World Disfluency
- **저자**: 저자 명단 미확인(국립대만대 개발, NVIDIA 자문) / arXiv 2604.04847, 2026-04
- **문제**: 실제 발화의 머뭇거림과 말 고침이 음성 에이전트의 기능 실행에 주는 영향이 평가되지 않음
- **방법**: 사람 녹음으로 연쇄 도구 호출을 수행시키고 도구 선택 F1, 성공률, 지연을 측정
- **데이터셋**: [Full-Duplex-Bench v3](../datasets/Full-Duplex-Bench-v3.md)
- **결과**: 단계 결합 기준 시스템은 어려운 과제에서 0.233으로 크게 떨어짐(지표 종류는 미확인). 저자들은 ASR 오류가 뒤 단계로 전파되고 과제가 복잡할수록 커진다고 설명
- **Physical AI 시사점**: 여러 단계로 된 로봇 작업에서는 한 번의 인식 오류가 누적됨. 단계별 확인 지점이 필요(해석)
- **링크**: https://arxiv.org/abs/2604.04847 (데이터 구성은 GitHub 직접 확인, 결과는 웹 검색 결과로 확인)
