# DOANet: A Deep Dilated Convolutional Neural Network Approach for Search and Rescue with Drone-Embedded Sound Source Localization
- **저자**: Alif Bin Abdul Qayyum, K. M. Naimul Hassan, Adrita Anika, Md. Farhan Shadiq, Md Mushfiqur Rahman, Md. Tariqul Islam, Sheikh Asif Imran, Shahruk Hossain, Mohammad Ariful Haque (BUET로 추정, 미확인) / EURASIP Journal on Audio, Speech, and Music Processing 2020 (DOI 10.1186/s13636-020-00184-2)
- **문제**: 드론 탑재 마이크 어레이는 로터·바람 잡음이 커서 음원 방향(DOA) 추정이 어려움
- **방법**: 마이크 어레이 원신호(raw audio)를 1차원 dilated CNN에 넣어 방위각·고도각을 바로 추정. 수작업 특징과 ego-noise 제거 전처리를 쓰지 않음. 정지·비행 상태 모두 대상
- **데이터셋**: IEEE SP Cup 2019 데이터([SPCup19](../datasets/SPCup19-Drone-SSL.md), [DREGON](../datasets/DREGON.md) 기반 8채널 큐브 어레이)
- **결과**: 잡음 제거 유무와 관계없이 angular spectrum 기준선 대비 나은 결과(논문 요지). 정확 오차 수치는 확인 못 함 → 미확인
- **Physical AI 시사점**: 11-28 후보 처리. SP Cup 2019 참가팀 방법을 정식 논문화한 것으로, 잡음 제거 없이 end-to-end로 DOA를 학습하는 접근. 11-28의 KWDOA·Direction-Aware KWS처럼 방향 정보를 KWS/ASR 앞단에 쓰는 구조와 연결 가능
- **링크**: https://doi.org/10.1186/s13636-020-00184-2 , https://doaj.org/article/11c16cc8a0c74ff5a90e71809722c527
