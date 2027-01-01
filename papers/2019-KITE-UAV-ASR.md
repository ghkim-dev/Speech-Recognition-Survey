# Kite: Automatic Speech Recognition for Unmanned Aerial Vehicles
- **저자**: Dan Oneata, Horia Cucu / Interspeech 2019, pp. 2998-3002 (arXiv 1907.01195)
- **문제**: 범용 음성 인식기는 드론 명령 영역에서 성능이 크게 떨어지고, 이 영역의 공개 자료도 부족함
- **방법**: TDNN 음향 모델(Kaldi)과 RNN 언어 모델을 쓰고, 언어 모델을 드론 영역에 적응. 이미지를 함께 넣는 언어 모델은 Flickr8K로 초기화
- **데이터셋**: [KITE](../datasets/KITE.md)
- **결과**: 적응하지 않은 시스템 WER 56.2%, 정답 문법(gold FSG)을 쓴 시스템 11.7%. 이미지 기반 모델이 텍스트 전용보다 낫다고 보고(수치 미확인)
- **Physical AI 시사점**: 로봇 명령 인식에서는 음향 모델보다 먼저 어휘·문법 적응으로 얻을 이득이 클 수 있음. 정답 문법은 상한선에 가까운 조건이므로 실제 이득으로 읽으면 안 됨(해석)
- **링크**: https://arxiv.org/abs/1907.01195 (웹 검색 결과로 확인)
