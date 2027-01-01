# A Multi-tasking Model of Speaker-Keyword Classification for Keeping Human in the Loop of Drone-assisted Inspection
- **저자**: Yu Li, Anisha Parsan, Bill Wang, Penghao Dong, Shanshan Yao, Ruwen Qin / Engineering Applications of Artificial Intelligence 117, 2023 (arXiv 2207.04027)
- **문제**: 점검 드론은 허가된 점검자의 명령만 따라야 함
- **방법**: 특징 추출기를 공유한 뒤 화자 특징과 키워드 특징으로 나누는 Share-Split-Collaborate 구조
- **데이터셋**: [BIRDS 드론 점검 키워드](../datasets/BIRDS-Drone-Inspection-Keywords.md), 비교용 AudioMNIST
- **결과**: 허가 화자 5명 기준 키워드 평균 정확도 95.3% 이상, 화자 분류 99.2%. 허가된 사람 확인 93.9% 이상, **미허가자 탐지 76.1%**. 새 점검자 적응에는 키워드당 약 5회 발화면 충분
- **Physical AI 시사점**: 아는 화자를 구분하는 것보다 모르는 사람을 거르는 쪽이 훨씬 어려움. 화자 8명 규모이므로 일반화는 제한적이고, 위험한 명령은 음성 인증만으로 허가하지 않는 편이 안전(해석)
- **링크**: https://arxiv.org/abs/2207.04027 (수치는 검색으로 확인한 초록 기준, 저장소 README는 직접 확인)
