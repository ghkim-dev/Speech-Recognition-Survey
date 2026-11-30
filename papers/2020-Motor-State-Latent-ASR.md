# Augmented Latent Features of DNN-Based ASR for Motor-Driven Robots
- **저자**: Moa Lee, Joon-Hyuk Chang (한양대학교) / Applied Sciences 10(13):4602, 2020 (사전 버전: arXiv 1808.08702, 2018, "Augmenting Bottleneck Features of DNN Employing Motor State for Speech Recognition at Humanoid Robots")
- **문제**: 로봇이 움직이거나 몸을 흔들 때 모터·팬·기계 부품 잡음(ego-noise)이 마이크 가까이에서 발생해 ASR 성능이 떨어짐
- **방법**: 로봇이 이미 아는 순간 모터 on/off 상태를 보조 입력으로 사용. 단순 one-hot 대신 bottleneck 네트워크로 "모터 상태에 따라 달라지는 잠재 특징"을 만들어 음향 특징과 함께 DNN 음향 모델에 넣음
- **데이터셋/벤치마크**: 휴머노이드 로봇 모터 잡음 + 음성 코퍼스 (로봇 기종·코퍼스·시간은 확인 못 함 → 미확인), 비공개로 보임
- **결과**: 모터 정보를 쓰지 않는 경우와 one-hot 모터 상태 입력보다 모두 우수(논문 요지). WER 수치는 확인 못 함
- **Physical AI 시사점**: 11-28에 정리한 "로봇 내부 상태 조건화"(rotor-conditioned SE 2025, UAV KWS NPC 2026, Direction-Aware KWS 2026)의 초기 사례. 2018년에 이미 지상 휴머노이드 ASR에서 같은 발상이 나왔다는 점에서 흐름의 출발점으로 볼 수 있음
- **링크**: https://doi.org/10.3390/app10134602 , https://arxiv.org/abs/1808.08702 , https://repository.hanyang.ac.kr/bitstream/20.500.11754/169489/1/Augmented%20Latent%20Features%20of%20Deep%20Neural%20Network-Based%20Automatic%20Speech%20Recognition%20for%20Motor-Driven%20Robots.pdf
