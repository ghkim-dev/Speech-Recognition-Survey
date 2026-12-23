# A Multi-Task Network for Speaker and Command Recognition in Industrial Environments
- **저자**: Stefano Bini, Gennaro Percannella, Alessia Saggese, Mario Vento (살레르노대) / Pattern Recognition Letters 176, 2023, pp. 62-68, DOI 10.1016/j.patrec.2023.10.022
- **문제**: 공장 로봇이 명령 내용과 말한 사람을 동시에 알아야 하지만 모델을 두 개 돌리기는 부담
- **방법**: 명령 인식과 화자 식별을 한 망에서 수행하고 GradNorm으로 두 과제의 학습 균형을 조절
- **데이터셋**: [MIVIA Speech Command / MISC](../datasets/MIVIA-Speech-Command.md) (초기판 MIVIA-ISC)
- **결과**: 단일 과제망 2개 대비 크기 47%·실행 시간 48% 감소. 화자 식별 정확도 11% 향상, 명령 인식은 약 3% 하락
- **Physical AI 시사점**: 권한 있는 작업자의 명령만 받는 로봇에 적합. 다만 명령 정확도 손실을 감수해야 함
- **링크**: https://www.iris.unisa.it/handle/11386/4860059 (웹 검색 결과로 확인)
