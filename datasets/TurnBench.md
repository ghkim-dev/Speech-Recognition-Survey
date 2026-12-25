# TurnBench (Sesame)
- **언어**: 영어
- **규모**: 평가 코퍼스 30시간(154대화, 성우 106명·53쌍), 이 중 공개 dev 약 7.3시간. 별도 학습셋 104시간
- **녹음 환경/특징**: 사람 간 2인 대화를 채널 분리로 녹음. 구간마다 전문가 3명이 17개 라벨로 주석하고 평가 시 7개 범주로 통합. 로봇·원거리·잡음 조건은 확인되지 않음
- **Physical AI 활용 포인트**: 발화 종료 검출과 끼어들기 검출을 같은 규약으로 비교하는 기준. 로봇에 쓰려면 ego-noise·잔향·로봇 자기 발화 에코를 추가로 섞어 평가해야 함
- **라이선스/연구 이용**: dev 카드 요약은 CC BY-NC 4.0 + Use Restriction Addendum v1.0(상업 이용·음성 복제 불가)인데, 태그는 dataset-public-license-v1.0으로 표시됨. 카드에 LICENSE 파일이 우선한다고 적혀 있어 **이용 전 원문 확인 필요**
- **접근 방식**: 조건 동의 후 이용 (Hugging Face `mundo-ai/turn-benchmark-dev`, `mundo-ai/turn-benchmark-test`). test는 라벨 비공개, 리더보드로 채점
- **주요 사용 논문**: [TurnBench (arXiv 2608.25218)](../papers/2026-TurnBench.md)
- **출처**: https://huggingface.co/datasets/mundo-ai/turn-benchmark-dev , https://www.sesame.com/blog/turnbench , https://turnbench.sesame.com/ , https://arxiv.org/abs/2608.25218 (웹 검색 결과로 확인)
