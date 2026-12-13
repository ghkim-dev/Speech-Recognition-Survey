# BUT ReverbDB (BUT Speech@FIT Reverb Database)
- **언어**: 영어 (재녹음 음성: LibriSpeech test-clean, HUB5 2000 영어 평가셋, NIST SRE 2010 일부)
- **규모**: 실제 방 8곳, 방마다 마이크 31개(arXiv v1 기준). 실측 RIR·배경 잡음·재녹음 음성으로 구성. 총 RIR 개수·시간·용량은 미확인
- **녹음 환경/특징**: 사무실·회의실·복도·계단 등 실제 실내 공간에서 측정한 RIR과 그 자리의 배경 잡음, 스피커로 틀어 다시 녹음한 음성을 함께 제공. 합성 RIR이 아닌 실측 RIR이라는 점이 특징
- **Physical AI 활용 포인트**: 로봇·스마트 기기가 놓일 실내 공간의 실측 RIR로 ASR 학습 데이터를 증강하거나, 재녹음 LibriSpeech로 원거리 인식을 평가할 때 사용. 합성 RIR 세트(RIR-Mega, Treble10)와 짝지어 "실측 대 합성" 비교에 적합
- **라이선스/연구 이용**: JSTSP 2019 게재본은 CC BY 4.0(상업·학술·정부 이용 가능)으로 기재, arXiv v1(2018)은 Apache 2.0으로 기재 → 표기가 엇갈림. 프로젝트 페이지 설명(검색 요약)에 따르면 HUB5·NIST SRE처럼 LDC 원천인 재녹음 음성은 해당 LDC 라이선스 보유 기관에만 제공. 배포 패키지의 LICENSE 파일은 직접 확인 못 함 → 미확인
- **접근 방식**: 공개 다운로드(RIR·잡음·LibriSpeech 재녹음분). LDC 원천 재녹음분은 LDC 라이선스 확인 필요
- **주요 사용 논문**: [Building and Evaluation of a Real Room Impulse Response Dataset (IEEE JSTSP 2019)](../papers/2019-BUT-ReverbDB.md)
- **출처**: https://speech.fit.vut.cz/software/but-speech-fit-reverb-database , https://arxiv.org/abs/1811.06795 , https://www.fit.vut.cz/research/publication/11982
