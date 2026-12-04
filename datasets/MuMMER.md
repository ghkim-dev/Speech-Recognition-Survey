# MuMMER Data Set (Idiap, Pepper 다자 HRI)
- **언어**: 미확인(핀란드 쇼핑몰 배치 과제지만 이 데이터의 녹음 장소·발화 언어는 검색 결과로 확인 못 함)
- **규모**: 멀티모달 녹음 1시간 29분, 로봇 시점 클립 33개(각 1~4분), 한 프레임 최대 9명, 얼굴 주석 506,713개(Idiap 페이지 기준)
- **녹음 환경**: SoftBank Pepper와 사람들이 퀴즈·잡담·길 안내 같은 엔터테인먼트 시나리오로 자유롭게 상호작용. Kinect v2·Intel D435 컬러/깊이 영상 + Pepper 자체 영상. 오디오 채널 구성(Pepper 머리 4마이크 포함 여부)은 미확인
- **주석**: 세 컬러 영상의 얼굴 위치와 신원(ID). 음성 전사·화자 구간 주석은 확인 못 함(미확인)
- **Physical AI 활용 포인트**: 실제 서비스 로봇 시점의 다자 대화 장면. 음성인식 정답은 없어 직접 ASR 학습용은 아니지만, "누구에게 답할지(addressee)·누가 말하는지" 판단을 위한 시청각 화자 재식별·추적 앞단 평가에 쓸 수 있음. 같은 과제의 오디오 전용 데이터 [SSLR](SSLR.md)과 짝을 이룸
- **라이선스/연구 이용**: EULA 기반, 비상업 연구 전용(Zenodo 설명)
- **접근 방식**: 신청(Zenodo Restricted, 기관 이메일로 요청). 주의: Idiap 페이지에 "프라이버시 때문에 얼굴 블러·오디오 제거"와 "배포 데이터는 블러 없는 원본·오디오 포함"이 함께 적혀 있어 **오디오 포함 여부가 출처상 모순** → 미확인
- **주요 사용 논문**: Canévet, He, Motlicek, Odobez, "The MuMMER Data Set for Robot Perception in Multi-party HRI Scenarios", IEEE RO-MAN 2020, pp. 1294-1300 (DOI 10.1109/RO-MAN47096.2020.9223340). 베이스라인 IHPER2로 신원 precision/recall 약 80%, MOTA 80% 이상
- **출처**: https://www.idiap.ch/dataset/mummer , https://zenodo.org/records/3989642 , https://infoscience.epfl.ch/record/282704 , https://www.gla.ac.uk/external/mummer/outputs/datasets
