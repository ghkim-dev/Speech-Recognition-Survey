# ICASSP 2023 Acoustic Echo Cancellation Challenge (및 이전 판)
- **저자**: Ross Cutler, Ando Saabas, Tanel Parnamaa 외 (Microsoft) / IEEE Open Journal of Signal Processing, Vol. 5, pp. 675-685 (2024), arXiv 2309.12553
- **이전 판**: ICASSP 2021 (Sridhar 외, arXiv 2009.04972), Interspeech 2021, ICASSP 2022 (arXiv 2202.13290)
- **문제**: 스피커 소리가 마이크로 되돌아오는 상황, 특히 동시 발화에서 사용자 음성을 보존하며 에코만 제거
- **방법**: 실녹음+합성 데이터 공개. 4회차는 화자 맞춤형 AEC 트랙을 추가하고 알고리즘+버퍼 지연을 20ms로 제한. 청취 평가 평균(MOS)과 단어 정확도(WAcc)로 순위 결정
- **데이터셋**: [AEC Challenge](../datasets/AEC-Challenge.md)
- **결과**: 우승 점수·WAcc 수치 미확인
- **Physical AI 시사점**: 청취 품질뿐 아니라 인식 정확도를 함께 채점해 로봇용 전단 비교에 맞음. 20ms 지연 조건도 실시간 끼어들기 처리의 참고 기준
- **링크**: https://arxiv.org/abs/2309.12553 , https://github.com/microsoft/AEC-Challenge (README 직접 확인, 논문은 웹 검색 결과로 확인)
