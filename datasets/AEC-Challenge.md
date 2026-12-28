# AEC Challenge (Microsoft 음향 에코 제거 챌린지)
- **언어**: 영어로 추정(참가자가 문장을 읽음). 언어 표기를 원문에서 확인하지 못해 미확인
- **규모**: 실녹음은 판마다 증가. ICASSP 2021 기기·환경 2,500종 이상 → Interspeech 2021 5,000종 이상 → ICASSP 2022 녹음 50,000개 이상·환경/기기/화자 10,000 이상. 합성 데이터는 10,000예. 총 시간은 미확인
- **녹음 환경/특징**: 크라우드소싱으로 실제 PC(이후 모바일 추가)에서 녹음. 상대방 단독, 사용자 단독, **동시 발화(double talk)**, 기기를 움직여 에코 경로가 바뀌는 경우, RT60 추정용 스윕 신호를 구분. 재생 신호(loopback)와 마이크 신호를 쌍으로 제공
- **유의점**: 일부 PC는 raw 모드에서도 기기 자체 음성 처리가 섞였을 수 있음(README)
- **Physical AI 활용 포인트**: 로봇은 자신이 재생하는 음성을 알고 있으므로 재생 신호+마이크 쌍 구조가 "로봇이 말하는 중 사용자 끼어들기"와 같음. 에코 경로 변화 조건은 움직이는 로봇에 참고가 됨. 단 로봇 녹음이 아니어서 모터 잡음과 몸체 내장 스피커 특성은 별도로 보완해야 함
- **라이선스/연구 이용**: 코드 MIT. 데이터는 "Microsoft가 받은 원래 조건 그대로" 제공되며 원천별로 다름: LibriVox(퍼블릭 도메인), Edinburgh 56화자(별도 라이선스), AudioSet(CC BY 4.0), Freesound(CC0), DEMAND(CC BY-SA 3.0). **크라우드소싱 실녹음 자체의 라이선스는 README에 따로 적혀 있지 않음** → 이용 전 확인 권장
- **접근 방식**: 공개 (GitHub, Git LFS). 전대역 녹음은 `datasets/fullband`, `datasets/fullband_mobile`
- **주요 사용 논문**: [AEC Challenge (ICASSP 2021~2023, IEEE OJSP 2024)](../papers/2024-AEC-Challenge.md)
- **출처**: https://github.com/microsoft/AEC-Challenge (README·datasets/real·datasets/synthetic 문서 직접 확인), https://arxiv.org/abs/2009.04972 , https://arxiv.org/abs/2202.13290 (판별 규모는 웹 검색 결과로 확인)
