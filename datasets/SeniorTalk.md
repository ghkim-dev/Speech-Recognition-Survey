# SeniorTalk — 비영어 보조
- **언어**: 중국어(표준어, 16개 성 출신 화자) — 초고령자
- **규모**: 약 55.53시간, 대화 101건·화자 202명. 성별·지역·연령 균형(NeurIPS 2025 초록 기준)
- **녹음 환경/특징**: 75세 이상 화자 간 자연 대화. 화자 정보·전사·타임스탬프 등 상세 주석. 연령 상한은 논문(75세 이상)과 HF 카드(75~85세) 표기가 다름. 녹음 장비·원거리 여부 미확인
- **Physical AI 활용 포인트**: 기존 고령자 코퍼스가 60~70대 중심인 데 비해 75세 이상 초고령 대화 음성. 돌봄 로봇의 초고령 사용자 ASR·화자 분리·화자 검증 벤치마크로 활용 가능
- **라이선스/연구 이용**: CC BY-NC-SA 4.0, 비상업 학술 용도 (공식 GitHub README 직접 확인)
- **접근 방식**: 신청제. 공식 README는 이메일로 소속·연구 목적을 보내면 승인 후 Hugging Face BAAI/SeniorTalk 접근 권한을 준다고 안내(검토 3~5영업일). 제3자·개인 계정 게시본(evan0617, gaops)도 있음
- **벤치마크**: 화자 검증, 화자 분리, ASR(CER), 음성 편집. 제3자 연구(EchoVoices, arXiv 2507.15221)에서 Whisper-small 제로샷 CER 56.3% → 미세조정 시 15.8% 보고
- **주요 사용 논문**: [SeniorTalk (NeurIPS 2025 D&B)](../papers/2025-SeniorTalk.md)
- **출처**: https://arxiv.org/abs/2503.16578 , https://neurips.cc/virtual/2025/poster/121660 , https://huggingface.co/datasets/gaops/SeniorTalk/blob/main/README.md (웹 검색 결과로 확인, arxiv.org·huggingface.co 직접 접속 불가)
