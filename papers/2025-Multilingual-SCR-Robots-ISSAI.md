# Multilingual Speech Command Recognition for Voice Controlled Robots and Smart Systems
- **저자**: Askat Kuzdeuov, Huseyin Atakan Varol (ISSAI, 나자르바예프대) / ICCAR 2025
- **문제**: 로봇 음성 명령 데이터가 영어에 치우침
- **방법**: Keyword-MLP로 단일 언어·다국어 모델을 학습해 비교
- **데이터셋**: [MSC](../datasets/MSC-Kazakh-Tatar-Russian.md), [Speech Commands v2](../datasets/Speech-Commands.md)
- **결과**: 다국어 모델 정확도: 카자흐어 98.57%, 타타르어 99.33%, 러시아어 96.86%, 영어 97.33%. Jetson Orin NX에서 추론 약 0.008초
- **Physical AI 시사점**: 언어별 모델을 따로 두지 않고도 엣지에서 실시간 처리 가능. 잡음·원거리 조건 결과는 미확인
- **링크**: https://issai.nu.edu.kz/2025/07/01/multilingual-speech-command-recognition-for-voice-controlled-robots-and-smart-systems/ (웹 검색 결과로 확인)
