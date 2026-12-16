# Kid-Whisper: Towards Bridging the Performance Gap in Automatic Speech Recognition for Children VS. Adults
- **저자**: Ahmed Adel Attia, Jing Liu, Wei Ai, Dorottya Demszky, Carol Espy-Wilson / AAAI/ACM AIES 2024 (Proc. 7(1), pp. 74–80, DOI 10.1609/aies.v7i1.31618), arXiv 2309.07927
- **문제**: 아동 음성 데이터가 적고 음향 특성이 달라 Whisper 등 범용 ASR의 아동 성능이 낮음
- **방법**: MyST(393시간)를 더 효율적으로 전처리(전사 정제·발화 필터링)해 179.2시간을 추출하고 Whisper-Small·Medium을 미세조정. MyST, CSLU 낭독·자발 발화, LibriSpeech test-clean으로 평가(성인 성능 저하 여부 확인)
- **결과**: MyST 테스트 WER Whisper-Small 13.93%→9.11%, Whisper-Medium 13.23%→8.61%(논문 보고치). 보지 않은 데이터셋(CSLU)에도 개선이 일반화된다고 보고. 학습 코드와 Hugging Face 체크포인트 공개
- **데이터셋**: [MyST](../datasets/MyST.md), [CSLU Kids (OGI)](../datasets/CSLU-Kids.md)
- **Physical AI 시사점**: 데이터 양보다 정제 품질이 아동 ASR 성능을 크게 좌우함. 공개 체크포인트는 소셜 로봇 아동 ASR의 바로 쓸 수 있는 기준 모델이며, 12-14 Janssens 2024(NAO 녹음 Whisper 평가)와 같은 로봇 녹음에서 재평가할 후보
- **링크**: https://arxiv.org/abs/2309.07927 , https://ojs.aaai.org/index.php/AIES/article/view/31618 , https://github.com/ahmedadelattia/whisperKids
