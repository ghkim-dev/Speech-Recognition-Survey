# Context-Aware Data Augmentation for Enhanced Speech Command Recognition in Industrial Environments
- **저자**: Giuseppe De Simone, Antonio Greco, Francesco Rosa, Alessia Saggese, Mario Vento (살레르노대) / Scientific Reports 15:17445, 2025-05, DOI 10.1038/s41598-025-01886-3
- **문제**: 현장 데이터를 많이 모으지 않고도 명령은 정확히 인식하고 소음·잡담은 거부해야 함
- **방법**: 호출어 검출 후 명령 인식(Conformer 계열은 관련 논문 기준). 실험실 녹음에 합성 음성, 작업자 거리를 흉내 낸 음량 조절, 산업 잡음을 추가
- **데이터셋**: [MIVIA Speech Command / MISC](../datasets/MIVIA-Speech-Command.md) (명령 10종 + 거부 1종, 평가 명령 표본 195개)
- **결과**: 실제 공장 표본에서 명령 인식·잡음 거부 모두 높은 재현율(저자 보고). 구체 수치 미확인
- **Physical AI 시사점**: 현장 녹음이 적을 때 쓸 수 있는 증강 절차. 다만 평가 명령 표본이 195개로 적어 해석에 주의
- **링크**: https://www.nature.com/articles/s41598-025-01886-3 (웹 검색 결과로 확인)
