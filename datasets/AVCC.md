# AVCC (Audio-Visual Conversation Corpus)
- **언어**: 영어
- **규모**: 31시간, 대화 29개·구간 408개. 영상 단위 분할 train 17 / val 5 / test 7. 테스트에 hold/shift 사건 1,730개(각 865개)
- **녹음 환경/특징**: YouTube·Twitch의 대본 없는 2~3인 대화. 고정 카메라 1대, 편집 없는 구간만 사용. 원본 음성 44.1 kHz, 모델용 16 kHz 모노
- **주석**: 단어 단위 전사(화자·시각, 수작업 교정), RTTM, 화자별 얼굴 박스, 차례 교환 사건, 사람 154명의 다음 화자 예측 4,290건
- **Physical AI 활용 포인트**: 마이크 1개·카메라 1대라는 로봇의 흔한 센서 조건에서 "다음에 누가 말하는가"를 평가. 전사가 있어 다화자 ASR·화자 분할 평가에도 쓸 여지가 있음. 실제 로봇 시점이나 ego-noise는 아님
- **라이선스/연구 이용**: 주석 CC BY-NC 4.0, 코드 MIT. 영상 저작권은 원저작자에게 있고 비상업 연구용으로만 공유 → **비상업 연구 가능, 상업 이용 불가**
- **접근 방식**: Hugging Face에서 이름·이메일·소속·용도를 적어 신청
- **주요 사용 논문**: [AVCC (arXiv 2611.13957)](../papers/2026-AVCC.md), [MuVAP (Interspeech 2026)](../papers/2026-MuVAP.md)
- **출처**: https://github.com/Haotian-Qi/AVCC (README 직접 확인), https://huggingface.co/datasets/Haotian-Qi/AVCC
