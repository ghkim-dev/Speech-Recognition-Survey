# MIVIA Speech Command (FELICE) / MISC (MIVIA-ISC)
이탈리아 살레르노대 MIVIA 연구실의 산업용 음성 명령 데이터. 이름이 비슷한 두 배포본이 있으며, 서로의 포함 관계는 미확인
- **언어**: 영어 + 이탈리아어 (MISC 기준. FELICE 공개판의 언어 구성은 미확인)
- **규모**:
  - MISC (GitHub README 원문 확인): 31개 명령. 실녹음 9,342 / 공장 실녹음 1,984(MiPISC) / TTS 합성 5,084 / 거부(reject) 32,265 / 잡음 2,635개
  - MISC 초기판(MIVIA-ISC, 2023 논문): 20,857개, 562명, 31개 명령
  - FELICE 공개판(Zenodo v2, 2025-01-30): 약 15.2 GB. 표본 수 미확인
- **녹음 환경**: Telegram 봇 크라우드소싱(무잡음) + 로봇·작업대 장착 마이크. MiPISC는 Stellantis 생산 라인에서 녹음. FELICE판 테스트셋은 실제 현장(CRF) 녹음만으로 구성
- **Physical AI 활용 포인트**: 실제 공장에서 녹음된 로봇 명령을 포함해, 협동 로봇의 명령 인식과 "명령이 아닌 소리" 거부 성능을 함께 평가 가능. 작업자 일상 발화(negative)는 오작동률 측정용
- **라이선스/연구 이용**: FELICE 공개판 CC BY 4.0(검색 결과와 제3자 GitHub 저장소 표기 일치, Zenodo 원문은 접속 차단으로 미확인). MISC 배포본 라이선스는 README에 표기 없음
- **접근 방식**: FELICE 공개판은 Zenodo 공개. MISC는 README에 데이터 접근 제공이라고 적혀 있으나 내려받기 링크는 찾지 못함
- **주요 사용 논문**: [맥락 기반 증강 (Scientific Reports 2025)](../papers/2025-Context-Aware-Augmentation-Industrial-SCR.md), [산업 환경 강건 명령 인식 (Computer Communications 2024)](../papers/2024-Robust-SCR-Industrial.md), [화자·명령 다중 과제망 (PRL 2023)](../papers/2023-Multi-Task-Speaker-Command-Industrial.md)
- **출처**: https://zenodo.org/records/14771083 (웹 검색 결과로 확인) , https://github.com/MiviaLab/command_recognition (README 원문 확인)
