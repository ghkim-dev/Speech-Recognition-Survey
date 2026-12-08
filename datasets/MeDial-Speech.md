# MeDial-Speech (로봇-환자·의사-환자 의료 대화 음성)
- **언어**: 영어 (원어민·비원어민 참가자)
- **규모**: 111시간 이상(증강 제외), 대화 581건, 약 264,451단어, 질환 4종(루이소체 치매·심부전·어깨 통증 외 1종 미확인)
- **녹음 환경**: 실제 환경과 비슷한 공간. Wizard-of-Oz로 Pepper 로봇을 원격조작(의사가 별도 방에서 조작, 대면·원격 텔레프레즌스). 의사-환자 상담은 MS Teams로 따로 녹음
- **특징**: 전사와 화자 역할(robot/doctor/patient/none) 주석. 같은 내용을 사람-사람과 사람-로봇 두 조건으로 담은 점이 특징
- **Physical AI 활용 포인트**: 돌봄·의료 서비스 로봇의 대화 ASR, 화자 역할 분리(로봇 자기 발화 포함), 로봇-사람 vs 사람-사람 발화 차이 분석
- **라이선스/연구 이용**: 비상업 목적 무료(논문 기준). HF 카드의 정확한 라이선스 문구는 미확인
- **접근 방식**: 공개 (Hugging Face, hcuayahu/MeDial-Speech). 뷰어 디코딩 오류 보고가 있어 파일 직접 다운로드 필요할 수 있음
- **주요 사용 논문**: [A Dataset of Robot-Patient and Doctor-Patient Medical Dialogues for Spoken Language Processing Tasks (arXiv 2026)](../papers/2026-MeDial-Speech.md)
- **출처**: https://arxiv.org/abs/2605.26747 , https://huggingface.co/datasets/hcuayahu/MeDial-Speech
