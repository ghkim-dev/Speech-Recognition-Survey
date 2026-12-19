# Developing Conversational Speech Systems for Robots to Detect Speech Biomarkers of Cognition in People Living with Dementia
- **저자**: Rohith Perumandla, Casey C. Bennett 외 (Indiana University 등, 총 8명) / **arXiv 2025** (2502.10896, cs.CL, 게재지 미확인)
- **문제**: 치매 환자와 대화하는 소셜 로봇이 대화 중 음성에서 인지 상태 지표를 자동으로 추출할 수 있는가
- **방법**: Python WebSocket 백엔드 + 치매 대화용으로 미세조정한 LLM으로 1.5초 이내 실시간 로봇 응답 생성. 선행 연구 기반 음성 바이오마커 6종(문법 변화, 화용 장애, 명칭 실어증(anomia), 순서 교대 붕괴, 불명확 발음, 운율 변화)과 종합 점수 정의. 결과는 스마트폰 PWA로 환자·보호자·임상가에게 표시
- **데이터셋/벤치마크**: DementiaBank(임상가 대화), Indiana 로봇 대화 데이터(치매 환자–로봇, 비공개로 보임. 로봇 기종은 QT 로봇 가능성 — 언론 보도 기준, 미확인)
- **결과**: DementiaBank에서 바이오마커가 MMSE와 중간 수준 상관, 종합 점수가 개별 지표보다 우수. Indiana 로봇 대화에서는 점수가 더 높고 분산이 큼 — 대상 집단·대화 상황(사람–로봇 vs 사람–임상가) 차이로 해석
- **Physical AI 시사점**: 로봇 대화 시스템에서 ASR 출력이 곧 바이오마커 입력이 되므로, 고령자·치매 화자 ASR 오류가 하위 평가를 왜곡할 수 있음(ADReSSo "오디오만" 설정과 같은 구조). 임상 면담 데이터로 만든 지표가 로봇 대화에 그대로 옮겨지지 않는다는 도메인 차이 근거
- **링크**: https://arxiv.org/abs/2502.10896 (웹 검색 결과로 확인, 직접 접속 불가)
