# Ask, Don't Guess: Targeted Clarification for Speech Recognition Errors (PARDON)
- **저자**: Sankalp Parashar, Preethi Jyothi, Sunita Sarawagi / arXiv 2610.24809, 2026-10 (NAACL 2027 투고 상태)
- **문제**: LLM으로 인식 오류를 고치면 화자가 하지 않은 말을 넣을 수 있음
- **방법**: 스트리밍 인식 중 잘못 들었을 가능성이 큰 구간만 골라 다시 말해 달라고 요청. 끼어드는 횟수와 다시 말하는 길이를 합친 예산 안에서 동작
- **데이터셋**: 미확인. 되묻기에 대한 답은 모의 응답
- **결과**: 같은 예산에서 상대 WER 최대 24% 감소, 최근 선행 방법보다 오류를 최대 30% 더 제거. 실제 화자 평가는 향후 과제
- **Physical AI 시사점**: 명령 전체가 아니라 불확실한 단어만 되묻는 로봇 대화에 적용 가능(해석)
- **링크**: https://arxiv.org/abs/2610.24809 (웹 검색 결과로 확인)
