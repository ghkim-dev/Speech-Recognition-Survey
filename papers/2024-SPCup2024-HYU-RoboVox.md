# Team HYU ASML ROBOVOX SP Cup 2024 System Description
- **저자**: Jeong-Hwan Choi, Gaeun Kim, Hee-Jae Lee, Seyun Ahn, Hyun-Soo Kim, Joon-Hyuk Chang (한양대 등) / arXiv 2407.11365, 2024 (IEEE SP Cup 2024 @ ICASSP 2024 참가 보고서)
- **문제**: IEEE Signal Processing Cup 2024 ROBOVOX 과제 — 이동 로봇이 거리·잡음·잔향이 바뀌는 실내에서 녹음한 음성으로 원거리 문장 독립 화자 검증. 단일 채널·다채널 두 트랙
- **방법**: ResNet과 ECAPA-TDNN 화자 임베딩 결합, 코사인 점수. 데이터 증강(ROBOVOX 샘플 파일을 부가 잡음으로 사용)과 학습 발화 길이 조정에 집중
- **데이터셋**: [RoboVox](../datasets/RoboVox.md) (SP Cup 2024 과제 데이터)
- **결과**: 공개 리더보드 2위, DCF 0.5245, EER 6.46%
- **Physical AI 시사점**: 로봇 탑재 마이크 원거리 화자 검증에서 "로봇 현장 잡음으로 증강"이 핵심이라는 점. 명령 권한 확인(누가 말했나) 같은 로봇 음성 인터페이스 앞단에 참고. 공식 챌린지 종합 결과(전체 순위)는 확인 못 함(SPS 페이지에 Grand Prize 결선 IITH 팀만 확인)
- **링크**: https://arxiv.org/abs/2407.11365 , https://signalprocessingsociety.org/community-involvement/ieee-signal-processing-cup-2024
