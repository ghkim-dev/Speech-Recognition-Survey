# Audio2Tool
- **언어**: 영어
- **규모**: 약 30,000 질의(논문). 공개본은 약 3.07만 행(Hugging Face 카드, 웹 검색 확인). 저자도 두 수치를 아직 맞추는 중이라고 README에 명시
- **구성**: 스마트카·스마트홈·웨어러블 3개 영역, 난이도 8단계(직접, 매개변수, 다중 의도, 암시, 잡담 속 명령, 말 고침, 다중 턴, 화자 혼합). 단계 2는 5,800개, 단계 3~7은 각 4,560개, 단계 3~7의 도구는 152종(프로젝트 페이지 표)
- **녹음 환경**: **실녹음이 아님**. 제로샷 음성 복제 TTS로 합성하고 여러 잡음을 입힘
- **Physical AI 활용 포인트**: 전사 정확도가 아니라 "올바른 기능을 올바른 값으로 호출했는가"를 평가. 차량 명령(회생제동, 충전 전류, 시트 등)이 포함되고, 말 고침 단계는 로봇이 앞선 명령을 취소하는 상황과 유사(해석)
- **라이선스/연구 이용**: 데이터 CC BY-NC 4.0(이전 커밋의 카드 기준, 현행 카드 미확인), 코드 MIT(GitHub 확인) → 비상업 연구 가능으로 보임
- **접근 방식**: 공개(Hugging Face `RVtech/Audio2Tool`). 순위용 비공개 평가셋은 조건 동의 필요
- **주요 사용 논문**: [Audio2Tool (Interspeech 2026)](../papers/2026-Audio2Tool.md)
- **출처**: https://github.com/audio2tool/audio2tool.github.io , https://github.com/audio2tool/Audio2Tool (직접 확인), https://huggingface.co/datasets/RVtech/Audio2Tool (웹 검색 결과로 확인)
