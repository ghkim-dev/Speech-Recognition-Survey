# Robust Speech Command Recognition in Challenging Industrial Environments
- **저자**: Stefano Bini, Vincenzo Carletti, Alessia Saggese, Mario Vento (살레르노대) / Computer Communications, 2024
- **문제**: 소음이 큰 공장에서 연산 자원이 적은 임베디드 장치로 로봇 명령을 인식
- **방법**: ResNet 기반 end-to-end 모델 + 커리큘럼 학습 + 학습 중 동적 잡음 증강
- **데이터셋**: [MIVIA Speech Command / MISC](../datasets/MIVIA-Speech-Command.md) (약 5만 표본, 공장 실녹음 MiPISC 1,984개 포함)
- **결과**: 영어·이탈리아어 모두 정확도 90% 초과(저자 보고). 모델 1.81 MB, NVIDIA Xavier NX에서 약 41 ms
- **Physical AI 시사점**: 클라우드 없이 로봇 위에서 돌릴 수 있는 크기와 지연. 코드 공개
- **링크**: https://www.sciencedirect.com/science/article/abs/pii/S0140366424002858 , https://github.com/MiviaLab/command_recognition (웹 검색 결과로 확인)
