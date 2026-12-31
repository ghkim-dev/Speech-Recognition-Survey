# Audio2Tool: Speak, Call, Act – A Dataset for Benchmarking Speech Tool Use
- **저자**: Ramit Pahwa, Apoorva Beedu, Parivesh Priye, Rutu Gandhi, Saloni Takawale, Aruna Baijal, Zengli Yang / Interspeech 2026, pp. 3453–3457, DOI 10.21437/Interspeech.2026-2857
- **문제**: 음성 명령이 올바른 기능 호출로 이어지는지 재는 벤치마크가 부족
- **방법**: 3개 영역·8단계 난이도의 질의를 음성 복제 TTS와 잡음으로 합성. 도구 이름, 완전 일치, 매개변수 정밀도·재현율로 평가
- **데이터셋**: [Audio2Tool](../datasets/Audio2Tool.md)
- **결과**: 음성 직접 입력 모델이 강한 ASR+LLM 결합을 아직 일관되게 앞서지 못함. 모델별 수치 미확인
- **Physical AI 시사점**: 현재는 ASR과 LLM을 나눈 구성도 유효한 선택. 오류가 어느 단계에서 났는지 확인하기도 쉬움(해석)
- **링크**: https://www.isca-archive.org/interspeech_2026/pahwa26_interspeech.html (서지·구성은 프로젝트 저장소로 직접 확인, 결과는 웹 검색 결과로 확인)
