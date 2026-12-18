# Exploring Self-supervised Pre-trained ASR Models For Dysarthric and Elderly Speech Recognition
- **저자**: Shujie Hu, Xurong Xie, Zengrui Jin, Mengzhe Geng, Yi Wang, Mingyu Cui, Jiajun Deng, Xunying Liu, Helen Meng (CUHK, 중국과학원 소프트웨어연구소) / **ICASSP 2023** (arXiv 2302.14564, IEEE SPS ICASSP 2023 발표 목록으로 확인, IEEE Xplore 페이지 미확인)
- **문제**: 구음장애·고령자 음성은 데이터가 적고 일반 성인 음성과 도메인 차이가 커 wav2vec2.0 등 SSL 모델을 그대로 미세조정하면 한계가 있음
- **방법**: 도메인 적응한 wav2vec2.0을 하이브리드 TDNN·Conformer 시스템에 통합 — 입력 특징 융합, 프레임 단위 공동 디코딩, 다중 패스 재점수화
- **데이터셋/벤치마크**: UASpeech(구음장애, 테스트 16명), DementiaBank Pitt(고령자)
- **결과**: 단독 wav2vec2.0 대비 WER 8.22%p·3.43%p 절대(26.71%·15.88% 상대) 감소. 당시 최저 공개 WER UASpeech 22.56%(매우 낮은 명료도 52.53%, 미등장 단어 39.09%), Pitt 18.17%
- **Physical AI 시사점**: 12-17 정리한 2024 확장판(arXiv 2407.13782)의 원형. 소량 비표준 화자 데이터에서는 SSL 단독보다 "SSL 특징 + 기존 하이브리드 시스템" 결합이 유리하다는 근거로, 돌봄 로봇의 고령 사용자 적응 설계에 참고
- **링크**: https://arxiv.org/abs/2302.14564 , https://rc.signalprocessingsociety.org/conferences/icassp-2023/spsicassp23vid0757 (웹 검색 결과로 확인)
