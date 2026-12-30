# Safeguards for Speech2Speech LLM-Assistants: A Case Study in Automotive Applications
- **저자**: Gregor Endler, Sebastian Kraus, Lukas Stappen / KI 2026, pp. 228–235, arXiv 2607.21180
- **문제**: 음성을 바로 음성으로 답하는 모델은 중간 텍스트가 없어 안전 검사를 넣기 어려움
- **방법**: Amazon·Google·OpenAI의 음성 대화 프레임워크에서 전사 기반 검사와 도구 호출 기반 검사를 비교
- **데이터셋**: 미확인
- **결과**: 두 방식 모두 대부분의 경우 산업 배포에 부족. 가벼운 검사도 응답을 0~1.4초 늦추며, 도구 호출은 매번 실행된다고 보장할 수 없음
- **Physical AI 시사점**: 음성 직접 입력 모델을 로봇에 쓸 때 안전 검사 지연을 응답 예산에 포함해야 함. 정지 명령은 이 경로를 거치지 않는 별도 KWS가 안전함(해석)
- **링크**: https://arxiv.org/abs/2607.21180 (웹 검색 결과로 확인)
