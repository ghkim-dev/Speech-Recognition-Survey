# Speaking with Robots in Noisy Environments
- **저자**: Shuubham Ojha, Felix Gervits, Carol Espy-Wilson / ACM/IEEE HRI 2025, pp. 1057-1061
- **문제**: 의료·군·공공장소처럼 시끄러운 곳에서 로봇 ASR 성능이 떨어짐
- **방법**: LibriSpeech 100시간에 잡음을 섞은 학습 데이터를 만들고, 이를 학습한 음성 강화 모델(StoRM, DeepFilterNet 3)을 Whisper와 함께 평가
- **데이터셋**: [HRI 잡음 음성 데이터셋](../datasets/Noisy-LibriSpeech-HRI.md)
- **결과**: 잡음 음성에서 Whisper 정확도 향상, 실제 HRI 과제에서도 시험(저자 보고). WER 수치 미확인
- **Physical AI 시사점**: 데이터와 모델을 공개해 로봇용 음성 강화의 재현 기준으로 쓸 수 있음
- **링크**: https://dl.acm.org/doi/abs/10.5555/3721488.3721621 , https://zenodo.org/records/13901360 (웹 검색 결과로 확인)
