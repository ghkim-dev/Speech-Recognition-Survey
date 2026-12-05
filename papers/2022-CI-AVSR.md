# CI-AVSR: A Cantonese Audio-Visual Speech Dataset for In-car Command Recognition
- **저자**: Wenliang Dai 외 12명 (HKUST) / LREC 2022, pp. 6786-6793 (arXiv 2201.03804)
- **문제**: 차량 실내는 엔진·도로·음악 잡음이 커서 음성만으로 명령 인식이 어렵고, 광둥어 시청각 데이터가 없음
- **방법**: 원어민 30명이 차량 명령 200종을 발화한 음성+영상 수집, 실제 차량 배경 잡음으로 10배 증강. 시청각 멀티모달 베이스라인 2종 구현
- **데이터셋/벤치마크**: [CI-AVSR](../datasets/CI-AVSR.md)
- **결과**: 시각 신호를 더하면 전체 성능이 좋아짐. 최고 모델도 clean 테스트에서는 잘 되지만 잡음 데이터 인식은 여전히 매우 어려움. 구체적 CER 수치는 미확인
- **Physical AI 시사점**: 차량 명령 인식에서 입술 영상이 잡음 강건성을 보완. 영어 차량 명령 공개 데이터가 드문 상황에서 시청각 차량 명령 과제 설계의 참고 사례
- **링크**: https://arxiv.org/abs/2201.03804 , https://aclanthology.org/2022.lrec-1.731
