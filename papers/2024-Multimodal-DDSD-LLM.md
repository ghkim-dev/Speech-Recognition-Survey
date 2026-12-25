# A Multimodal Approach to Device-Directed Speech Detection with Large Language Models
- **저자**: Dominik Wagner 외 6명 / arXiv 2403.14438 (2024-03). 학회 게재 여부 미확인
- **문제**: 호출어 없이 기기를 향한 발화인지 판별
- **방법**: 음향 정보와 ASR 결과를 LLM에 함께 입력. LoRA 적응과 더 큰 LLM도 비교
- **데이터셋**: 자체(공개 여부 미확인)
- **결과**: EER 상대 개선율이 **arXiv 버전마다 다름**. v1(2024-03-21): 텍스트 전용 대비 최대 39%, 음성 전용 대비 최대 61%. v2(2024-03-26 개정): 각각 38.9%, 20.5%. 인용 시 개정판 v2 값을 쓰고 버전을 명시할 것(v2 결과표는 미확인)
- **Physical AI 시사점**: 이미 LLM을 쓰는 로봇이라면 같은 모델에서 수신자 판별까지 처리할 수 있음을 시사
- **링크**: https://arxiv.org/abs/2403.14438 (웹 검색 결과로 확인)
