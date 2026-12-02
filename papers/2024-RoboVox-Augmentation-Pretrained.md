# RoboVox Far Field Speaker Recognition: A Novel Data Augmentation Approach with Pretrained Models
- **저자**: Muhammad Sudipto Siam Dip 외 (Rajshahi University of Engineering & Technology, 전체 저자 미확인) / arXiv 2409.10240, 2024 (SP Cup 2024 관련)
- **문제**: RoboVox 원거리 화자 인식에서 등록(enrollment) 음성은 깨끗하고 시험 음성은 로봇이 멀리서 녹음해 조건이 어긋남
- **방법**: 사전학습 화자 모델(ResNet, ECAPA, TitaNet-large 등) 비교 + 등록 파일에 잡음을 더해 시험 조건과 맞추는 증강
- **데이터셋**: [RoboVox](../datasets/RoboVox.md)
- **결과**: 사전학습 모델 중 ResNet이 가장 좋음(DCF 0.84, EER 13.44%) → 등록 음성 잡음 증강 후 DCF 0.75, EER 12.79%. 같은 과제의 HYU 팀(EER 6.46%)과는 평가 셋·조건이 같은지 확인 못 해 직접 비교는 보류
- **Physical AI 시사점**: 로봇 현장에서 사용자를 등록할 때 "로봇 마이크 조건으로 등록 음성을 맞추는" 간단한 방법이 효과. 추가 학습 없이 사전학습 모델로 적용 가능
- **링크**: https://arxiv.org/abs/2409.10240
