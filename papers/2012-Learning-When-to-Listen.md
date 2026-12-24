# Learning When to Listen: Detecting System-Addressed Speech in Human-Human-Computer Dialog
- **저자**: Elizabeth Shriberg, Andreas Stolcke, Dilek Hakkani-Tür, Larry Heck / Interspeech 2012, pp. 334-337, DOI 10.21437/Interspeech.2012-83
- **문제**: 사람끼리의 대화와 시스템을 향한 발화가 섞일 때 시스템을 향한 말만 골라내기
- **방법**: 단어(어휘) 모델과, 단어·맥락·화자 정보를 쓰지 않는 운율 모델을 비교·결합
- **데이터셋**: 사람-사람-컴퓨터 대화 자료(공개 여부 미확인)
- **결과**: 단어 오류율 19%의 ASR 사용 시 EER: 어휘 23.1%, 운율 12.6%, 결합 11.1%. 정답 전사를 쓰면 어휘 10.2%에서 운율 추가 시 6.7%
- **Physical AI 시사점**: ASR이 부정확한 환경일수록 말투(운율) 단서가 유용. 잡음이 큰 로봇 환경에 시사점이 있으나 로봇에서 검증된 결과는 아님
- **링크**: https://www.isca-archive.org/interspeech_2012/shriberg12_interspeech.html (웹 검색 결과로 확인)
