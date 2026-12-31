# Proactive for Uncertainty: Cause-Aware Error Diagnosis and Interactive Clarification for Spoken Dialogue Systems
- **저자**: Yizhou Peng, Ziyang Ma, Changsong Liu, Yi-Wen Chao, Xie Chen, Eng Siong Chng / arXiv 2605.25404, 2026-05
- **문제**: ASR 신뢰도 점수는 누락 오류를 놓치고, 소리를 못 들은 것과 말을 이해하지 못한 것을 구분하지 못함
- **방법**: ASR 내부 표현 위에 작은 검출기를 두어 오류를 지각·이해·누락으로 나누고, LLM이 그 진단으로 되묻기를 계획
- **데이터셋**: 미확인
- **결과**: 영역 변화 오류의 재현율 57.96%(기준 방법 23.66%). WER 감소는 초록 최대 30% / 결론 31%, 후속 과제 개선은 초록 17% / 결론 19%로 논문 안에서 표기가 다름
- **Physical AI 시사점**: 원인에 따라 로봇의 대응을 나눌 수 있음. 못 들었으면 다가가거나 다시 요청하고, 이해하지 못했으면 뜻을 물음(해석)
- **링크**: https://arxiv.org/abs/2605.25404 (웹 검색 결과로 확인)
