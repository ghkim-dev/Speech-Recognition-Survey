# Evaluating Voice Command Pipelines for Drone Control: From STT and LLM to Direct Classification and Siamese Networks
- **저자**: Lucca Emmanuel Pineli Simões, Lucas Brandão Rodrigues, Rafaela Mota Silva, Gustavo Rodrigues da Silva (Universidade Federal de Goiás) / arXiv 2407.08658, 2024-07
- **문제**: Tello 드론을 음성으로 조종할 때 어떤 처리 구조가 적합한지 비교
- **방법**: (1) 음성→텍스트→LLM, (2) 음성에서 명령을 바로 분류, (3) 샴 네트워크. 포르투갈어 wav2vec2 모델 사용
- **데이터셋**: 자체 녹음한 방향 명령 6종(좌·우·앞·뒤·위·아래). 증강으로 약 5배 확대. 규모·공개 여부 미확인
- **결과**: 추론 시간·정확도·효율·유연성으로 비교. 텍스트+LLM은 정확하지만 지연이 크고, 샴 네트워크는 전체 재학습 없이 명령을 추가하기 쉬움(2차 자료). 세부 수치 미확인
- **Physical AI 시사점**: 자유 명령은 LLM 경로, 정지·회피처럼 급한 명령은 직접 분류로 나누는 이중 경로의 근거로 참고 가능(해석)
- **링크**: https://arxiv.org/abs/2407.08658 (웹 검색 결과로 확인)
