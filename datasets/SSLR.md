# SSLR (Sound Source Localization for Robots, Idiap)
- **언어**: 영어(스피커 재생분은 AMI 코퍼스 재녹음, 사람 화자 녹음 언어는 미확인)
- **규모**: 스피커 재생 녹음 약 25시간(AMI 재녹음, 동시 음원 최대 2개, Zenodo 설명 기준). 다른 자료(MuMMER 과제 페이지)는 전체 "24시간 이상"으로 표기 → 정확한 합계 미확인. 사람 화자 녹음은 동시 화자 최대 2명, 테스트 분할 약 4분(검색 결과 요약, 미확인)
- **녹음 환경**: SoftBank Pepper(초기 버전) 머리 위 4마이크(모두 전방 지향 cardioid), 48 kHz. 세 부분으로 구성: 스피커 재생 녹음, 사람 화자 녹음, 잡음 녹음. 로봇 ego-noise와 겹친 발화 포함. 정답은 추적된 사람 ID별 3D 음원 위치(pickle)
- **목적**: 학습 기반 다중 음원(화자) 검출·위치 추정 벤치마크
- **Physical AI 활용 포인트**: 휴머노이드형 서비스 로봇에 실제로 달린 마이크로 녹음한 공개 위치 추정 데이터. 로봇 자체 팬·모터 잡음 아래에서 "누가 어디서 말하는지"를 찾는 과제라, 대화 상대 방향으로 머리 돌리기·빔포밍 → ASR 파이프라인의 앞단 평가에 쓸 수 있음. 전사(ASR 정답)는 스피커 재생분의 AMI 원본 전사와 연결 가능할 것으로 보이나 제공 여부는 미확인
- **라이선스/연구 이용**: 최종 사용자 라이선스 계약(EULA) 기반, 비상업 연구 전용(Zenodo 설명, 검색 결과 기준)
- **접근 방식**: 신청(Zenodo "Restricted" 레코드, EULA 동의 후 요청). 모델 코드는 GitHub idiap/nnsslm(BSD-3-Clause)
- **주요 사용 논문**: [Deep Neural Networks for Multiple Speaker Detection and Localization (ICRA 2018)](../papers/2018-DNN-Multi-Speaker-Localization-Pepper.md), 관련: He 외 Interspeech 2018(다중 음원 위치 추정+분류 멀티태스크), ICASSP 2019(위치 추정 신경망 적응)
- **출처**: https://www.idiap.ch/en/dataset/sslr , https://zenodo.org/records/4555356 , https://github.com/idiap/nnsslm , https://www.gla.ac.uk/external/mummer/outputs/datasets/
