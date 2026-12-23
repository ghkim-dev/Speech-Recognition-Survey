# Robust Understanding of Robot-Directed Speech Commands Using Sequence to Sequence With Noise Injection
- **저자**: Yuuki Tada, Yoshinobu Hagiwara, Hiroki Tanaka, Tadahiro Taniguchi (리쓰메이칸대) / Frontiers in Robotics and AI, 2020-01, DOI 10.3389/frobt.2019.00144
- **문제**: ASR 결과에 오류가 있으면 기존 의미 분석기가 로봇 명령을 잘못 해석
- **방법**: 학습 때 음소열에 잡음을 넣은 인코더-디코더 의미 분석기(Seq2Seq-NI)
- **데이터셋**: RoboCup@Home GPSR(범용 서비스 로봇) 과제 명령
- **결과**: 기준 방법보다 우수(저자 보고). 세부 수치 미확인
- **Physical AI 시사점**: ASR을 바꾸지 않고 뒷단에서 인식 오류를 견디는 초기 사례. SIFToM(맥락 복원), RobustVLA(교란 학습)로 이어지는 흐름
- **링크**: https://www.frontiersin.org/articles/10.3389/frobt.2019.00144/full (웹 검색 결과로 확인)
