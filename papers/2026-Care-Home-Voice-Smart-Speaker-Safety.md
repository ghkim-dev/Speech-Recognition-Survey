# Evaluating a Multi-Agent Voice-Enabled Smart Speaker for Care Homes: A Safety-Focused Framework
- **저자**: Zeinab Dehghani 외 8명 (University of Hull 등) / **arXiv 2026** (2603.23625, cs.AI·cs.CL, CC BY-NC-SA 4.0, 게재지 미확인)
- **문제**: 요양원에서 음성으로 입소자 기록 조회·알림·일정 관리를 하는 스마트 스피커는 ASR·검색 오류가 안전 문제로 직결되는데, 이를 종단간으로 평가하는 틀이 부족
- **방법**: Whisper 기반 ASR + 하이브리드(희소·밀집) 검색 증강 생성(RAG) 다중 에이전트 시스템. 입소자·돌봄 범주 식별, 알림 인식·추출, 일정 등록 정확도와 불확실 시 확인 질문/보류(safe deferral) 동작을 평가
- **데이터셋/벤치마크**: 11개 돌봄 범주 음성 전사 330건(알림 포함 184건), 감독 하 요양원 시범 운영 + 통제 시험에서 수집. 공개 여부 미확인
- **결과**: ASR 단독 WER과 세부 정확도 수치는 미확인(검색 요약에 미포함)
- **Physical AI 시사점**: 화자가 고령 입소자가 아니라 주로 **돌봄 인력**일 가능성(미확인)이 있지만, 돌봄 환경 음성 인터페이스를 "ASR 정확도"가 아니라 "안전한 종단 동작"으로 평가하는 틀을 제시. 돌봄 로봇의 음성 명령 → 행동 파이프라인 평가 설계에 참고
- **링크**: https://arxiv.org/abs/2603.23625 , https://arxiv.org/html/2603.23625 (웹 검색 결과로 확인, 직접 접속 불가)
