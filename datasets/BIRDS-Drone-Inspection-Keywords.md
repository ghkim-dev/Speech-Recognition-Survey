# BIRDS 드론 점검 키워드 (Speech Dataset for Drone-Assisted Inspection)
- **언어**: 영어
- **규모**: 화자 8명 × 키워드 10개(BIRDS, Task, One, Two, Three, Four, Backward, Continue, Hover, Stop) × 약 50회. 곱하면 약 4,000개(계산값). 1~5번 화자는 기본 모델용, 6~8번은 새 화자 적응용
- **형식**: 1.5초 구간을 변환한 Mel-spectrogram **이미지**. 1~5번 화자는 MFCC·spectrogram 이미지도 제공. README는 이미지 배포만 설명하며, 원본 음성 파일이 Releases에 있는지는 미확인
- **녹음 환경**: 미확인(드론 잡음 포함 여부, 마이크 종류)
- **Physical AI 활용 포인트**: "무슨 명령인가"와 "허가된 사람인가"를 함께 평가할 수 있는 드문 로봇용 자료. BIRDS는 드론을 깨우는 호출어
- **라이선스/연구 이용**: **저장소에 LICENSE 파일과 이용 조건 표기가 없음**(직접 확인). README는 논문 인용만 요청하므로, 사용 전 저자 문의 권장
- **접근 방식**: 공개(GitHub Releases)
- **주요 사용 논문**: [Speaker-Keyword Classification (EAAI 2023)](../papers/2023-Speaker-Keyword-Drone-Inspection.md)
- **출처**: https://github.com/yuli1102/Speech-Dataset-for-Drone-Assisted-Inspection (README·파일 목록 직접 확인), https://arxiv.org/abs/2207.04027
