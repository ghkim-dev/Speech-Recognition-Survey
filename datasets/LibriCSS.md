# LibriCSS
- **언어**: 영어 (LibriSpeech 발화를 연결해 시뮬레이션한 대화를 스피커로 재생 후 원거리 마이크로 재녹음)
- **규모**: 약 1시간 세션 10개(각 10분 미니 세션 6개), 7채널 원형 어레이(반지름 4.25 cm)
- **녹음 환경**: 실제 방에서 재녹음한 7채널 원거리 데이터, 다양한 겹침 비율 설정. Kaldi 기반 ASR 평가 스크립트 제공
- **Physical AI 활용 포인트**: 연속 음성 분리(CSS)와 겹침 발화 처리 → 여러 사람이 동시에 말하는 환경의 로봇/디바이스
- **라이선스/연구 이용**: GitHub 저장소 LICENSE는 MIT(소프트웨어)이며, 원본 LibriSpeech는 CC BY 4.0임을 함께 명시. 재녹음 음성 자체에 대한 별도 문구는 없음
- **접근 방식**: 공개 다운로드 (GitHub: chenzhuo1011/libri_css)
- **주요 사용 논문**: [Continuous speech separation: dataset and analysis (ICASSP 2020)](../papers/2020-LibriCSS-Continuous-Speech-Separation.md)
- **출처**: https://arxiv.org/abs/2001.11482 , https://github.com/chenzhuo1011/libri_css/blob/master/LICENSE , https://www.emergentmind.com/topics/libricss (세션 구성, 2차 자료)
