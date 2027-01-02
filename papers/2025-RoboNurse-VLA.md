# RoboNurse-VLA: Robotic Scrub Nurse System based on Vision-Language-Action Model
- **저자**: Shunlei Li, Jin Wang, Rui Dai, Wanyu Ma, Wing Yin Ng, Yingbai Hu, Zheng Li / IROS 2025, pp. 3986-3993 (arXiv 2409.19590)
- **문제**: 수술 도구를 말로 요청하면 집어서 건네는 로봇 간호사
- **방법**: 클라우드 ASR(Gladia)로 전사 → SAM 2와 Llama 2 기반 VLA가 집기·전달 동작 생성
- **데이터셋**: 자체 수집. 공개 여부 미확인
- **결과**: 도구 명령 인식 정확도 99.5%라는 수치가 한 검색에서 나왔으나 재검색에서 확인되지 않음(**미확인**). 수술실 잡음 조건 평가는 찾지 못함
- **Physical AI 시사점**: ASR을 앞단에 따로 둔 VLA. 음성을 직접 입력하는 VLAS 계열과 비교할 대상
- **링크**: https://arxiv.org/abs/2409.19590 , https://doi.org/10.1109/IROS60139.2025.11246030 (웹 검색 결과로 확인)
