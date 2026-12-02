# Partially Adaptive Multichannel Joint Reduction of Ego-noise and Environmental Noise
- **저자**: Huajian Fang, Niklas Wittmer, Johannes Twiefel, Stefan Wermter, Timo Gerkmann (함부르크 대학) / IEEE ICASSP 2023, pp. 1–5, DOI 10.1109/ICASSP49357.2023.10096344
- **문제**: 로봇 자체 잡음(ego-noise, 모터·관절)과 주변 환경 잡음이 동시에 섞이는데, 기존 방법은 ego-noise 제거를 환경 잡음과 따로 다룸
- **방법**: 다채널 VAE 음성 prior + NMF 잡음 모델. 잡음 사전(dictionary)의 일부는 ego-noise로 미리 학습해 고정하고, 나머지는 처음 보는 환경 잡음에 맞춰 적응(partially adaptive)
- **데이터셋**: 자체 녹음. 검색 결과 요약에 따르면 NAO H25 로봇 머리의 내장 4마이크 위치에 외부 마이크를 달고, 스피커로 재생한 TIMIT 음성과 미리 정한 오른팔 동작의 ego-noise를 녹음한 뒤 DEMAND 환경 잡음을 섞음(원문 표·수치 직접 확인 못 함 → 세부는 미확인). 데이터 공개 여부 미확인. 관련: [DEMAND](../datasets/DEMAND.md)
- **결과**: POLQA, SI-SDR, WER로 비교. ego-noise만 있을 때는 완전 적응 방식이 가장 나쁨(POLQA·SI-SDR 최저, WER 최고). ego-noise와 환경 잡음이 함께 있을 때는 부분 적응 방식이 완전 고정·완전 적응보다 좋음. 구체 수치는 미확인
- **Physical AI 시사점**: 휴머노이드형 로봇(NAO) 머리 마이크에서 "알려진 자기 잡음 + 모르는 환경 잡음"을 분리해 다루는 설계. 로봇 기종별로 ego-noise만 미리 학습해 두는 방식은 드론 어댑터([2024-Drone-SE-Adapter](2024-Drone-SE-Adapter.md))·모터 상태 조건화([2020-Motor-State-Latent-ASR](2020-Motor-State-Latent-ASR.md))와 같은 흐름
- **링크**: https://arxiv.org/abs/2303.15042 , https://www.inf.uni-hamburg.de/en/inst/ab/sp/publications/icassp2023-multichannelpartial.html , https://ediss.sub.uni-hamburg.de/bitstream/ediss/11746/1/Dissertation_Fang_FINALVERSION_signed.pdf
