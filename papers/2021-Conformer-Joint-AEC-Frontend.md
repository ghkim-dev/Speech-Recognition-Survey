# A Conformer-based ASR Frontend for Joint Acoustic Echo Cancellation, Speech Enhancement and Speech Separation
- **저자**: Tom O'Malley, Arun Narayanan, Quan Wang, Alex Park, James Walker, Nathan Howard (Google) / ASRU 2021 (IEEE), DOI 10.1109/ASRU51503.2021.9687942, arXiv 2111.09935
- **문제**: 기기 에코, 배경 잡음, 다른 사람의 말이 동시에 섞임
- **방법**: Conformer 기반 단일 전단 모델로 세 문제를 함께 처리해 ASR에 전달
- **데이터셋**: 자체(공개 여부 미확인)
- **결과**: 기준 대비 에코 71%, 잡음 10%, 경쟁 화자 26% 개선. 과제별 전용 모델과의 차이는 각각 10%, 2%, 3% 이내. 절대 WER 미확인
- **Physical AI 시사점**: 로봇은 세 조건이 한꺼번에 나타나므로 모듈을 늘어놓는 대신 하나로 합치는 구성이 메모리·지연에 유리할 수 있음(해석)
- **링크**: https://arxiv.org/abs/2111.09935 (웹 검색 결과로 확인)
