# Talk the talk and walk the walk: Dialogue-driven navigation in unknown indoor environments
- **저자**: Thomas V. Ilyevsky, Jared S. Johansen, Jeffrey Mark Siskind (Purdue) / IEEE/RSJ IROS 2021
- **문제**: 처음 가 보는 건물에서 사람과 음성 대화로 길을 묻고 목적지를 찾아가는 로봇. 음성인식 오류가 섞인 대화를 이동 계획으로 바꿔야 함
- **방법**: (1) 음성 대화 전사를 이동 계획으로 바꾸는 transformer — 잡음 섞인 ASR 결과에 강건하도록 학습, 데이터 증강으로 여러 턴 대화와 되묻기 지원 (2) 2D CNN으로 이동 목표 생성. 사용 ASR 엔진·로봇 기종은 미확인
- **데이터셋**: [IROS 2021 대화 기반 내비게이션 데이터](../datasets/Dialogue-Driven-Navigation-IROS21.md) (전사-계획 쌍, 궤적-명령 쌍)
- **결과**: 실제 로봇으로 새 건물 3곳에서 39회 시험. Purdue 과제 발표 자료 기준 완전 성공 21회, 대화 성공·이동 실패 10회, 대화 실패·이동 성공 8회, 완전 실패 0회(건물별 HAMP 11, KNOY 14, ME 14회). 같은 환경에서 기존 VLN 방법 3개보다 좋다고 보고. 수치는 2차 자료(슬라이드) 기준
- **Physical AI 시사점**: 음성 명령 → 로봇 이동을 실제 ASR 오류까지 포함해 평가한 IEEE 로봇 학회 논문. 대화 실패가 39회 중 8회로, 음성·언어 이해가 이동보다 병목이 될 수 있음을 보여 줌. 다만 공개된 것은 오디오가 아니라 전사 위주로 보임(미확인)
- **링크**: https://par.nsf.gov/biblio/10284074 , https://engineering.purdue.edu/~qobi/papers/iros2021.pdf , https://dblp.org/rec/conf/iros/IlyevskyJS21.html , https://cps-vo.org/sites/cps-vo.org/files/cpsvo_file_nodes/NRI_Collaborative_Research_RobotSLANG_Simultaneous_Localization_Mapping_and_Language_Acquisition.pdf
