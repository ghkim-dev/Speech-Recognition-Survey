# Selective Attention System (SAS): Device-Addressed Speech Detection for Real-Time On-Device Voice AI
- **저자**: Kim, Anjum, Banerjee, Abbasi (Attention Labs) / arXiv 2604.08412, 2026-04
- **문제**: 여러 화자가 있는 환경에서 기기를 향한 말만 ASR로 넘기기
- **방법**: 단일 발화 분류 대신 대화 이력을 쓰는 순차 라우팅. 음향 앞단 → 경량 분류기 → 시간 맥락의 3단계
- **데이터셋**: 자체 비공개 약 60시간(주로 영어). 검증용 5시간 부분집합은 공유 가능하다고 안내
- **결과**: F1: 음성만 0.86, 음성+영상 0.95. 이력을 빼면 0.95에서 0.57로 하락. ARM Cortex-A급에서 150 ms 미만·20 MB 미만. **업체 자체 평가이며 독립 재현 없음**
- **Physical AI 시사점**: 로봇 온보드에 올릴 수 있는 크기. 대화 이력과 영상이 핵심이라는 주장은 로봇 데이터로 재검증할 가치가 있음
- **링크**: https://arxiv.org/abs/2604.08412 (웹 검색 결과로 확인)
