# Intelligent Wakeup (TCL Research Europe)
- **언어**: 영어
- **규모**: v1.0.1 기준 핵심 시나리오 1,001개·59개 범주. 시험 분할은 대화 243개·3,647턴·6.72시간(이 중 5.28시간이 비서에게 한 말이 아님). 전체 시간 미확인
- **녹음 환경/특징**: **전부 합성**. LLM 에이전트가 시나리오별 대사를 쓰고 150개 이상의 설계 음성으로 TTS 생성, 실내 배경음 혼합. 대부분의 발화가 비서를 향하지 않으며 비서를 향한 구간이 표시됨
- **Physical AI 활용 포인트**: 호출어를 매번 말하지 않는 로봇·스마트 기기의 수신자 판별 사전학습용. 합성 음성만으로 평가하면 실환경 성능을 과대평가할 수 있어 실녹음 검증 필요
- **라이선스/연구 이용**: CC BY-NC 4.0 (비상업 연구 이용 가능)
- **접근 방식**: 공개 (Hugging Face `TCLResearchEurope/intelligent_wakeup`, 코드·학습 모델도 공개)
- **주요 사용 논문**: [Training Intelligent Voice Assistant Wakeup (arXiv 2609.27037)](../papers/2026-Intelligent-Wakeup-Synthetic-Conversations.md)
- **출처**: https://huggingface.co/datasets/TCLResearchEurope/intelligent_wakeup , https://github.com/TCLResearchEurope/intelligent_wakeup , https://arxiv.org/html/2609.27037v1 (웹 검색 결과로 확인)
