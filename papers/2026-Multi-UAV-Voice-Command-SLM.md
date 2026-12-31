# Dependable Voice Command for Multi-UAV Swarms Using Small Language Models
- **저자**: Afshin Ameri, Luiz Giacomossi, Håkan Forsberg, Ivan Tomasic, Baran Cürüklü (Mälardalen University) / arXiv 2611.18924, 2026-11
- **문제**: 다수 드론을 음성으로 감독할 때 인식·해석 오류가 바로 비행 동작이 되면 위험
- **방법**: ASR → 소형 언어 모델(의미 해석만 담당) → 입력 정책 검사. 인식 신뢰도에 임계값 2개를 두어 높으면 실행, 중간이면 확인, 낮으면 되묻기. 임무 중단 등 중요 명령은 신뢰도가 높아도 항상 확인
- **데이터셋**: 자체 합성. 확률 문맥자유문법으로 명령을 만들고 Coqui-TTS로 음성화(목소리 14개, 억양 11종, 여러 SNR). 공개 여부 미확인
- **결과**: 어려운 조건에서도 과제 생성이 안정적이라고 보고(저자 주장). 정확도·임계값 수치 미확인
- **Physical AI 시사점**: 신뢰도와 명령의 위험도를 함께 쓰는 실행 정책의 구체적 예. 다만 중단 명령까지 확인을 거치면 지연이 생기므로, 지상 로봇의 정지 명령에는 반대로 즉시 실행이 안전할 수 있음(해석)
- **링크**: https://arxiv.org/abs/2611.18924 (웹 검색 결과로 확인)
