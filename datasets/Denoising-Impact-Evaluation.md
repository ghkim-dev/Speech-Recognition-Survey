# Denoising Impact Evaluation Dataset (Eka Care)
- **언어**: 영어로 추정(인도 의료 용어 포함)
- **규모**: 의료 음성 500개 × 20개 조건 = 10,000개 파일. 조건은 원본, 잡음 9종, 각각의 잡음 제거본
- **녹음 환경**: 기존 의료 음성 녹음에 합성 잡음 추가. 병원 배경음·짧은 충격음(기기 알림음, 문 닫는 소리)은 SNR 10·30·50 dB, 가우시안 잡음은 진폭 3단계
- **Physical AI 활용 포인트**: 잡음 제거 전처리를 넣을지 말지를 같은 음성으로 비교. 로봇 ego-noise로 바꿔 같은 실험을 반복하기 좋은 틀(해석)
- **라이선스/연구 이용**: 코드 저장소는 MIT(직접 확인). 원본 의료 ASR 데이터는 AIKosh 목록에 MIT로 표기. 이 파생 데이터셋 카드의 라이선스는 미확인
- **접근 방식**: 공개(Hugging Face). 모델별 결과 CSV는 GitHub에서 제공
- **주요 사용 논문**: [When De-noising Hurts (arXiv 2025)](../papers/2025-When-Denoising-Hurts.md)
- **출처**: https://github.com/eka-care/when-denoising-hurts (README·결과 CSV 직접 확인), https://huggingface.co/datasets/ekacare/denoising-impact-evaluation-dataset (미접속)
