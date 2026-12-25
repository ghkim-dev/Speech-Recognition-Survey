# otoSpeech (Oto)
- **언어**: 영어
- **규모**: 원본 280시간, 정제본 141시간. 별도로 과제 중심 대화 20시간(otoSpeech Task) 발표
- **녹음 환경/특징**: 자발적 2인 전이중 대화. 280시간·141시간판의 차례 교환 라벨 유무는 미확인. Sesame는 TurnBench 학습셋 104시간이 Oto가 수집한 otoSpeech라고 설명하나, 위 판본들과의 포함 관계는 미확인
- **Physical AI 활용 포인트**: 겹침과 끼어들기가 자연스럽게 들어 있는 영어 대화로, 차례 교환 모델 사전학습에 활용. 로봇 음향은 아님
- **라이선스/연구 이용**: 280시간·141시간판 CC BY 4.0(논문 참고문헌 목록에서 확인, 데이터 카드 원문 미확인). Task판 미확인
- **접근 방식**: 공개 (Hugging Face `otoearth/otoSpeech-full-duplex-280h`, `otoearth/otoSpeech-full-duplex-processed-141h`)
- **주요 사용 논문**: [TurnBench](../papers/2026-TurnBench.md) (104시간 학습셋)
- **출처**: https://otoearth-readme.static.hf.space/README.md , https://turnbench.sesame.com/ , https://digg.com/ai/vl7xtvdf (Task판) (웹 검색 결과로 확인)
