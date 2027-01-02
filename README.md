# Speech-Recognition-Survey

Physical AI(로봇, 체화 에이전트, 휴머노이드, 자율주행·차량, 스마트/엣지 디바이스)에서 활용 가능한 음성인식(ASR, KWS, 원거리·다채널, 잡음·잔향, 음성 명령 로봇 제어, 음성-언어-행동 모델)용 **공개 데이터셋**과 **관련 논문**을 매일 조사해 정리합니다.

## 조사 기준
1. 연구 목적 이용 가능 여부 우선 확인(상업적 이용은 참고). 라이선스와 접근 방식(공개/신청/LDC 유료) 명시
2. 영어 데이터셋 우선, IEEE 계열(ICASSP, ASRU, SLT, TASLP, ICRA, IROS, RA-L) 우선. Interspeech·CoRL·arXiv는 보조
3. 데이터셋과 대표 논문 연결
4. 확인하지 못한 수치·라이선스는 "미확인"으로 표기하고 출처 URL 기재

## 데이터셋 요약
| 이름 | 언어 | 규모 | 녹음 환경/특징 | Physical AI 활용 포인트 | 라이선스·연구 이용 | 접근 방식 | 주요 사용 논문/학회 | 링크 |
|---|---|---|---|---|---|---|---|---|
| CHiME-6 | 영어 | 20 세션 (학습/검증/평가 약 34/2/5시간) | 가정 저녁 식사, Kinect 6대 | 가정 내 다화자 원거리 | 비상업 연구 라이선스(CC BY-SA 여부 미확인) | 신청 | CHiME-6 Challenge (arXiv) | [상세](datasets/CHiME-6.md) |
| LibriCSS | 영어 | 약 10시간, 10세션 | LibriSpeech 재녹음, 겹침 비율 다양 | 연속 음성 분리 | 저장소 MIT(소프트웨어), 데이터 라이선스 미확인 | 공개 (GitHub) | ICASSP 2020 | [상세](datasets/LibriCSS.md) |
| Speech Commands | 영어 | v2 105,829발화·35단어·2,618명 | 1초 단어, 크라우드소싱 | 엣지 KWS | CC BY 4.0 | 공개 | Warden 2018 (arXiv) | [상세](datasets/Speech-Commands.md) |
| VOiCES | 영어 | 원본 약 15시간·300명, 마이크당 약 120시간 | 실제 방 재생·재녹음, 잡음 동시 재생 | 원거리·잡음·잔향 | CC BY 4.0 | 공개 | VOiCES Challenge 2019 (Interspeech) | [상세](datasets/VOiCES.md) |
| REVERB | 영어 | 학습 7,861·개발 1,663·평가 2,548발화 | 시뮬레이션+실녹음(MC-WSJ-AV) | 잔향 강건 ASR | LDC 챌린지 라이선스(일반 조건 미확인) | LDC | EURASIP JASP 2016 | [상세](datasets/REVERB.md) |
| DiPCo | 영어 | 10 세션(15~45분) | 식탁 대화, 7마이크 어레이 5대 | 스마트 스피커·가정 로봇 | CDLA-Permissive(미러 기준, 미확인) | 공개 (Zenodo) | arXiv 2019 | [상세](datasets/DiPCo.md) |
| DIRHA-English | 영어 | LDC2018S01 약 85시간 | 다실 아파트, 다수 마이크 | 홈 음성 상호작용 | LDC 조건 미확인 | LDC | ASRU 2015 | [상세](datasets/DIRHA-English.md) |
| AMI | 영어 | 약 100시간 | 회의, 근접+원거리 마이크 | 다화자 회의·diarization | CC BY 4.0 | 공개 | Carletta et al. 2005 | [상세](datasets/AMI.md) |
| MChRSR | 영어 | 12시간 | PR2 이동 중 다채널 녹음 | 로봇 ego-noise ASR | 미확인 | 미확인 | 2017 | [상세](datasets/MChRSR.md) |
| CHiME-3/4 | 영어 | 학습 약 20시간(실 1,600+시뮬 7,138 문장), dev/test 각 1,640/1,320 문장 | 태블릿 6채널, 버스·카페·거리·보행구역 (CHiME-4는 6/2/1채널 트랙) | 모바일 다채널 잡음 ASR | CHiME-3는 LDC 비회원 계약, CHiME-4 미확인 | LDC2017S24 | ASRU 2015, CSL 2017 | [상세](datasets/CHiME-3-4.md) |
| VoiceBank+DEMAND | 영어 | 학습 11,572 발화/28 화자(2차 자료) | VCTK+DEMAND 잡음 병렬 48kHz | 음성 향상 전처리 | 구 레코드 CC BY 4.0, 현행 미확인 | 공개 (Edinburgh) | 미확인 | [상세](datasets/VoiceBank-DEMAND.md) |
| DEMAND | 비음성(잡음) | 미확인 (16채널, 6개 환경 범주) | 16마이크 어레이 실환경 잡음 | 잡음 강건 ASR·음성 향상 잡음원 | CC BY-SA 3.0 (Zenodo 원본) | 공개 (Zenodo) | Thiemann 외 2013 | [상세](datasets/DEMAND.md) |
| OmniAction | 영어(합성 음성, 미확인) | 141,162 에피소드, 스킬 112·객체 748, 화자 5k+ | Open-X 과제를 맥락형 음성 지시로 재작성·합성, 지시 유형 6개 | 음성-VLA | CC BY-NC 4.0(HF, 2차 확인) | 공개 (HF) | RoboOmni (ICLR 2026) | [상세](datasets/OmniAction.md) |
| MIVIA Speech Command / MISC | 영어·이탈리아어 | MISC: 31개 명령, 실녹음 9,342+공장 1,984+합성 5,084+거부 32,265개 | 로봇·작업대 마이크, 실제 생산 라인 | 협동 로봇 명령 인식·오작동 거부 | FELICE판 CC BY 4.0(2차 확인), MISC 미확인 | 공개 (Zenodo) | PRL 2023, Computer Communications 2024, Scientific Reports 2025 | [상세](datasets/MIVIA-Speech-Command.md) |
| VoCub | 영어 | 103 명령/29화자 | iCub 명령 | 휴머노이드 명령 인식 | 미확인 | 공개 | 미확인 | [상세](datasets/VoCub.md) |
| SLURP | 영어 | 실녹음 약 72K + 합성 약 69K 발화, 18 시나리오 | 홈 로봇 비서 명령, 177 화자 | 홈 로봇 음성 명령 SLU | 텍스트 CC BY 4.0 / 오디오 CC BY-NC 4.0 | 공개 (GitHub+Zenodo) | EMNLP 2020 | [상세](datasets/SLURP.md) |
| Fluent Speech Commands | 영어 | 30,043 발화/97 화자, 약 19시간 | 스마트홈 제어 명령, 16kHz 근접 | 엣지 E2E 의도 인식 | 학술 연구 전용(미확인) | 신청 | Interspeech 2019 | [상세](datasets/Fluent-Speech-Commands.md) |
| OpenX-Sound | 비해당(오디오) | 미확인 | OXE 궤적+동기화 오디오 | 음향 큐 기반 VSLA 학습 | 미확인 | 공개 (HF) | HEAR (IJRR 2026) | [상세](datasets/OpenX-Sound.md) |
| STOP | 영어 | 236,477 오디오, 약 218시간, 885 화자 | TOPv2 질의 낭독, 계층형 의도·슬롯 파스 | 복합 음성 명령 구조적 SLU | 미확인 (LICENSE 링크 접속 불가) | 공개 (Meta) | IEEE SLT 2022 | [상세](datasets/STOP.md) |
| Timers and Such | 영어 | 실+합성, 약 12.9GB (발화 수 미확인) | 숫자 명령 4개 의도(타이머·알람·계산·단위) | 엣지 음성 비서 숫자 명령 | CC0 (논문 기준) | 공개 (Zenodo) | NeurIPS 2021 D&B | [상세](datasets/Timers-and-Such.md) |
| EasyCom | 영어 | 약 5시간 18분(오류 포함 6.6시간), 세션 12개 | AR 안경 6채널+1인칭 영상, 레스토랑 잡음, 머리 자세 | 착용형·머리 장착 이동 어레이 음성 향상/ASR | CC BY-NC 4.0 | 공개 (GitHub) | arXiv 2021 | [상세](datasets/EasyCom.md) |
| SpokenWOZ | 영어 | 5.7k 대화, 203k 턴, 약 249시간, 8 도메인 | 전화 통화 사람 간 과업 지향 대화 | 다중 턴 음성 대화 로봇·비서 | CC BY-NC 4.0 | 공개 (test 비공개) | NeurIPS 2023 D&B | [상세](datasets/SpokenWOZ.md) |
| SPEAR | 영어 | D1~D4, Core Train 압축 78 GB, 세션 15개 (총 시간 미확인) | EasyCom 실녹음(D1)+TASCAR 시뮬레이션(D2~D4) | 머리 장착 이동 어레이 향상, sim-to-real 비교 | 미확인(원본 EasyCom은 CC BY-NC 4.0) | 공개 (Eval은 요청) | IWAENC 2022 | [상세](datasets/SPEAR.md) |
| MMCSG | 영어 | 530 녹음, 약 26.3시간 | Aria 안경 7채널(48kHz)+IMU+영상, 양자 대화 | 착용형 스트리밍 다화자 ASR, 자기/상대 발화 구분 | Meta Data License(연구용, 세부 미확인) | 신청 | CHiME-8 (2024) | [상세](datasets/MMCSG.md) |
| NOTSOFAR-1 | 영어 | 실회의 237개(평균 6분, 회의실 30곳, 화자 35명) + 시뮬레이션 약 1,000시간 | 회의실 탁자 위 단일 장치(단일/다채널), 조건 해시태그 | 고정 단일 기기 원거리 다화자 화자 귀속 전사 | CC BY 4.0 (Dev-set-2 제외) | 공개 (HF) | Interspeech 2024 | [상세](datasets/NOTSOFAR-1.md) |
| CAVEMOVE | 비해당(임펄스 응답·잡음) | Zenodo 약 7.6 GB, 차량 3~4대(출처 불일치) | 승용차 실내, 8마이크 원형 어레이+분산 마이크, 속도·창문 조건별 주행 잡음, 16kHz | 자율주행·차량 음성 비서 데이터 합성 | 데이터 미확인(API 코드 MIT) | 공개 (Zenodo) | arXiv 2025 | [상세](datasets/CAVEMOVE.md) |
| CHiME-7/8 DASR | 영어 | 기존 코퍼스 3~4개 통합(CHiME-6·DiPCo·Mixer 6 + CHiME-8은 NOTSOFAR-1), 총 시간 미확인 | 시나리오마다 장치 수·배열 구조 상이, 배열 무관 단일 시스템 평가 | 다양한 실내 환경·기기 배치로의 원거리 다화자 인식 일반화 | 구성 코퍼스별(CC BY 4.0~LDC 유료) | 혼합 (chime-utils 자동 다운로드 + Mixer 6은 LDC) | CHiME 2023/2024 Workshop | [상세](datasets/CHiME-7-8-DASR.md) |
| Mixer 6 Speech | 영어 | 화자 594명, LDC2013S03 약 15,863시간(다채널 합산), CHiME-8 전사 서브셋 음성 약 80시간 | LDC 녹음실 인터뷰·낭독·통화, 13개 마이크 동시 녹음 | 마이크 위치·종류 변화에 따른 원거리 인식 | LDC 회원 전용(서브셋 LDC2025S07은 비회원 계약) | LDC | CHiME-7/8 DASR | [상세](datasets/Mixer-6.md) |
| CHiME-9 ECHI | 영어 | 49세션·196화자(세션당 30분+), train 18시간/dev 약 6시간/eval 약 5.4시간 | 카페테리아 잡음 4인 대화, Aria 안경 7채널+보청기 4채널, 머리 추적·근접 기준 신호 | 착용형·로봇의 저지연 대상 화자 추출 전처리 | DUA 서명 후 학술·벤치마크 용도 | 신청 (HF gated) | CHiME-9 (arXiv 2609.26306) | [상세](datasets/CHiME-9-ECHI.md) |
| Aria Everyday Activities | 영어 추정 | 녹화 143개, 7.5시간+, 실내 5곳 | Aria 1인칭 7채널 오디오+RGB/SLAM·시선·3D 궤적, ASR 전사 | 공간 인식 체화 에이전트 음성(누가 어디서 말했나) | Meta AEA 라이선스(재배포 금지, 상업 별도 문의) | 공개 (동의 후 다운로드) | arXiv 2402.13349 | [상세](datasets/Aria-Everyday-Activities.md) |
| AVICAR | 영어 | 화자 100명(86명 표기 불일치), 약 59,000 발화 | 주행 차량, 선바이저 8마이크 어레이+카메라 4대, 주행 조건 5종 | 차량 내 다채널 시청각 ASR | 미확인 | 요청 (추정) | Interspeech 2004 | [상세](datasets/AVICAR.md) |
| CHiME-9 MCoRec | 영어 | 150세션(train 5.6/dev 2.5/eval 6.9시간), 세션당 최대 8화자·4개 동시 대화 | 방 중앙 360° 카메라 영상+내장 마이크 1채널, 겹침 최대 100%, 학습셋만 라펠 근접 음성 | 로봇의 시청각 ASR과 대화 그룹(누가 누구와) 파악 | CHiME 연구 목적(상업은 저자 문의, 원문 미확인) | 신청 (HF gated) | CHiME-9 (arXiv 2510.23276) | [상세](datasets/CHiME-9-MCoRec.md) |
| Ego4D AVD / Talking-to-Me | 영어 위주(구성 미확인) | AVD 주석 약 50시간(5분 클립 572개), 클립당 화자 4.71명 | 1인칭 착용 카메라 일상 대화, 위치·능동 화자·분할·전사 4과제 + 청자 판단(TTM) | 로봇 1인칭 화자 분할·전사, "나에게 하는 말인가" 판단 | Ego4D 라이선스(비상업 여부 자료 상충, 미확인) | 신청 (라이선스 동의 후 CLI) | CVPR 2022 | [상세](datasets/Ego4D-AVD.md) |
| Ego-Exo4D (오디오·음성 자원) | 영어 위주(구성 미확인) | V2 테이크 5,035개·영상 1,286시간(1인칭 221시간), take_audio 약 1,057 GB, 전문가 해설 녹음 117,812개 | 숙련 활동(요리·수리·스포츠) 중 Aria 7채널 1인칭 음성, Narrate & Act 자기 설명, 전문가 음성 해설, Whisper 자동 전사 | 작업 잡음 속 음성 지시와 3D 손·몸 동작 정렬, 음성 피드백 학습 | Ego-Exo4D 라이선스(무료, 상업 범위 원문 미확인) | 신청 (lab22.ai 동의 후 CLI) | CVPR 2024 | [상세](datasets/Ego-Exo4D-Audio.md) |
| NatSGLD | 영어 | 명령 1,143개·참가자 18명, 활동 11종 | WoZ 시뮬레이션 로봇(Baxter) 주방 과제, 자연 음성+제스처, 44kHz 오디오 포함 영상, LTL 정답·시연 궤적 | 음성+제스처 로봇 명령의 형식적 과제 해석(LTL) | MIT | 공개 (GitHub+프로젝트 사이트) | ACM/IEEE HRI 2025 | [상세](datasets/NatSGLD.md) |
| NatSGD | 영어 | 명령 1,143개·참가자 18명(NatSGLD와 동일 명령) | WoZ 시뮬레이션 주방 로봇, 자연 음성+제스처, 전문가 시연 궤적 | 음성+제스처 조건 모방학습, 명령→LTL(Comm2LTL) | 코드 MIT, 데이터 미확인 | 공개 (프로젝트 사이트) | arXiv 2024 | [상세](datasets/NatSGD.md) |
| AISHELL-5 (비영어 보조) | 중국어 | 100시간+ (train 94.75h/568세션, dev·eval1·eval2 각 약 3.3~3.6h) + 차량 잡음 40시간 | 전기차 실주행 60+ 조건(속도·창문·에어컨·음악), 원거리 4채널+근접 헤드셋+AEC 참조 2채널 | 차량 음성 비서의 겹침 발화 분할·인식, AEC·분리 프런트엔드 | CC BY-SA 4.0 (코드 Apache 2.0) | 공개 (OpenSLR 159) | Interspeech 2025 | [상세](datasets/AISHELL-5.md) |
| SynTTS-Commands | 영어+중국어 | 384,621개·111.33시간(영어 23클래스 183,076개·46.5시간) | CosyVoice 2 TTS 합성, VoxCeleb·Free ST 화자 음색 복제, 미디어 제어·웨이크워드 명령 | 엣지·차량·로봇 KWS의 합성 사전학습+소량 실녹음 적응 | 코드 MIT, 데이터 미확인 | 공개 (Hugging Face) | arXiv 2025 | [상세](datasets/SynTTS-Commands.md) |
| Hey Snips | 영어 | 웨이크워드 약 11K + 음성 약 86.5K(약 96시간), 2.2K+ 화자 | 크라우드소싱 근접 녹음, 음성 샘플도 같은 화자·기기에서 수집(원거리 아님) | 스마트 기기·로봇 상시 청취 웨이크워드, FRR @ 0.5 FA/h 평가 | 비상업 연구 전용, 수정본 재배포 금지 | 신청 (Google Form) | IEEE ICASSP 2019 | [상세](datasets/Hey-Snips.md) |
| LOCATA | 영어 (VCTK 문장) | 6개 과제 개발·평가 셋, 총 시간 미확인 | 음향실, NAO 로봇 머리 12ch·Eigenmike 32ch·DICIT 평면·바이노럴 보청기 동시 녹음, 이동 화자·이동 어레이, OptiTrack 정답 궤적 | 로봇 머리 화자 위치 추정·추적, 빔포밍 조향(원거리 ASR 앞단) | Open Data Commons(세부 종류 미확인) | 공개 (Zenodo) | IEEE/ACM TASLP 2020, IEEE SAM 2018 | [상세](datasets/LOCATA.md) |
| DREGON | 영어 (TIMIT 음성 재생) | 총 시간 미확인 (정지·ego-noise 단독·비행 중 음원 녹음) | MikroKopter 쿼드로터 정육면체 8ch 어레이 44.1 kHz, 실내(RT<150 ms), Vicon 정답+로터 속도+IMU | 드론·로봇 ego-noise 하 음원 위치 추정, 로봇 상태 조건화 잡음 제거 | 학술·교육 무료(라이선스명 미확인) | 공개 (dregon.inria.fr) | IEEE/RSJ IROS 2018, IEEE SP Cup 2019 | [상세](datasets/DREGON.md) |
| DroneAudioSet | 음성 포함(HV 범주, 언어 비율 미확인) | 23.5시간 (42.6 GB), 216개 설정 | 프레임 고정 드론 2종 실제 회전+스피커 음원 동시 녹음, 방 3개, 위/아래 8ch 어레이+단일 마이크, SNR 약 -57~-3 dB | 드론·로봇 ego-noise 하 사람 존재 감지(음성/비음성/비인간), 잡음 억제·마이크 배치 비교 | MIT(HF, 검색 결과 기준) | 공개 (Hugging Face) | NeurIPS 2025 D&B | [상세](datasets/DroneAudioSet.md) |
| SPCUP19 (IEEE SP Cup 2019) | 영어 음성 + 백색잡음 | 정지 300개(약 2초)·비행 36개(4초), 8ch | DREGON 장비(쿼드로터 정육면체 8ch, 44.1 kHz), 고정 스피커·이동 드론 | 로터 잡음 하 음성 방향 추정 표준 과제 | 학술·교육 무료 추정(미확인) | 공개 (dregon.inria.fr, Kaggle 미러) | IEEE SPM 2019 | [상세](datasets/SPCup19-Drone-SSL.md) |
| AVQ (Audio-Visual Quadcopter) | 영어 | 시퀀스 12개, 약 50분 (2차 자료) | 실외, 3DR IRIS 쿼드콥터 원형 8ch(44.1 kHz)+카메라, 고정/이동 음원, SNR −15 dB 이하 | 드론 시청각 화자 위치 추정·음성 향상 | 미확인 | QMUL 페이지 공개로 소개(DroneAudioSet 논문은 비공개로 서술, 미확인) | IROS 2019 | [상세](datasets/AVQ.md) |
| KWDOA | 영어 | Speech Commands 기반, 약 111 GB | PyroomAcoustics 시뮬레이션, 원형 4ch(57 mm), DOA 정답 | 저가 어레이 로봇의 키워드 검출+화자 방향 추정 | CC BY 4.0 | 공개 (LINDAT) | CAINE 2023 | [상세](datasets/KWDOA.md) |
| Reachy RENS | 음성 없음(모터 잡음) | 미확인 (참여자당 약 60초) | Reachy Mini 대기·동작 모터 잡음, 크라우드소싱 16 kHz | 휴머노이드 ego-noise 증강·억제 학습 | CC BY 4.0 (카드 기준) | 공개 (Hugging Face 개인 계정) | 없음 | [상세](datasets/Reachy-RENS.md) |
| LIBERO-Audio | 미확인 | 8과제, 시연 960 에피소드 | LIBERO 시뮬레이션+소리 단서 | 소리 기반 조작 VLA 평가 | 미확인 | 미확인 | ListenVLA (arXiv 2026) | [상세](datasets/LIBERO-Audio.md) |
| RoboVox | 프랑스어 | 화자 78명, 대화 2,219건(발화 약 11,000개, 평균 3.6초) | 이동 로봇 E4 탑재 마이크 4개+근접 기준, 1/2/3 m, 8채널 | 로봇 탑재 마이크 원거리 화자 인식·열화 분석 | 미확인 | 신청 (공식 사이트 등록, HF gated) | LREC-COLING 2024 | [상세](datasets/RoboVox.md) |
| AAU 원거리 화자 식별(협동 로봇) | 미확인 | 화자 6명, 3시간 이상 | 잡음 실내, 마이크 어레이 | 협동 로봇 명령 권한 제어 | 미확인 | 미확인 (Underline 보조자료) | RO-MAN 2021 | [상세](datasets/BotX-Far-Field-SpeakerID.md) |
| IROS 2021 대화 기반 내비게이션 | 영어 | 미확인 (전사-계획 쌍, 궤적-명령 쌍) | 실내 건물 내비게이션 대화(오디오 포함 여부 미확인) | 음성 대화 → 이동 로봇 계획, ASR 오류 강건 언어 이해 | 미확인 | IEEE DataPort 등록(파일 미업로드 표시, 미확인) | IROS 2021 | [상세](datasets/Dialogue-Driven-Navigation-IROS21.md) |
| SSLR (Idiap) | 영어(AMI 재녹음, 사람 화자분 미확인) | AMI 재녹음 약 25시간+사람 화자+잡음(합계 24시간 이상, 출처 간 불일치) | Pepper 머리 4마이크(cardioid) 48 kHz, ego-noise·겹친 발화, 3D 위치 정답 | 휴머노이드형 로봇 다중 화자 검출·위치 추정 | EULA 비상업 연구 전용 | 신청 (Zenodo Restricted) | ICRA 2018 | [상세](datasets/SSLR.md) |
| Alpha-mini ASC | 중국어 | 키워드 학습 9.4시간(나머지 미확인) | UBTECH 휴머노이드 4마이크, 로봇 에코·기계 잡음, 2~4 m 재녹음 | 휴머노이드 웨이크워드·음원 위치 추정, barge-in | 미확인 | 챌린지 등록(현재 가능 여부 미확인), 베이스라인 GitHub | IEEE SLT 2021 | [상세](datasets/Alpha-mini-ASC.md) |
| MuMMER (Idiap) | 미확인 | 1시간 29분, 33클립(1~4분) | Pepper 다자 HRI(퀴즈·잡담·길 안내), Kinect v2·D435·Pepper 영상, 얼굴·신원 주석, 오디오 포함 여부 출처상 모순 | 로봇 시점 다자 대화 화자 추적·재식별, 응답 대상 판단 | EULA 비상업 연구 전용 | 신청 (Zenodo Restricted) | IEEE RO-MAN 2020 | [상세](datasets/MuMMER.md) |
| Treble10 | 영어 (LibriSpeech 합성) | RIR 3,000개 이상, 방 10곳 | 가구 배치 방 하이브리드 파동·기하 시뮬레이션, mono·HOA8·6ch 기기 RIR + 잔향 음성 | 가정 로봇·스마트 기기 원거리 ASR 증강·잔향 제거 | CC BY-NC-SA 4.0 | 공개 (Hugging Face) | arXiv 2025 (2510.23141) | [상세](datasets/Treble10.md) |
| FFASR | 영어 | 비공개 테스트 15,637 발화·9조건(논문, 블로그 수치와 불일치) | 무향 원천 음성+시뮬레이션 RIR, 근접/원거리 SNR 3단계/이동 화자 | 원거리·이동 화자 ASR 모델 선택(WER·RTFx) | 테스트 비공개, 이용 조건 미확인 | 리더보드 제출 (HF Space) | arXiv 2026 (2609.38897) | [상세](datasets/FFASR.md) |
| CI-AVSR | 광둥어(참고용) | 4,984 샘플·8.3시간, 명령 200종, 화자 30명 (+잡음 증강 10배) | 차량 명령 음성+입술 영상 | 차량 실내 시청각 명령 인식 | 저장소 CC0-1.0(데이터 적용 여부 미확인) | 공개 (Kaggle/GitHub) | LREC 2022 | [상세](datasets/CI-AVSR.md) |
| RIR-Mega-Speech | 영어 (LibriSpeech 합성) | 약 117.5시간·53,230파일, RIR 약 5,000개(카드는 풀 1만 개) | 시뮬레이션 RIR 컨볼루션, 파일별 RT60·DRR·C50 메타데이터, 깨끗한/잔향 짝 | 방 음향 조건별 로봇 ASR 열화 분석·잔향 증강 | 음성 CC BY 4.0, RIR MIT(표기 엇갈림) | 공개 (Hugging Face) | arXiv 2026 (2601.19949) | [상세](datasets/RIR-Mega-Speech.md) |
| Whisper-RIR-Mega | 영어 (LibriSpeech test-clean) | 짝 2,000쌍(테스트 1,600) | 발화당 RIR-Mega RIR 1개, RT60·DRR 구간별 WER | 엣지 ASR 모델 잔향 민감도 빠른 비교 | 미확인(동일 원천 CC BY 4.0 추정) | 공개 (HF + 리더보드 Space) | arXiv 2026 (2603.02252) | [상세](datasets/Whisper-RIR-Mega.md) |
| 로봇 중의적 음성 명령 (Sasu 외) | 영어(미확인) | 중의적 발화 1,540개 | 운율에 따라 의도가 바뀌는 조작 명령, goal/detail 토큰 라벨 | 음성 직접 입력 VLA의 운율 기반 의도 해석 평가 | 미확인 | 미확인 | Interspeech 2025 | [상세](datasets/Prosody-Ambiguous-Robot-Instructions.md) |
| MeDial-Speech | 영어 | 111시간+, 대화 581건 | Pepper WoZ 로봇-환자 + 의사-환자(Teams) 상담, 전사·화자 역할 주석 | 돌봄·의료 서비스 로봇 대화 ASR, 화자 역할 분리 | 비상업 무료(논문 기준) | 공개 (Hugging Face) | arXiv 2026 (2605.26747) | [상세](datasets/MeDial-Speech.md) |
| WheelArm WoZ | 영어(추정) | 파일럿 53회·5명 | 휠체어 장착 Kinova 팔 WoZ, RGB-D·대화 오디오·IMU·자세·관절 동기화 | 대화형 로봇 팔 제어·중의성 되묻기 | 미확인 | 채택 시 공개 예정(현재 미확인) | arXiv 2026 (2601.16870) | [상세](datasets/WheelArm-WoZ.md) |
| VoiceStick | 프랑스어(참고용) | 4,219 발화·29쌍 | 혼합현실 드론 안내자-조종자 자발 음성 명령 | 드론 자발 음성 의도 인식 | 미확인 | 공개 (Zenodo) | CORIA-TALN 2026 | [상세](datasets/VoiceStick.md) |
| ARI 다국어 로봇 명령 (Andriella 외) | 유럽 5개 언어(목록 미확인) | 미확인 | PAL ARI 탑재 마이크, 외장 커버 유/무 두 조건 | 로봇 기구 설계가 ASR·의도 인식에 미치는 영향, 다국어 명령 ASR | 미확인 | 미확인 | ACM/IEEE HRI 2024 | [상세](datasets/ARI-Multilingual-Robot-Instructions.md) |
| ARImulti-mic | 영어 (LibriSpeech test-clean 재생) | 2화자 혼합 잔향 조건별 200개, 약 4.87GB | Bar-Ilan 음향 실험실, ARI 몸통 ReSpeaker 4-mic, RT60 350/600ms, 거리 1m/2m | 휴머노이드 탑재 마이크 화자 분리·VAD sim-to-real 평가 | 미확인 | IEEE DataPort (로그인) | EURASIP JASM 2025 | [상세](datasets/ARImulti-mic.md) |
| PhysiOmniDuplex-Bench | 중국어 중심 (중–영·표준어–광둥어 통역 포함) | 1,507 세션 | 리테일·식음료·접수 공간, 로봇 녹화+배치 녹화+배우 연기+생성 미디어, 원음/잡음 제거본 | 서비스 로봇 다화자 귀속·개입 타이밍·전이중 상호작용 평가 | 코드 Apache-2.0, 데이터 미확인 | 공개 (Hugging Face) | arXiv 2026 | [상세](datasets/PhysiOmniDuplex-Bench.md) |
| WHAMR! | 영어 (WSJ0) | 혼합 20k/5k/3k (약 30/8/5시간) | WHAM! 카페·식당 실녹음 잡음 + pyroomacoustics 합성 잔향, 2화자 | 로봇 ASR 앞단 분리·잔향 제거 시뮬레이션 기준 | 잡음 CC BY-NC 4.0, 음성 LDC | 스크립트 공개 + LDC(WSJ0) | ICASSP 2020 | [상세](datasets/WHAMR.md) |
| LibriMix | 영어 (LibriSpeech) | Libri2Mix 212/58/11/11시간(train-360/100/dev/test) | LibriSpeech 2·3화자 혼합 + WHAM! 실녹음 잡음, 잔향 없음 | 무료 분리·잡음 제거 앞단 학습 | 스크립트 MIT, 잡음 CC BY-NC 4.0 | 공개 (스크립트로 생성) | arXiv 2020 | [상세](datasets/LibriMix.md) |
| SMS-WSJ | 영어 (WSJ0·WSJ1) | 2화자 혼합 33,561/982/1,332개 | 6채널 시뮬레이션 잔향 T60 200~500ms + 백색 잡음, 8kHz | 마이크 배열 기기의 분리+ASR 결합 기준 | 코드 MIT, 음성 LDC | 스크립트 공개 + LDC | arXiv 2019 | [상세](datasets/SMS-WSJ.md) |
| BUT ReverbDB | 영어 (LibriSpeech·HUB5·NIST SRE 재녹음) | 실제 방 8곳 × 마이크 31개 (RIR 개수 미확인) | 실측 RIR + 배경 잡음 + 재녹음 음성 | 배치 현장 실측 RIR 증강·원거리 평가 | CC BY 4.0(JSTSP)/Apache 2.0(arXiv v1) 엇갈림, LDC 원천분 LDC 필요 | 공개 + 일부 LDC 조건 | IEEE JSTSP 2019 | [상세](datasets/BUT-ReverbDB.md) |
| Libri-adhoc40 | 영어 (LibriSpeech) | 채널당 110시간 × 41채널 (학습 100 / dev 5 / test 5시간) | 사무실 T60 약 0.9초, 동기화 분산 마이크 40개 + 무향실 정답 | 다기기 분산 원거리 ASR·채널 선택 | GPL-3.0 (GitHub) | 공개 (dev·test, 학습셋 공개 여부 미확인) | arXiv 2021 / IEEE 2021 | [상세](datasets/Libri-adhoc40.md) |
| JIBO Kids Corpus | 영어 (4~7세 아동) | 아동 110명, 21시간 | 교실에서 소셜 로봇 JIBO와 과제 수행, 2년 종단 | 아동 대상 소셜 로봇 ASR | CC BY 4.0 (검색 요약 기준) | 공개 (URL 미확인) | JASA Express Letters 2024 | [상세](datasets/JIBO-Kids.md) |
| OCSC (Ohio Child Speech Corpus) | 영어 (4~9세 아동) | 아동 303명, 7개 과제 (총 시간 미확인) | 과학관 내 연구실, 약 60% 세션에 소셜 로봇 Jibo 참여 | 로봇 유무에 따른 아동 발화 비교·소셜 로봇 아동 ASR | TalkBank 무료 이용·인용 의무 (CC 표기 미확인) | 공개 (TalkBank-CHILDES) | Speech Communication 2025 | [상세](datasets/OCSC.md) |
| MyST (My Science Tutor) | 영어 (3~5학년 아동) | 약 470시간·1,371명 (LDC 기준, 출처별 393~499시간) | 가상 과학 튜터와 음성 대화, 공식 분할 제공 | 아동 ASR 사전 적응용 대규모 대화 데이터 | 비상업 연구 무료(CC 종류 미확인), 상업 별도 | LDC (LDC2021S05) | LREC-COLING 2024, WOCCI 2025 | [상세](datasets/MyST.md) |
| CSLU Kids' Speech v1.1 (OGI Kids) | 영어 (유치원~10학년) | 약 1,100명, 화자당 8~10분 (총 시간 미확인) | 학교 녹음, 낭독+자발 발화, 16 kHz | 연령별 아동 ASR·명령어형 발화 평가 | LDC CSLU Agreement (비용 미확인) | LDC (LDC2007S18) | ICSLP 2000, WOCCI 2025 | [상세](datasets/CSLU-Kids.md) |
| CMU Kids Corpus | 영어 (6~11세 아동) | 76명·5,180발화 (총 시간 미확인) | 읽기 지도용 문장 낭독, 읽기 오류 포함 | 저연령 아동 낭독형 상호작용 평가 | LDC CMU Kids Agreement(연구·개발 한정) | LDC (LDC97S63) | lhotse 레시피 | [상세](datasets/CMU-Kids.md) |
| MATCH Corpus | 영어 (고령자·청년 성인) | 50명·447대화 (배포판 46명, 오디오 8.4 GB, 총 시간 미확인) | 9종 음성 대화 시스템과의 예약 대화, 대화 행위·인지 검사 주석 | 고령 사용자 대화 행동·ASR 적응 평가(돌봄 로봇) | MATCH 라이선스(CC BY-NC-SA 2.5 유사, 비상업) | 공개 (에든버러 대학) | Language Resources and Evaluation 2010 | [상세](datasets/MATCH-Corpus.md) |
| DementiaBank Pitt | 영어 (고령자, 알츠하이머·대조군) | ASR용 약 33시간·292명 (2차 자료 기준) | 임상 면담, 그림 묘사 등 4개 과제 | 고령자 자발 발화 ASR + 인지 상태 모니터링 | 컨소시엄 회원 전용, 연구 목적 (상업 미확인) | 신청 (TalkBank) | Interspeech 2022, arXiv 2407.13782 | [상세](datasets/DementiaBank-Pitt.md) |
| ADReSS 2020 | 영어 (고령자, AD·정상 균형) | 156명 (학습 108·테스트 48, 2차 자료 기준), 총 시간 미확인 | Pitt 부분집합, Cookie Theft 그림 묘사, 전처리·전사 제공 | 고령자 발화 ASR + 인지 선별 표준 벤치마크 | DementiaBank 회원 전용, 연구 목적 (상업 미확인) | 신청 (TalkBank) | Interspeech 2020 (arXiv 2004.06833) | [상세](datasets/ADReSS-2020.md) |
| ADReSSo 2021 | 영어 (고령자) | 진단 학습 166·테스트 71명 (2차 자료), 진행 과제 규모 미확인 | 오디오만 제공(전사 없음), 그림 묘사·유창성 과제 | ASR→인지 판단 연쇄 평가(돌봄 로봇 구조와 동일) | DementiaBank 회원 전용, 연구 목적 (상업 미확인) | 신청 (TalkBank) | Interspeech 2021 (arXiv 2104.09356) | [상세](datasets/ADReSSo-2021.md) |
| DementiaBank VAS | 영어 (65세 이상 고령자, 정상·MCI·치매) | 40명·명령 1,685개(Liang 2022), 후속 연구 83~90명 — 배포판 규모 미확인 | Amazon Alexa 음성 명령(낭독·생성), 인지 평가 동반 | 돌봄 로봇·스마트 스피커 명령 인식의 고령자·인지장애 조건 | DementiaBank "protected" 오디오, 연구 목적 (추가 승인·상업 조건 미확인) | 신청 (TalkBank) | CSL 2022, ICASSP 2023, CHI 2026 | [상세](datasets/DementiaBank-VAS.md) |
| VOTE400 (비영어 보조) | 한국어 (고령자) | 약 400시간 (대화 300·낭독 100), 화자 수 미확인 | 돌봄 로봇용 고령자 대화·낭독, 연령 기준 65/75세 이상 보고 엇갈림 | 돌봄 로봇 고령자 ASR 미세조정 | 비상업 연구 공개(논문 기준, 라이선스 명칭·현 배포 상태 미확인) | 공개 페이지 안내(절차 미확인) | arXiv 2021 / IROS 게재본 | [상세](datasets/VOTE400.md) |
| SeniorTalk (비영어 보조) | 중국어 (75세 이상 초고령자) | 약 55.53시간, 대화 101건·202명 | 자연 대화, 성별·지역·연령 균형, 화자·전사·타임스탬프 주석 | 돌봄 로봇 초고령 사용자 ASR·화자 분리 | CC BY-NC-SA 4.0 (공식 README) | 신청 (이메일 → Hugging Face) | NeurIPS 2025 D&B (arXiv 2503.16578) | [상세](datasets/SeniorTalk.md) |
| UnclearInstruct | 영어(추정) | 520개 자극 (2차 자료) | VirtualHome 영상 + 사람 음성 지시 + 잡음 | 불명확한 음성 지시의 의도 복원 | 미확인 | 미확인 | arXiv 2024 (2409.10849) | [상세](datasets/UnclearInstruct.md) |
| WildASR | 영·중·일·한 | 미확인 | 실제 음성, 환경·화자·언어 3축 진단 | 배치 전 ASR 강건성·환각 점검 | Apache 2.0(원천별 조건 확인 필요) | 공개 (Hugging Face) | arXiv 2026 (2603.25727) | [상세](datasets/WildASR.md) |
| HI-MIA (비영어 중심 보조) | 중국어·영어 호출어 | 340명 (공개판 화자 수 출처별 상이) | 근접 + 16채널 원형 어레이 1/3/5 m | 원거리 호출어·화자 확인 | Apache 2.0 | 공개 (OpenSLR 85) | ICASSP 2020 | [상세](datasets/HI-MIA.md) |
| HRI 잡음 음성 (Noisy LibriSpeech) | 영어 | 100시간, 약 4.1 GB | LibriSpeech + 사무실·교통·군중 잡음 합성 | 로봇 ASR 앞단 음성 강화 학습 | 연구 자유 이용(라이선스명 미확인) | 공개 (Zenodo) | HRI 2025 | [상세](datasets/Noisy-LibriSpeech-HRI.md) |
| HARD-HAT (음성 부분집합) | 미확인 | 재생 3명×명령 5개 + 실발화 (NLU.zip 24.1 MB) | 건설 로봇, 야외 소음, 거리별 | 음성 명령→ASR→NLU 실패 분석 | 미확인 | 공개 (Zenodo) | Frontiers Robotics and AI 2026 | [상세](datasets/HARD-HAT-Construction-Robot.md) |
| MSC (비영어 보조) | 카자흐어·타타르어·러시아어 | 8,795발화·35단어 | 1초 단어, Telegram 봇 | 다국어 로봇 이동 명령 KWS | 저장소 MIT, 데이터 표기 미확인 | 공개 | ICCAR 2025 | [상세](datasets/MSC-Kazakh-Tatar-Russian.md) |
| Vernissage | 미확인 | 13세션 (NAO + 2명) | 미술 안내 다자 대화, 근접 마이크·모션 캡처, 수신자 주석 | 로봇 시점 수신자 판별 | 미확인 | 공개 안내(현재 접속 미확인) | HRI 2013, IJCNN 2023 | [상세](datasets/Vernissage.md) |
| Intelligent Wakeup | 영어 | 시나리오 1,001개 (시험 6.72시간) | 전부 합성, 다화자 대화 | 호출어 없는 기기 지향 발화 검출 | CC BY-NC 4.0 | 공개 (Hugging Face) | arXiv 2026 (2609.27037) | [상세](datasets/Intelligent-Wakeup.md) |
| VACC (비영어 보조) | 독일어 | 27명 | Echo Dot 대화 + 사람 간 대화 | 기기·사람 대상 말투 차이 | 미확인 | 미확인(문의) | SIGDIAL 2019 | [상세](datasets/VACC.md) |
| TurnBench | 영어 | 평가 30시간·154대화(dev 약 7.3시간), 학습 104시간 | 2인 대화 채널 분리, 3중 주석 | 발화 종료·끼어들기 검출 평가 | CC BY-NC 4.0+추가 제한(표기 불일치, 원문 확인 필요) | 조건 동의 (HF) | arXiv 2026 | [상세](datasets/TurnBench.md) |
| OpenETD | 영어 추정(미확인) | 300시간 이상·12만 샘플 이상 | 합성+웹 수집 실음성 | 온디바이스 발화 종료 검출 | 미확인 | 미확인 | ACL 2026 | [상세](datasets/OpenETD.md) |
| SID-Bench | 영어·중국어 | 3,700개(영 1,600·중 1,600·무음·잡음 500) | 실제 대화 끼어들기·맞장구, 무음·잡음 부정 예 | 로봇 발화 중 끼어들기 판별 | 미확인 | 공개 (HF, GitHub) | arXiv 2026 | [상세](datasets/SID-Bench.md) |
| otoSpeech | 영어 | 원본 280시간, 정제 141시간 | 자발적 2인 전이중 대화 | 차례 교환 모델 사전학습 | CC BY 4.0(2차 확인) | 공개 (HF) | TurnBench | [상세](datasets/otoSpeech.md) |
| RoboHEARD | 중국어 | 62.75시간 (314 세션) | 이동 로봇 탑재 6마이크·카메라 6대 | 로봇 시점 다화자 시청각 ASR, ego-noise | CC BY-NC-SA 4.0 | 챌린지 등록자(마감), 이후 공개 미확인 | ICASSP 2027 위성 챌린지 | [상세](datasets/RoboHEARD.md) |
| HuRIC 2.1 | 영어·이탈리아어 | 영어 656문장 | 가정 내 로봇 명령 | grounded 명령 해석 | Apache 2.0 | 주석 공개, 음성은 요청 | LREC 2014 | [상세](datasets/HuRIC.md) |
| LibriWASN | 영어 | 기기 9대, 29채널 | 비동기 분산 마이크 | 다기기 협력 인식 | 미확인 | 공개 (Zenodo) | arXiv 2023 | [상세](datasets/LibriWASN.md) |
| AVCC | 영어 | 31시간, 29대화 | 2~3인 자유 대화, 카메라 1대·모노 | 다자 차례·다음 화자 예측 | 주석 CC BY-NC 4.0, 영상 비상업 연구용 | 신청 (HF) | MuVAP (Interspeech 2026) | [상세](datasets/AVCC.md) |
| NoXi / NoXi+J | 영어 외 7개 + 일본어·중국어 | NoXi 25시간 이상 | 화면 매개 2인 대화, 음성·영상·Kinect | 로봇용 멀티모달 차례 예측 학습 | 미확인 | 웹 인터페이스 / 저자 요청 | ICMI 2017, ICMI 2024 | [상세](datasets/NoXi.md) |
| TEIDAN | 일본어·영어 | 30~69세션(출처별 상이) | 3인 대면 대화, 개별+어레이 음성·영상 | 다자 대화 로봇의 차례·수신자 판별 | 미확인 | 공개 배포 미확인 | Interspeech 2025 | [상세](datasets/TEIDAN.md) |
| RealMAN | 중국어 | 음성 83.7시간(이동 35.4) + 잡음 144.5시간 | 32채널 실녹음, 위치 주석 | 이동 화자 다채널 향상·위치 추정 | CC BY 4.0 | 공개 (HF) | NeurIPS 2024 D&B | [상세](datasets/RealMAN.md) |
| AEC Challenge | 영어 추정(미확인) | 실녹음 50,000개 이상·기기 10,000종 이상, 합성 10,000예 | 재생 신호+마이크 쌍, 동시 발화·기기 이동 | 로봇이 말하는 중 끼어들기 인식용 에코 제거 | 원천별 상이, 실녹음 라이선스 미확인 (코드 MIT) | 공개 (GitHub LFS) | ICASSP 2021~2023, IEEE OJSP 2024 | [상세](datasets/AEC-Challenge.md) |
| IHBench | 영어 추정(미확인) | 업무 영역 10개, 끼어들기 6종 | 업무 대화 중간에 끼어들기 삽입 | 중단 뒤 작업 복구 평가 | CC BY 4.0(2차 확인), 코드 Apache 2.0 | 공개 (HF) | AAAI 2027 | [상세](datasets/IHBench.md) |
| InteractSpeech | 영어 | 150시간 | 합성+실제 대화, 끼어들기·맞장구 주석 | 끼어들기/맞장구 구분 학습 | 미확인 | 미확인 | Findings of EMNLP 2025 | [상세](datasets/InteractSpeech.md) |
| trajectoRIR | 음성 포함(언어 미확인) | RIR 8,648개, 이동 녹음 108개·3.4시간 | 레일 로봇 카트 이동 녹음, 3속도, ego-noise | 이동 로봇의 시변 잔향·다채널 전단 검증 | 데이터 미확인 (논문 CC BY 4.0) | 공개 (Zenodo) | EURASIP JASMP 2026 | [상세](datasets/trajectoRIR.md) |
| DuplexWorld-Omni | 미확인 | 과제 360개, 환경 5종 | 스마트홈·보행·차량 등 시뮬레이션, 실시간 시청각 | 듣고 말하며 행동하는 폐루프 평가 | 코드 MIT(자산별 상이), 녹음 데이터 미확인 | 공개 (GitHub, HF) | arXiv 2026 | [상세](datasets/DuplexWorld-Omni.md) |
| InteractionBench | 미확인 | 221문항(2차 자료) | 합성 사용자 음성, 실시간 입력 | 로봇 음성 엔진의 응답 시점 점검 | BSL 1.1 (비상업 학술 연구 가능) | 공개 (GitHub) | arXiv 2026 | [상세](datasets/InteractionBench.md) |
| CU-Move | 영어(미국) | 1,000명 이상(논문 기술), 배포본 미확인 | 실주행 차량, 8채널 44 kHz, 잡음 조건 14종 | 차량 경로 안내 음성 대화 | 라이선스 구매 방식, 현재 조건 미확인 | 문의 (UT Dallas) | Eurospeech 2001 | [상세](datasets/CU-Move.md) |
| Australian English In-Car | 영어(호주) | 50명, 주행 조건 7종 | 실차 8마이크, 운전자 음성 | 주행 조건별 명령 인식 | 미확인 | 미확인 | ICASSP 2009 | [상세](datasets/Australian-English-In-Car.md) |
| Car-Command | 영어(중국어 억양, 2차 확인) | 명령 42종, 약 8,500개 | 크라우드소싱 짧은 음성 | 차량 제어 명령 분류 | 미확인 | 공개 (Kaggle) | 논문 없음 | [상세](datasets/Car-Command.md) |
| Audio2Tool | 영어 | 약 30,000 질의, 난이도 8단계 | 음성 복제 TTS 합성+잡음, 스마트카·스마트홈·웨어러블 | 음성 명령→기능 호출 정확도 평가 | CC BY-NC 4.0(이전 카드 기준), 코드 MIT | 공개 (Hugging Face) | Interspeech 2026 | [상세](datasets/Audio2Tool.md) |
| Full-Duplex-Bench v3 | 영어(추정) | 녹음 100개, 시나리오 79종, 화자 12명 | 사람 실녹음 48 kHz, 비유창성 5종 | 말 고침·머뭇거림에 따른 오실행 평가 | CC BY-NC 4.0 | 공개 (GitHub, Google Drive) | arXiv 2026 | [상세](datasets/Full-Duplex-Bench-v3.md) |
| Talk2Agent | 미확인(영어 추정) | 31.82시간 | 컴퓨터 조작 과제를 사람이 녹음 | ASR 오류가 과제 실패에 주는 몫 분리 | 미확인 | 미확인 | arXiv 2026 | [상세](datasets/Talk2Agent.md) |
| KITE | 영어(추정) | 평가 2,880쌍(평균 5단어·3.5초), 화자 16명(2차 자료) | 조용한 녹음+MUSAN 실외 잡음 10 dB, 장면 이미지 포함 | 드론 명령 인식, 카메라 문맥 활용 | 미확인 | 공개 안내(현재 상태 미확인) | Interspeech 2019 | [상세](datasets/KITE.md) |
| BIRDS 드론 점검 키워드 | 영어 | 8명 × 키워드 10개 × 약 50회 | 1.5초 구간 Mel-spectrogram 이미지, 녹음 환경 미확인 | 드론 명령과 화자 허가 동시 평가 | 표기 없음(저자 문의 권장) | 공개 (GitHub Releases) | EAAI 2023 | [상세](datasets/BIRDS-Drone-Inspection-Keywords.md) |
| MM-OR | 미확인 | 녹화 17건(각 약 90분)+클립 22건 | 모의 로봇 무릎 수술, 착용 마이크 3개, 전사는 Whisper 자동 | 음성과 수술 로봇 로그·영상 연결 | 데이터 별도 약관(내용 미확인), 코드 Apache-2.0 | 신청 | CVPR 2025 | [상세](datasets/MM-OR.md) |
| PoCaP | 독일어 | 실제 시술 31건, 건당 평균 81.4분 | 중재시술실 음성+X선+시스템 명령 | 음성 제어 의료 장비 | 비공개 | 저자 문의 | TSD 2022 | [상세](datasets/PoCaP.md) |
| SIMIS | 독일어(추정) | 실제 수술 20건, 발화 단위 3,375개 | 위·담낭 수술, 헤드셋+실내 마이크 | 음성 제어 복강경 로봇 | 미확인 | 미확인 | IEEE ICME 2009 | [상세](datasets/SIMIS.md) |
| 백내장 수술 타임아웃 키워드 | 영어(추정) | 미확인 | 수술 용어 녹음+수술실 배경음 | 좌·우 등 안전 관련 키워드 검출 | 미확인 | 공개 (Mendeley Data) | PLoS ONE 2020 | [상세](datasets/Cataract-TimeOut-KWS.md) |
| MedDialog-Audio | 영어 | 대화 10,534개, 파일 147,476개 | TTS 합성+병원 배경음·백색 잡음 | 병원 로봇 ASR 잡음 사전 점검 | CC BY-NC 4.0 | 공개 (Hugging Face) | DSW 2025 | [상세](datasets/MedDialog-Audio.md) |
| Denoising Impact Evaluation | 영어(추정) | 500개 × 20조건 = 10,000개 | 의료 음성+합성 잡음 9종과 잡음 제거본 | 잡음 제거 전처리의 득실 비교 | 미확인(코드 MIT) | 공개 (Hugging Face) | arXiv 2025 | [상세](datasets/Denoising-Impact-Evaluation.md) |

## 논문 요약
| 제목 | 저자 | 학회/연도 | 사용 데이터셋 | 핵심 내용 | 링크 |
|---|---|---|---|---|---|
| CHiME-6 Challenge | Watanabe 외 | arXiv 2020 | CHiME-6 | 비분할 다화자 인식 챌린지 | [요약](papers/2020-CHiME-6-Challenge.md) |
| Continuous Speech Separation: Dataset and Analysis | Chen, Yoshioka 외 | ICASSP 2020 | LibriCSS | 연속 음성 분리 평가 | [요약](papers/2020-LibriCSS-Continuous-Speech-Separation.md) |
| The VOiCES from a Distance Challenge 2019 Evaluation Plan | Nandwana 외 | arXiv 2019 | VOiCES | 원거리 화자·ASR 챌린지 | [요약](papers/2019-VOiCES-Challenge-Evaluation-Plan.md) |
| A summary of the REVERB challenge | Kinoshita 외 | EURASIP JASP 2016 | REVERB | 잔향 SE/ASR 결과 정리 | [요약](papers/2016-REVERB-Challenge-Summary.md) |
| VLAS | Zhao, Ding 외 | ICLR 2025 | CALVIN, SQA, CSI | 음성 직접 입력 VLA | [요약](papers/2025-VLAS.md) |
| DiPCo – Dinner Party Corpus | Amazon | arXiv 2019 | DiPCo | 원거리 대화 코퍼스 | [요약](papers/2019-DiPCo.md) |
| The DIRHA-English corpus | Ravanelli 외 | ASRU 2015 | DIRHA-English | 가정 원거리 인식 | [요약](papers/2015-DIRHA-English.md) |
| Single-Channel Robot Ego-Speech Filtering | Li, Hindriks, Kunneman | arXiv 2024 | 자체(Pepper) | 로봇 자기 발화 제거 | [요약](papers/2024-Pepper-Ego-Speech-Filtering.md) |
| MChRSR | Novoa 외, Becerra Yoma | arXiv 2017 (1801.00061) | MChRSR | 로봇 이동 잡음 ASR | [요약](papers/2017-MChRSR.md) |
| The third CHiME Challenge | Barker 외 | ASRU 2015 | CHiME-3/4 | 태블릿 다채널 잡음 ASR 챌린지 | [요약](papers/2015-CHiME-3-Challenge.md) |
| An analysis of environment, microphone and data simulation mismatches in robust speech recognition | Vincent, Watanabe 외 | CSL 2017 | CHiME-3/4 | 불일치가 강건 ASR에 미치는 영향 분석 | [요약](papers/2017-CHiME-4-Mismatch-Analysis.md) |
| DEMAND database | Thiemann, Ito, Vincent | ICA 2013 | DEMAND | 다양한 환경 다채널 잡음 DB | [요약](papers/2013-DEMAND.md) |
| RoboOmni: Proactive Robot Manipulation in Omni-modal Context | Wang, Fu 외 (Fudan/OpenMOSS) | ICLR 2026 | OmniAction | 음성·환경음·시각 맥락에서 의도 추론 후 확인 질문·행동 | [요약](papers/2025-RoboOmni.md) |
| HEAR (Vision-Sound-Language-Action) | Nie, Deng, Wang 외 | IJRR 2026 (arXiv) | OpenX-Sound, HEAR-Bench | 스트리밍 오디오 메모리로 Blind Execution Interval 해소 | [요약](papers/2026-HEAR.md) |
| From Instruction to Event: Sound-Triggered Mobile Manipulation | Ju, Huang 외 | arXiv 2026 | Habitat-Echo, STMM-1.9K | 소리 이벤트 트리거 이동 조작 | [요약](papers/2026-Sound-Triggered-Mobile-Manipulation.md) |
| SLURP: A Spoken Language Understanding Resource Package | Bastianelli, Vanzo, Swietojanski, Rieser | EMNLP 2020 | SLURP | 홈 로봇 비서 18도메인 SLU 벤치마크, SLU-F1 | [요약](papers/2020-SLURP.md) |
| Speech Model Pre-training for End-to-End SLU | Lugosch, Ravanelli 외 | Interspeech 2019 | Fluent Speech Commands | 음소·단어 사전학습 E2E 의도 인식 | [요약](papers/2019-Fluent-Speech-Commands-E2E-SLU.md) |
| Speech enhancement for noise-robust TTS using deep RNNs | Valentini-Botinhao 외 | Interspeech 2016 | VoiceBank-DEMAND(미확인) | RNN 기반 향상 음성으로 TTS 학습 | [요약](papers/2016-VoiceBank-DEMAND-Valentini.md) |
| STOP: A Dataset for Spoken Task Oriented Semantic Parsing | Tomasello 외 (Meta AI) | IEEE SLT 2022 | STOP | 218시간 계층형 SLU 음성 벤치마크, exact match | [요약](papers/2022-STOP.md) |
| Timers and Such: A Practical Benchmark for SLU with Numbers | Lugosch 외 | NeurIPS 2021 D&B | Timers and Such | 숫자 명령 SLU, Direct E2E가 cascade 대비 우위 | [요약](papers/2021-Timers-and-Such.md) |
| EasyCom: An Augmented Reality Dataset to Support Algorithms for Easy Communication in Noisy Environments | Donley, Tourbabin 외 | arXiv 2021 | EasyCom | AR 안경 1인칭 다채널 대화 데이터, 대상 화자 향상 벤치마크 | [요약](papers/2021-EasyCom.md) |
| SpokenWOZ | Si 외 | NeurIPS 2023 D&B | SpokenWOZ | 249시간 음성 과업 대화, cross-turn·reasoning 슬롯, JGA 25.65% | [요약](papers/2023-SpokenWOZ.md) |
| An Introduction to the Speech Enhancement for Augmented Reality (SPEAR) Challenge | Guiraud, Hafezi, Naylor 외 | IWAENC 2022 | SPEAR, EasyCom | EasyCom 시뮬레이션 확장 IEEE SPS 챌린지, MVDR 베이스라인 | [요약](papers/2022-SPEAR-Challenge.md) |
| The CHiME-8 MMCSG Challenge | Žmolíková 외 | CHiME 2024 Workshop | MMCSG | 스마트 안경 스트리밍 다화자 ASR, WER+지연 평가 | [요약](papers/2024-CHiME-8-MMCSG.md) |
| NOTSOFAR-1 Challenge: New Datasets, Baseline, and Tasks for Distant Meeting Transcription | Vinnikov, Ivry 외 (Microsoft) | Interspeech 2024 | NOTSOFAR-1 | 단일 기기 원거리 회의 화자 귀속 전사, tcpWER SC 46.8/MC 32.4% 베이스라인 | [요약](papers/2024-NOTSOFAR-1-Challenge.md) |
| CAVEMOVE: An Acoustic Database for the Study of Voice-enabled Technologies inside Moving Vehicles | Stefanakis, Symiakakis 외 (FORTH) | arXiv 2025 | CAVEMOVE | 차량 실측 임펄스 응답·주행 잡음 DB와 합성 API | [요약](papers/2025-CAVEMOVE.md) |
| The CHiME-7 DASR Challenge: Distant Meeting Transcription with Multiple Devices in Diverse Scenarios | Cornell 외 | CHiME 2023 Workshop (arXiv 2306.13734) | CHiME-6, DiPCo, Mixer 6 | 배열 무관 원거리 화자 분할+ASR, 베이스라인 main eval macro DA-WER 55.3% | [요약](papers/2023-CHiME-7-DASR-Challenge.md) |
| The CHiME-8 DASR Challenge for Generalizable and Array Agnostic Distant ASR and Diarization | Cornell 외 | CHiME 2024 Workshop (arXiv 2407.16447) | CHiME-6, DiPCo, Mixer 6, NOTSOFAR-1 | 4개 시나리오 tcpWER, 최고 eval macro 19.6%(STCON, 2차 자료) | [요약](papers/2024-CHiME-8-DASR-Challenge.md) |
| CHiME-9 ECHI: A Machine Learning Challenge for Enhancing Conversations to Address Hearing Impairment | Sutherland, Goetze, Barker 외 | arXiv 2026 (CHiME-9) | CHiME-9 ECHI | 보청기·Aria 저지연 대상 화자 추출, 인과적 TF-GridNet 베이스라인, 객관 지표와 청취 평가 괴리 | [요약](papers/2026-CHiME-9-ECHI.md) |
| Aria Everyday Activities Dataset | Lv, Charron, Moulon 외 (Meta) | arXiv 2024 | Aria Everyday Activities | 1인칭 다중 센서+3D 공간 정보+음성 전사 공개 | [요약](papers/2024-Aria-Everyday-Activities.md) |
| AVICAR: Audio-Visual Speech Corpus in a Car Environment | Lee, Hasegawa-Johnson 외 | Interspeech 2004 | AVICAR | 차량 내 8마이크+카메라 4대 시청각 코퍼스 | [요약](papers/2004-AVICAR.md) |
| A Cocktail-Party Benchmark: Multi-Modal dataset and Comparative Evaluation Results | Nguyen 외 (KIT, CMU, Meta AI) | arXiv 2025 (CHiME-9) | CHiME-9 MCoRec | 동시 다중 대화 시청각 전사+대화 클러스터링, 오디오만 WER>100%, 최고 Joint 0.3548 | [요약](papers/2025-MCoRec-Cocktail-Party-Benchmark.md) |
| Ego4D: Around the World in 3,000 Hours of Egocentric Video | Grauman 외 (Meta AI 컨소시엄) | CVPR 2022 | Ego4D AVD / Social | 1인칭 영상 3,670시간·AVD/TTM 벤치마크, 전사 WER 112→56(챌린지) | [요약](papers/2022-Ego4D.md) |
| Ego-Exo4D: Understanding Skilled Human Activity from First- and Third-Person Perspectives | Grauman 외 (Meta FAIR 컨소시엄) | CVPR 2024 | Ego-Exo4D | 1인칭+3인칭 숙련 활동, Aria 7채널 오디오·내레이션·전문가 음성 해설, ASR 벤치마크는 없음 | [요약](papers/2024-Ego-Exo4D.md) |
| NatSGLD: A Dataset with Speech, Gesture, Logic, and Demonstration for Robot Learning in Natural HRI | Shrestha, Zha 외 (UMD) | ACM/IEEE HRI 2025 | NatSGLD | WoZ 자연 음성·제스처 로봇 명령 + LTL 정답 + 시연, MIT 공개 | [요약](papers/2025-NatSGLD.md) |
| NatSGD: A Dataset with Speech, Gestures, and Demonstrations for Robot Learning in Natural HRI | Shrestha 외 (UMD) | arXiv 2024 | NatSGD | 음성+제스처 명령·시연, Comm2LTL Spot Score 음성만 0.434 → 결합 0.588(BART) | [요약](papers/2024-NatSGD.md) |
| AISHELL-5: The First Open-Source In-Car Multi-Channel Multi-Speaker Speech Dataset | Dai, Xie, Bu 외 (NWPU, AISHELL, Li Auto) | Interspeech 2025 | AISHELL-5 | 실차 다채널 다화자 공개, Eval1 CER 최저 16.65%, 분리 프런트엔드가 Eval2 cpCER 약 20포인트 좌우 | [요약](papers/2025-AISHELL-5.md) |
| ICMC-ASR: The ICASSP 2024 In-Car Multi-Channel Automatic Speech Recognition Challenge | Wang, Xie 외 | IEEE ICASSP 2024 GC | ICMC-ASR(=AISHELL-5 추정) | 실차 다화자 챌린지, 베이스라인 cpCER 72.88% → 1위 21.48%(GSS 채널 선택 개선+TS-VAD) | [요약](papers/2024-ICMC-ASR-Challenge.md) |
| SynTTS-Commands: A Public Dataset for On-Device KWS via TTS-Synthesized Multilingual Speech | Gan, Li | arXiv 2025 | SynTTS-Commands, GSC, MobvoiHotwords | TTS 합성 KWS, 실녹음 GSC zero-shot 88.0% → 50-shot 93.0% | [요약](papers/2025-SynTTS-Commands.md) |
| Efficient Keyword Spotting Using Dilated Convolutions and Gating | Coucke 외 (Snips) | IEEE ICASSP 2019 | Hey Snips | WaveNet식 dilated conv+gating 스트리밍 KWS, 0.5 FA/h에서 LSTM 대비 FRR 약 94%(잡음 86%) 감소 | [요약](papers/2019-Hey-Snips-Dilated-Conv-KWS.md) |
| Lend me an Ear: Speech Enhancement Using a Robotic Arm with a Microphone Array | Turcotte, Grondin | arXiv 2026 | 미확인(합성 혼합, -5~10 dB) | 7자유도 팔 16마이크 가변 어레이, 화자 위치→역기구학 재구성→DNN IRM+MVDR | [요약](papers/2026-Lend-me-an-Ear.md) |
| The LOCATA Challenge: Acoustic Source Localization and Tracking | Evers, Löllmann 외 | IEEE/ACM TASLP 2020 | LOCATA | 정지/이동 음원×정지/이동 어레이 6개 과제 실측 위치 추정·추적 벤치마크, MUSIC 베이스라인 | [요약](papers/2020-LOCATA-Challenge.md) |
| ODAS: Open embeddeD Audition System | Grondin, Michaud 외 (Sherbrooke) | Frontiers in Robotics and AI 2022 | 자체 실측 | C 기반 저전력 로봇 청각(SRP-PHAT-HSDA 위치 추정+M3K 추적+분리), Raspberry Pi 실시간, MIT·ROS | [요약](papers/2022-ODAS.md) |
| DREGON: Dataset and Methods for UAV-Embedded Sound Source Localization | Strauss, Mordel, Miguet, Deleforge | IEEE/RSJ IROS 2018 | DREGON | 드론 탑재 8ch 어레이 ego-noise 데이터+GCC-PHAT/MUSIC 베이스라인, 비행 중 음성 위치 추정 난제 | [요약](papers/2018-DREGON.md) |
| Development, Deployment and Applications of Robot Audition Open Source Software HARK | Nakadai, Okuno, Mizumoto | J. Robotics and Mechatronics 2017 (선행 IEEE Humanoids 2008) | 응용 사례 | 로봇 청각 오픈소스 미들웨어(위치 추정·분리·ASR 연동), HARK-Embedded/SaaS | [요약](papers/2017-HARK.md) |
| DroneAudioset: An Audio Dataset for Drone-based Search and Rescue | Gupta, Ramesh 외 (NUS) | NeurIPS 2025 D&B | DroneAudioSet | 드론 잡음+음원 실측 동시 녹음 23.5시간, MVDR/MP-SENet → SSLAM 사람 존재 3범주 분류 베이스라인 | [요약](papers/2025-DroneAudioSet.md) |
| Enhancing drone audition with rotor-conditioned deep models | Gulli, Fontana, Drioli, Salvati, Ferrin | EURASIP JASMP 2025 | DREGON | 로터 속도 시계열로 조건화한 음성 향상, 16개 구성 중 13개 최고, 25% 파라미터 경량 모델도 최고 근접 | [요약](papers/2025-Rotor-Conditioned-Drone-Audition.md) |
| ELLSA: End-to-end Listen, Look, Speak and Act | Wang, Yu 외 (Tsinghua·ByteDance) | ICLR 2026 | LIBERO 계열(미확인), 음성 QA | full-duplex 시각·음성·행동 동시 처리, SA-MoE | [요약](papers/2025-ELLSA.md) |
| Audio-Based Search and Rescue with a Drone: Highlights from the IEEE Signal Processing Cup 2019 | Deleforge, Di Carlo, Strauss, Serizel, Marcenaro | IEEE Signal Processing Magazine 2019 | SPCUP19 (DREGON) | 드론 탑재 8ch 음원 위치 추정 학생 대회, 정지 300·비행 36 녹음, 10° 이내 정확도 | [요약](papers/2019-SP-Cup-2019-Drone-Search-and-Rescue.md) |
| Normalise or condition? Noise-floor front-ends for on-board KWS under UAV rotor ego-noise | Lin, Xue, Zhang, Schofield, Green | arXiv 2026 | Speech Commands v2, DroneAudioSet, ESC-50 | 잡음 바닥 정규화는 스트리밍 오경보 10배, 조건화(NPC-a)는 1 FA/h에서 −10 dB +8포인트, Jetson 3.2 ms/100 ms | [요약](papers/2026-UAV-KWS-Noise-Floor-Front-Ends.md) |
| Real-Validated UAV Audition Under Rotor Ego-Noise for Low-False-Alarm Human Detection | 미확인 | arXiv 2026 | 실제 UAV 녹음(DroneAudioSet 추정) | BEATs 어댑터+로터 조건화(EgoRAP-DA), FPR 5% recall 0.559 vs 0.483(유의성 경계) | [요약](papers/2026-Real-Validated-UAV-Audition-EgoRAP.md) |
| Audio-visual sensing from a quadcopter: dataset and baselines for source localization and sound enhancement | Wang, Sanchez-Matilla, Cavallaro | IROS 2019 | AVQ | 실외 드론 8ch+카메라 시청각 데이터, 음원 위치 추정·향상 기준 결과 | [요약](papers/2019-AVQ-Audio-Visual-Quadcopter.md) |
| DroFiT: A Lightweight Band-fused Frequency Attention Toward Real-time UAV Speech Enhancement | Lee, Jeon, Seo, Kang | arXiv 2025 (ICASSP 2026 투고) | VoiceBank-DEMAND + DJI Flip 잡음 | 주파수 Transformer+TCN 경량 단일 마이크 SE, −5~−25 dB, 연산 약 47%↓(2차 자료) | [요약](papers/2025-DroFiT.md) |
| End-to-End Direction-Aware Keyword Spotting with Spatial Priors in Noisy Environments | Wang, Zhang, Gao, Mou, Xu (Midea) | arXiv 2026 | 시뮬레이션(코퍼스 미확인) | 공간 인코더+DOA 사전 임베딩 다채널 스트리밍 KWS | [요약](papers/2026-Direction-Aware-KWS-Spatial-Priors.md) |
| KWDOA: Adapted Dataset for Detection of the Direction of Arrival of the Keyword | Beneš, Šmídl | CAINE 2023 | KWDOA | Speech Commands 4ch 시뮬레이션, 키워드+방향 동시 과제 제안 | [요약](papers/2023-KWDOA.md) |
| Listen Before Act: Audio-Conditioned Robot Manipulation with ListenVLA | Fan, Xu, Xia 외 | arXiv 2026 | LIBERO-Audio, 실제 로봇 3과제 | GR00T N1.7 기반 오디오 조건화 VLA, 평균 66.25% vs HEAR 33.00% | [요약](papers/2026-ListenVLA.md) |
| End-to-End Multi-Look Keyword Spotting | Yu, Ji, Wu, Su, Yu (Tencent) | Interspeech 2020 | 내부 원거리 잡음 데이터 | 다방향 신경망 향상+KWS 공동 학습, multi-beam 대비 개선 | [요약](papers/2020-Multi-Look-KWS.md) |
| Augmented Latent Features of DNN-Based ASR for Motor-Driven Robots | Lee, Chang | Applied Sciences 2020 (arXiv 2018) | 자체 휴머노이드 녹음(미확인) | 모터 on/off 상태를 bottleneck 잠재 특징으로 ASR에 입력 | [요약](papers/2020-Motor-State-Latent-ASR.md) |
| Late Breaking Results: Audio-Language-Action Models with Direct Speech Conditioning (Speech-π0.5) | Nan 외 7명 | arXiv 2026 | LIBERO (TTS 음성 명령) | 고정 Whisper-large-v3 → 32 토큰으로 π0.5에 음성 직접 입력, ASR 파이프라인 대비 지연 약 1/3 | [요약](papers/2026-Speech-Pi05.md) |
| DOANet | Qayyum, Hassan, Anika 외 | EURASIP JASMP 2020 | SP Cup 2019(DREGON) | raw audio 1D dilated CNN으로 드론 탑재 DOA 추정, 잡음 제거 불필요 | [요약](papers/2020-DOANet.md) |
| Monaural Speech Enhancement on Drone via Adapter Based Transfer Learning | Chen, Bi, Lai, Ma | IWAENC 2024 | 드론 잡음(미확인) | 고정 FRCRN+주파수 bottleneck adapter로 드론 기종 적응 | [요약](papers/2024-Drone-SE-Adapter.md) |
| RoboVox | MohammadAmini 외 | LREC-COLING 2024 | RoboVox | 이동 로봇 탑재 마이크 원거리 화자 인식 벤치마크 | [요약](papers/2024-RoboVox.md) |
| Partially Adaptive Multichannel Joint Reduction of Ego-noise and Environmental Noise | Fang, Wittmer, Twiefel, Wermter, Gerkmann | ICASSP 2023 | 자체(NAO 머리 마이크, TIMIT+DEMAND, 미확인) | VAE-NMF에서 ego-noise 사전은 고정·환경 잡음은 적응 | [요약](papers/2023-Partially-Adaptive-Ego-Noise-Reduction.md) |
| Talk the talk and walk the walk | Ilyevsky, Johansen, Siskind | IROS 2021 | IROS 2021 대화 기반 내비게이션 | 잡음 ASR에 강건한 대화→이동 계획, 실로봇 39회 중 21회 완전 성공 | [요약](papers/2021-Talk-the-Talk-Walk-the-Walk.md) |
| Team HYU ASML ROBOVOX SP Cup 2024 System Description | Choi 외 (한양대) | arXiv 2024 (SP Cup 2024) | RoboVox | ResNet+ECAPA-TDNN, 증강, 리더보드 2위 EER 6.46% | [요약](papers/2024-SPCup2024-HYU-RoboVox.md) |
| RoboVox Far Field Speaker Recognition: Data Augmentation with Pretrained Models | Dip 외 (RUET) | arXiv 2024 | RoboVox | 등록 음성 잡음 증강, EER 13.44→12.79% | [요약](papers/2024-RoboVox-Augmentation-Pretrained.md) |
| Why Talk to People When You Can Talk to Robots? | Humblot-Renaux, Li, Chrysostomou | RO-MAN 2021 | 자체(6명, 3시간+) | 협동 로봇 원거리 화자 식별, CNN vs ResNet-18 신뢰도 | [요약](papers/2021-Far-Field-Speaker-ID-Cobot.md) |
| Self-Supervised Voice Denoising Network for Multi-Scenario HRI | Li, Xu, Zeng, Wang | Biomimetics 2025 | 합성 혼합 잡음 | binaural 2어레이+자기지도 잡음 제거로 VLA 음성 명령 품질 개선 | [요약](papers/2025-Self-Supervised-Voice-Denoising-HRI.md) |
| Deep Neural Networks for Multiple Speaker Detection and Localization | He, Motlicek, Odobez (Idiap) | IEEE ICRA 2018 | SSLR | Pepper 4마이크 GCC 특징 신경망 다중 화자 검출·위치 추정, 공간 스펙트럼 대비 큰 개선(5° 기준) | [요약](papers/2018-DNN-Multi-Speaker-Localization-Pepper.md) |
| IEEE SLT 2021 Alpha-mini Speech Challenge: Open Datasets, Tracks, Rules and Baselines | Fu, Yao, He 외 (UBTECH·NWPU·Idiap) | IEEE SLT 2021 (arXiv 2011.02198) | Alpha-mini ASC | 휴머노이드 KWS·SSL 챌린지, 잡음보다 로봇 자기 발화 에코가 더 큰 난제 | [요약](papers/2021-Alpha-mini-Speech-Challenge.md) |
| Joint Localization and Classification of Multiple Sound Sources Using a Multi-task Neural Network | He, Motlicek, Odobez (Idiap) | Interspeech 2018 | SSLR 계열 Pepper 실녹음 | 방향별 음원 존재+음성/비음성 동시 출력, 순차 파이프라인 대비 분류 0.80/0.68→0.96/0.89 | [요약](papers/2018-Multi-Task-SSL-Speech-Classification-Pepper.md) |
| Adaptation of Multiple Sound Source Localization Neural Networks with Weak Supervision and Domain-Adversarial Training | He, Motlicek, Odobez (Idiap) | IEEE ICASSP 2019 | SSLR | 시뮬레이션→실제 Pepper 적응, 음원 개수 약지도는 유효·DANN은 효과 없음 | [요약](papers/2019-SSL-Adaptation-Weak-Supervision.md) |
| Open-Set Ego-Noise Separation for Legged-Robot Audition via Annotation-Free Adaptation and Pretrained-Model Transfer | Shoda 외 (U. Tokyo) | arXiv 2609.07440 (2026) | 자체(Unitree G1·Go1) | 라벨 없는 ego-noise 채굴 + 범용 분리 모델 전이, 코드·체크포인트 공개 | [요약](papers/2026-Open-Set-Ego-Noise-Separation-Legged-Robot.md) |
| Treble10: A high-quality dataset for far-field speech recognition, dereverberation, and enhancement | Mullins, Götz, Bezzam, Zheng, Nielsen (Treble·HF) | arXiv 2025 | Treble10 | 하이브리드 시뮬레이션 RIR 3,000개+잔향 LibriSpeech, 원거리 ASR·잔향 제거 기준 데이터 | [요약](papers/2025-Treble10.md) |
| FFASR: Benchmarking Far-Field ASR using High-Fidelity Simulated RIRs | 미확인 (Treble·HF) | arXiv 2026 | FFASR | 비공개 테스트·요인 분리 9조건 원거리 ASR 리더보드, 저 SNR WER이 근접의 수 배 | [요약](papers/2026-FFASR.md) |
| CI-AVSR: A Cantonese Audio-Visual Speech Dataset for In-car Command Recognition | Dai 외 (HKUST) | LREC 2022 | CI-AVSR | 차량 명령 시청각 인식, 시각 추가 시 개선·잡음 조건은 여전히 어려움 | [요약](papers/2022-CI-AVSR.md) |
| Vision-Language Models on the Edge for Real-Time Robotic Perception | Ahmad, Hafeez, Zaidi (Leeds) | arXiv 2026 (2601.14921) | 자체 G1 Q&A 200쌍 | G1 4마이크→ASR→엣지 VLM→TTS, 11B 엣지 지연 5%↓·2B 1초 미만 | [요약](papers/2026-VLM-Edge-Unitree-G1.md) |
| RIR-Mega-Speech: A Reverberant Speech Corpus with Comprehensive Acoustic Metadata | Goswami | arXiv 2026 (2601.19949) | RIR-Mega-Speech | Whisper-small WER 5.20→7.70%(상대 48%↑), RT60↑·DRR<0 dB에서 급격히 악화 | [요약](papers/2026-RIR-Mega-Speech.md) |
| Whisper-RIR-Mega: Paired Clean-Reverberant Benchmark | Goswami | arXiv 2026 (2603.02252) | Whisper-RIR-Mega | Whisper 5종 reverb penalty 2.31~15.50%p(v3), 판본 간 수치 불일치 | [요약](papers/2026-Whisper-RIR-Mega.md) |
| Talking to Robots: A Practical Examination of Speech Foundation Models for HRI Applications | Pekarek Rosin, Wermter 외 | ICSR 2025 워크숍 (arXiv 2508.17753) | 공개 8종(Cleft, Pitt 등) | ASR 4종 HRI 난점별 비교, Parakeet-TDT 평균 10~50% 우위, 짧은 발화 환각 | [요약](papers/2025-Talking-to-Robots-Speech-Foundation-Models-HRI.md) |
| Enhancing Speech Instruction Understanding and Disambiguation in Robotics via Speech Prosody | Sasu 외 | Interspeech 2025 | 로봇 중의적 음성 명령 | 운율로 goal/detail 의도 분류 95.79%, LLM 작업 계획 선택 71.96% | [요약](papers/2025-Speech-Prosody-Robot-Instruction-Disambiguation.md) |
| NAVIR: Neuromorphic AVSR for Robust HRI on Edge Hardware | Delimpasis 외 | arXiv 2026 (2609.24391) | GRID, 자체 명령 코퍼스(비공개) | Akida 뉴로모픽 칩 AVSR, GRID 잡음 WER 14.0%/3.3%(음성 단독 22.5%/11.8%), 에너지 13배 이점(추정) | [요약](papers/2026-NAVIR.md) |
| A Dataset of Robot-Patient and Doctor-Patient Medical Dialogues for Spoken Language Processing Tasks | Cuayáhuitl, Jang (Lincoln) | arXiv 2026 (2605.26747) | MeDial-Speech | Pepper WoZ 의료 상담 음성 111시간+, LLM 정확도 71.1~74.7%·과신 경향 | [요약](papers/2026-MeDial-Speech.md) |
| A Multimodal Data Collection Framework for Dialogue-Driven Assistive Robotics to Clarify Ambiguities | Liu, Babaiasl 외 (SLU) | arXiv 2026 (2601.16870) | WheelArm WoZ | 대화로 명령 중의성 해소하는 보조 로봇 팔 WoZ 수집 프레임워크, 조이스틱보다 선호 | [요약](papers/2026-WheelArm-WoZ-Pilot.md) |
| VoiceStick: un corpus de parole spontanée pour le guidage vocal de drones | 미확인 | CORIA-TALN 2026 | VoiceStick | 프랑스어 드론 자발 음성 명령 코퍼스, 후속 E2E 의도 인식 82% | [요약](papers/2026-VoiceStick.md) |
| Human-robot conversation with multiple participants in noisy public spaces | Lala, Inoue, Kawahara 외 (교토대) | arXiv 2026 (2609.00648) | 없음(엑스포 현장 시연) | 어레이 1개로 음성 강화+채널 선택+증분 ASR, ERICA 경청·Teleco 이동 아바타, 2025 오사카 엑스포 | [요약](papers/2026-Multi-Party-HRI-Noisy-Public-Spaces.md) |
| SVA: Towards Speech-Enabled Vision-Language-Action Model | 미확인 | Pattern Recognition 2025 | CALVIN, CALVIN-E | 음성+시각+고유수용 통합 임베딩 VLA, 자유 형식 음성 명령에도 높은 성공률 | [요약](papers/2025-SVA-Speech-Enabled-VLA.md) |
| Dataset and Evaluation of ASR for Multi-lingual Intent Recognition on Social Robots | Andriella, Ros, Ellinson, Gannot, Lemaignan | ACM/IEEE HRI 2024 | ARI 다국어 로봇 명령 | Vosk·Whisper·Google·Riva WER 비교, 커버 유/무, Rasa 의도 인식 | [요약](papers/2024-ARI-Multilingual-ASR-Intent.md) |
| Casting Everything to Online API Services? A Survey of Integrating Localized Speech Recognition Models in Robotic Systems | Li, Li, Schijve, Hu, Barakova | ICSR 2026 (arXiv 2607.11792) | 해당 없음(서베이) | 클라우드 ASR 의존 문제와 로컬·ROS·하이브리드 배치 정리 | [요약](papers/2026-Localized-ASR-Robotics-Survey.md) |
| Single-microphone speaker separation and VAD in noisy and reverberant environments | Opochinsky, Moradi, Gannot | EURASIP JASM 2025 | ARImulti-mic | Sep-TFAnet(VAD) 분리, 휴머노이드 실녹음으로 일반화 평가 | [요약](papers/2025-Sep-TFAnet-ARImulti-mic.md) |
| Multimodal Speech Recognition for Language-Guided Embodied Agents | Chang 외 | Interspeech 2023 | ALFRED 합성 음성 | 시각 맥락으로 가려진 단어 최대 30% 더 복원, 작업 완료율 향상 | [요약](papers/2023-Multimodal-ASR-Embodied-Agents.md) |
| PhysiOmniDuplex-Bench | Kang Feng 외 (AgiBot) | arXiv 2026 | PhysiOmniDuplex-Bench | 상용 실시간 전이중 API 5종을 물리 서비스 환경 세션으로 비교 | [요약](papers/2026-PhysiOmniDuplex-Bench.md) |
| WHAMR!: Noisy and Reverberant Single-Channel Speech Separation | Maciejewski, Wichern, McQuinn, Le Roux | ICASSP 2020 | WHAMR! | 잡음+잔향 2화자 분리 벤치마크, cascade 학습 비교 | [요약](papers/2020-WHAMR.md) |
| LibriMix: An Open-Source Dataset for Generalizable Speech Separation | Cosentino, Pariente, Cornell, Deleforge, Vincent | arXiv 2020 | LibriMix, WHAM! | 무료 분리 데이터셋, 교차 데이터셋 일반화 손실 감소 | [요약](papers/2020-LibriMix.md) |
| SMS-WSJ: Database, performance measures, and baseline recipe | Drude, Heitkaemper, Boeddeker, Haeb-Umbach | arXiv 2019 | SMS-WSJ | 6채널 분리+인식 재현 가능 기준 레시피 | [요약](papers/2019-SMS-WSJ.md) |
| Building and Evaluation of a Real Room Impulse Response Dataset | Szöke, Skácel, Mošner, Paliesek, Černocký | IEEE JSTSP 2019 | BUT ReverbDB | 실측 RIR 소량 ≈ 대량 합성 RIR, 둘을 합치면 최고 | [요약](papers/2019-BUT-ReverbDB.md) |
| Libri-adhoc40: A dataset collected from synchronized ad-hoc microphone arrays | Guan, Zhang 외 | arXiv 2021 / IEEE 2021 | Libri-adhoc40 | 동기화 분산 40채널 실녹음, 10→40채널 WER 상대 46.6% 감소 | [요약](papers/2021-Libri-adhoc40.md) |
| The JIBO Kids Corpus | Shankar, Alwan 외 | JASA Express Letters 2024 | JIBO Kids Corpus | 소셜 로봇-아동 교실 상호작용 종단 음성 공개 | [요약](papers/2024-JIBO-Kids-Corpus.md) |
| The Ohio Child Speech Corpus | Wagner 외 | Speech Communication 2025 | OCSC | 4~9세 303명 공개, 로봇 존재 시 발화량 증가 | [요약](papers/2025-Ohio-Child-Speech-Corpus.md) |
| Child Speech Recognition in Human-Robot Interaction: Problem Solved? | Janssens, Belpaeme 외 | ICSR 2024 (arXiv 2404.17394) | 2017 NAO 아동 녹음 (공개 미확인) | Whisper가 상용 ASR 대비 우수, 문장 정답률 60.3% | [요약](papers/2024-Child-Speech-Recognition-HRI-Problem-Solved.md) |
| My Science Tutor (MyST) – A Large Corpus of Children's Conversational Speech | Pradhan, Cole, Ward | LREC-COLING 2024 | MyST | 가상 튜터 대화 아동 음성 약 400시간 공개 | [요약](papers/2024-MyST-Corpus.md) |
| Benchmarking Training Paradigms, Dataset Composition, and Model Scaling for Child ASR in ESPnet | Ying, Shankar 외 | WOCCI 2025 (arXiv 2508.16576) | MyST, CSLU Kids (OGI) | flat-start가 SSL 성인 편향 완화, 약 1B에서 성능 포화 | [요약](papers/2025-ESPnet-Child-ASR-Benchmark.md) |
| Benchmarking Children's ASR with Supervised and Self-supervised Speech Foundation Models | Fan, Shankar, Alwan | Interspeech 2024 (arXiv 2406.10507) | MyST, CSLU Kids (OGI) | SFM 아동 ASR 벤치마크, 작은 모델은 PEFT보다 전체 미세조정 유리, PIF 손실 | [요약](papers/2024-Benchmarking-Child-ASR-Speech-Foundation-Models.md) |
| Kid-Whisper | Attia, Liu, Ai, Demszky, Espy-Wilson | AIES 2024 (arXiv 2309.07927) | MyST, CSLU Kids | MyST 정제로 Whisper 아동 WER 13.9→9.1%(Small) | [요약](papers/2024-Kid-Whisper.md) |
| ChildVox | Feng 외 | arXiv 2026 (2605.29257) | 아동 데이터셋 17개 | 출생~학령기 아동 음향 벤치마크, SSL·Whisper·LALM 비교 | [요약](papers/2026-ChildVox.md) |
| Conformer Based Elderly Speech Recognition System for Alzheimer's Disease Detection | Wang 외 (CUHK) | Interspeech 2022 (arXiv 2206.13232) | DementiaBank Pitt | NAS·LHUC·2-pass 재점수화, WER 13.6%p 감소, AD 검출 91.7% | [요약](papers/2022-Conformer-Elderly-ASR-AD-Detection.md) |
| Self-supervised ASR Models and Features For Dysarthric and Elderly Speech Recognition | Hu, Liu 외 (CUHK) | arXiv 2024 (2407.13782, 게재지 미확인) | UASpeech, TORGO, DementiaBank Pitt, JCCOCC MoCA | SSL 특징 + 하이브리드 결합, 4과제 WER/CER 10~31% 상대 감소 | [요약](papers/2024-SSL-Dysarthric-Elderly-ASR.md) |
| Alzheimer's Dementia Recognition through Spontaneous Speech: The ADReSS Challenge | Luz, Haider 외 | Interspeech 2020 (arXiv 2004.06833) | ADReSS 2020 | AD 분류·MMSE 회귀 공통 벤치마크, 34팀 참가 | [요약](papers/2020-ADReSS-Challenge.md) |
| Detecting cognitive decline using speech only: The ADReSSo Challenge | Luz, Haider 외 | Interspeech 2021 (arXiv 2104.09356) | ADReSSo 2021 | 오디오만 사용 3과제, 기준선 AD 78.87%·MMSE RMSE 5.28 | [요약](papers/2021-ADReSSo-Challenge.md) |
| Exploring Self-supervised Pre-trained ASR Models For Dysarthric and Elderly Speech Recognition | Hu, Liu, Meng 외 (CUHK) | ICASSP 2023 (arXiv 2302.14564) | UASpeech, DementiaBank Pitt | 도메인 적응 wav2vec2.0 + TDNN/Conformer 결합, UASpeech 22.56%·Pitt 18.17% | [요약](papers/2023-Exploring-SSL-Dysarthric-Elderly-ASR.md) |
| Studying the Performance of Automatic Speech Recognition Systems on Older Adults | Escolano, Barrué, Picas, Alenyà (UPC) | RO-MAN 2024 TSAR 워크숍 | 자체(가정 이동 로봇 시나리오) | 고령자·원거리·단조 억양에서 ASR 성능 저하 | [요약](papers/2024-ASR-Performance-Older-Adults-Assistive-Robot.md) |
| Early Detection of Cognitive Decline Using Voice Assistant Commands | Kurtz, Zhu 외, Liang | ICASSP 2023 | DementiaBank VAS | Alexa 명령으로 치매/MCI/정상 74.7%, 정상 vs MCI 62.8% | [요약](papers/2023-Voice-Assistant-Commands-Cognitive-Decline.md) |
| Challenges in Automatic Speech Recognition for Adults with Cognitive Impairment | Cohn 외 | CHI 2026 (arXiv 2602.23436) | DementiaBank VAS (2차 자료) | 고령자 83명, 치매 집단 ASR 오류 유의 증가, 강도·음질·쉼 비율이 예측 변수 | [요약](papers/2026-ASR-Challenges-Cognitive-Impairment.md) |
| Developing Conversational Speech Systems for Robots to Detect Speech Biomarkers of Cognition in People Living with Dementia | Perumandla, Bennett 외 | arXiv 2025 (2502.10896) | DementiaBank, Indiana 로봇 대화(비공개) | LLM 로봇 대화 + 음성 바이오마커 6종, MMSE와 중간 상관 | [요약](papers/2025-Robot-Speech-Biomarkers-Dementia.md) |
| Evaluating a Multi-Agent Voice-Enabled Smart Speaker for Care Homes: A Safety-Focused Framework | Dehghani 외 (Hull) | arXiv 2026 (2603.23625) | 자체(요양원 음성 전사 330건) | Whisper+RAG 요양원 스피커, 안전 중심 종단 평가 | [요약](papers/2026-Care-Home-Voice-Smart-Speaker-Safety.md) |
| Analyzing Multimodal Features of Spontaneous Voice Assistant Commands for MCI Detection | Lin 외, Liang (UMass Boston) | Interspeech 2024 (arXiv 2411.04158) | VAS 종단 데이터(35명) | 명령 생성 > 낭독, 융합 특징 평균 82%, 의도·오디오 특징이 텍스트보다 민감 | [요약](papers/2024-Spontaneous-VA-Commands-MCI.md) |
| Exploiting Longitudinal Speech Sessions via Voice Assistant Systems for Early Detection of Cognitive Decline | Qi, Shi 외, Liang | IEEE HealthCom 2024 (arXiv 2410.12885) | 자체 VAS 종단(35명·243세션) | 18개월 7세션, 음향 특징 인지 변화 예측 F1 73.7% | [요약](papers/2024-Longitudinal-VAS-Cognitive-Decline.md) |
| Cog-TiPRO | Qi, Zhu 외, Liang | arXiv 2025 (2505.17137) | VAS 종단 + 가정 일상 명령(15명) | LLM 프롬프트 개선 + 시간 모델링, MCI F1 72.67%(v1) | [요약](papers/2025-Cog-TiPRO.md) |
| VOTE400: A Speech Dataset to Study Voice Interface for Elderly-Care | Jang 외 (ETRI, MINDs Lab) | arXiv 2021 / IROS 게재본 | VOTE400 | 한국어 고령자 400시간, 미세조정 ASR이 기존 대비 우수(수치 미확인) | [요약](papers/2021-VOTE400.md) |
| SeniorTalk | Chen, Wang 외, Qin | NeurIPS 2025 D&B | SeniorTalk | 초고령자 대화 코퍼스, 4개 과제 기준선 | [요약](papers/2025-SeniorTalk.md) |
| Situated Understanding of Errors in Older Adults' Interactions with Voice Assistants | Mahmood, Wang, Huang | ACM TACCESS 2026 | 자체(가정 15명·4주) | 고령자 음성 비서 오류·복구 현장 분석 | [요약](papers/2026-Older-Adults-VA-Errors-In-Home.md) |
| Elderly-Contextual Data Augmentation via Speech Synthesis for Elderly ASR | Lee 외 | IEEE SPL 2026 | Common Voice 70+, VOTE400 | LLM 맥락 재작성 + 고령자 TTS 증강 | [요약](papers/2026-Elderly-Contextual-TTS-Augmentation.md) |
| Decoding while Adapting | Deng, Xie, Liu 외 | Interspeech 2026 | DementiaBank Pitt, JCCOCC MoCA | 제로샷 온라인 화자 적응 | [요약](papers/2026-Decoding-While-Adapting-Elderly-ASR.md) |
| SIFToM | Ying, Li 외, Shu | arXiv 2024 (2409.10849) | UnclearInstruct | 마음 이론 추론으로 불명확한 음성 지시 복원, Stretch 실험 | [요약](papers/2024-SIFToM.md) |
| Robustness over Time-Varying Channels in DNN-HMM ASR Based HRI | Novoa 외, Becerra Yoma | Interspeech 2017 | Aurora-4 PR2 재녹음 | 다위치 RIR 학습으로 WER 50% 이상 감소 | [요약](papers/2017-Time-Varying-Channels-ASR-HRI.md) |
| DNN-HMM based ASR for HRI Scenarios | Novoa 외, Becerra Yoma | HRI 2018 | 자체(PR2) | 로봇 환경 기반 학습, 공개 API 대비 WER 26~38% 이상 감소 | [요약](papers/2018-DNN-HMM-ASR-HRI-Scenarios.md) |
| RobustVLA (Multi-Modal Perturbations) | Guo 외 | ICLR 2026 (arXiv 2510.00037) | LIBERO, FR5 실로봇 | 17종 교란 평가·학습, 지시 잡음 포함 | [요약](papers/2025-RobustVLA-Multimodal-Perturbations.md) |
| Back to Basics: Revisiting ASR in the Age of Voice Agents | Tay 외, Smola | arXiv 2026 (2603.25727) | WildASR | ASR 7종 요인별 진단, 환각 보고 | [요약](papers/2026-WildASR.md) |
| HI-MIA | Qin, Bu, Li | ICASSP 2020 | HI-MIA | 원거리 호출어 화자 검증 DB | [요약](papers/2020-HI-MIA.md) |
| MOPSA | Deng 외 | Interspeech 2025 | DementiaBank Pitt, JCCOCC MoCA | 프롬프트 전문가 혼합 실시간 화자 적응, 상대 4.21% WER 감소 | [요약](papers/2025-MOPSA.md) |
| Spoken Command of Large Mobile Robots in Outdoor Environments | Chuangsuwanich, Cyphers, Glass, Teller | IEEE SLT 2010 | 자체 | 무인 지게차 상시 청취·원거리 명령 인식 | [요약](papers/2010-Spoken-Command-Large-Mobile-Robots.md) |
| Seq2Seq With Noise Injection | Tada, Hagiwara, Tanaka, Taniguchi | Frontiers Robotics and AI 2020 | GPSR 명령 | 음소열 잡음 주입으로 ASR 오류에 강한 명령 해석 | [요약](papers/2020-Seq2Seq-Noise-Injection-Robot-Commands.md) |
| A Multi-Task Network for Speaker and Command Recognition | Bini, Percannella, Saggese, Vento | Pattern Recognition Letters 2023 | MIVIA-ISC | 화자+명령 통합망, 크기 47%·시간 48% 감소 | [요약](papers/2023-Multi-Task-Speaker-Command-Industrial.md) |
| Robust Speech Command Recognition in Challenging Industrial Environments | Bini, Carletti, Saggese, Vento | Computer Communications 2024 | MISC, MiPISC | 1.81 MB, Xavier NX 약 41 ms, 정확도 90% 초과 | [요약](papers/2024-Robust-SCR-Industrial.md) |
| Context-Aware Data Augmentation for SCR | De Simone, Greco, Rosa, Saggese, Vento | Scientific Reports 2025 | MIVIA Speech Command | 거리·산업 잡음·합성 음성 증강, 비명령 거부 | [요약](papers/2025-Context-Aware-Augmentation-Industrial-SCR.md) |
| Speaking with Robots in Noisy Environments | Ojha, Gervits, Espy-Wilson | HRI 2025 | HRI 잡음 음성 | StoRM·DeepFilterNet 3 + Whisper, 데이터 공개 | [요약](papers/2025-Speaking-with-Robots-Noisy-Environments.md) |
| Noise-Robust Speech Transcription with Quantized LM Correction | Murgia 외 | ICINCO 2025 | 자체 | Whisper Tiny + Gemma 교정, 산업 소음 | [요약](papers/2025-Noise-Robust-Transcription-SLM-Correction.md) |
| Multilingual SCR for Voice Controlled Robots | Kuzdeuov, Varol | ICCAR 2025 | MSC, Speech Commands | 다국어 Keyword-MLP, Jetson Orin NX 약 0.008초 | [요약](papers/2025-Multilingual-SCR-Robots-ISSAI.md) |
| Multimodal Dataset for Heavy-Duty Construction Robots | Pizzino, Singamaneni, Couceiro, Alami | Frontiers Robotics and AI 2026 | HARD-HAT | 거리 증가 시 음성 명령 인식률 급락 | [요약](papers/2026-HARD-HAT-Construction-Robot-Dataset.md) |
| Learning When to Listen | Shriberg, Stolcke, Hakkani-Tür, Heck | Interspeech 2012 | 미확인 | 어휘+운율 결합 EER 11.1% | [요약](papers/2012-Learning-When-to-Listen.md) |
| Device-directed Utterance Detection | Mallidi 외 | Interspeech 2018 | 자체 | 음향+ASR 디코더 특징 결합 EER 5.2% | [요약](papers/2018-Device-Directed-Utterance-Detection.md) |
| Modality Dropout for Multimodal DDSD | Apple | arXiv 2023 (2310.15261) | 자체 | 운율 융합, 입력 누락에 강건 | [요약](papers/2023-Modality-Dropout-DDSD.md) |
| Multimodal DDSD with LLMs | Wagner 외 | arXiv 2024 (2403.14438) | 자체 | 음향+ASR 결과를 LLM에 결합 | [요약](papers/2024-Multimodal-DDSD-LLM.md) |
| To Whom are You Talking? | Mazzola 외 | IJCNN 2023 | Vernissage | 얼굴·자세로 수신자 추정, iCub 배치 | [요약](papers/2023-Addressee-Estimation-Social-Robots.md) |
| Selective Attention System (SAS) | Kim 외 | arXiv 2026 (2604.08412) | 자체(비공개) | 대화 이력 기반 온디바이스 판별(자체 평가) | [요약](papers/2026-SAS-Device-Addressed-Speech.md) |
| Intelligent Voice Assistant Wakeup | TCL Research Europe | arXiv 2026 (2609.27037) | Intelligent Wakeup | 합성 대화로 맥락 활성화 학습 | [요약](papers/2026-Intelligent-Wakeup-Synthetic-Conversations.md) |
| Voice-Commandable Robotic Forklift | Teller 외 | ICRA 2010 (확장 JFR 2015) | 자체 | 음성+펜 제스처 작업 지시 | [요약](papers/2010-Voice-Commandable-Robotic-Forklift.md) |
| TurnBench | Jiang, Sanabria 외 | arXiv 2026 (2608.25218) | TurnBench, otoSpeech | 차례 교환 14개 시스템 표준 비교 | [요약](papers/2026-TurnBench.md) |
| Speculative End-Turn Detector | Ok, Yoo, Lee | ACL 2026 | OpenETD | 엣지-서버 협력 발화 종료 검출 | [요약](papers/2026-SpeculativeETD.md) |
| Semantic-Aware Interruption Detection | Xia 외 (Alibaba Qwen 공동) | arXiv 2026 (2603.24144) | SID-Bench | 의미 기반 끼어들기 검출과 APT 지표 | [요약](papers/2026-SID-Bench-Interruption-Detection.md) |
| Noise-Robust Turn-Taking for Dialogue Robots | Inoue 외 | IROS 2025 | 자체 | 쇼핑몰 로봇 잡음 강건 VAP 현장 실험 | [요약](papers/2025-Noise-Robust-VAP-Dialogue-Robots.md) |
| General Turn-taking Models for HRI | Skantze, Irfan | HRI 2025 | 자체(Furhat, 39명) | TurnGPT+VAP 로봇 적용 | [요약](papers/2025-General-Turn-Taking-Models-HRI.md) |
| Interruption Handling for Conversational Robots | Cao 외 | RSS 2025 | 자체(21명) | 끼어들기 의도별 LLM 대응 | [요약](papers/2025-Interruption-Handling-Conversational-Robots.md) |
| Gated Multimodal Fusion for Turn-taking | Yang 외 | ICASSP 2022 | 자체(전화 IVR) | 발화 종료·끼어들기 음성-텍스트 융합 | [요약](papers/2022-Gated-Multimodal-Fusion-Turn-Taking.md) |
| ICA-based Barge-in-able Robot Audition | Takeda 외 | ICASSP 2009 | 자체 | 로봇 자기 발화 에코·잔향 동시 제거 | [요약](papers/2009-ICA-Barge-in-Robot-Audition.md) |
| Multimodal VAP for Social Robots | Cano 외 | RO-MAN 2026 | NoXi, NoXi+J, Haru EDR | 음성-영상 차례 예측 | [요약](papers/2026-Multimodal-VAP-Social-Robots.md) |
| RoboHEARD | Xiang 외 | arXiv 2026 | RoboHEARD | 로봇 시점 다화자 ASR, 기준 tcpCER 64.40% | [요약](papers/2026-RoboHEARD.md) |
| MuVAP | Qi, Skantze | Interspeech 2026 | AVCC, Fisher | 모노+카메라 1대 다자 차례 예측 | [요약](papers/2026-MuVAP.md) |
| AVCC: Turn-Taking Prediction with a Human Benchmark | Qi, Skantze | arXiv 2026 (2611.13957) | AVCC | 다음 화자 예측, 사람 정답률 59.8% | [요약](papers/2026-AVCC.md) |
| Guided Speaker Embedding Based Multiparty VAP | Ohnaka, Yoshino | arXiv 2026 (2612.03513) | 미확인 | 얼굴이 안 보일 때 음성 화자 프로필로 보완 | [요약](papers/2026-gMuVAP.md) |
| Triadic Multi-party VAP | Elmers, Inoue 외 | Interspeech 2025 | TEIDAN | 3인 대화로 VAP 확장 | [요약](papers/2025-Triadic-VAP.md) |
| Multimodal VAP for Social Robot Mediation | Cano 외 | arXiv 2026 (2609.28317) | 미확인 | 중재 로봇 탑재 시 출력 형식과 제약 | [요약](papers/2026-VAP-Social-Robot-Mediation.md) |
| ELLSA-Bench | Zhang, Wang 외 | arXiv 2026 (2612.11226) | ELLSA-Bench | 전이중 사람-장면-로봇 폐루프 평가 | [요약](papers/2026-ELLSA-Bench.md) |
| Active Listening (AL-PPO) | Qian 외 | arXiv 2026 (2612.18140) | 미확인 | 잘 들리는 위치로 움직이는 화자 추출 | [요약](papers/2026-Active-Listening-Embodied-TSE.md) |
| RealMAN | Yang, Li 외 | NeurIPS 2024 D&B | RealMAN | 실녹음 다채널 향상·위치 추정 | [요약](papers/2024-RealMAN.md) |
| ICASSP 2023 AEC Challenge | Cutler 외 (Microsoft) | IEEE OJSP 2024 | AEC Challenge | 동시 발화 에코 제거, MOS+단어 정확도 평가 | [요약](papers/2024-AEC-Challenge.md) |
| Near-Real-Time Ego Speech Filtering Pipeline | Li, Kunneman, Hindriks | RO-MAN 2024 | 자체 | 로봇 발화 중 끼어든 사람 음성 추출 | [요약](papers/2024-Ego-Speech-Filtering-Interruption-Pipeline.md) |
| Spectral Oversubtraction? | Li, Hindriks, Kunneman | arXiv 2024 (2409.06274) | 자체(Pepper) | 자기 발화 제거 뒤 손상된 음성 복원 | [요약](papers/2024-Spectral-Oversubtraction-Ego-Speech.md) |
| Neural AEC Optimized Using an ASR | Howard 외 (Google) | ICASSP 2021 | 자체 | ASR 손실·합성 데이터로 에코 제거 학습 | [요약](papers/2021-Neural-AEC-ASR-Loss.md) |
| Conformer-based Joint AEC/SE/SS Frontend | O'Malley 외 (Google) | ASRU 2021 | 자체 | 에코·잡음·경쟁 화자 통합 전단 | [요약](papers/2021-Conformer-Joint-AEC-Frontend.md) |
| Implicit AEC for KWS and DDD | Cornell 외 (Amazon) | IEEE SLT 2022 | Speech Commands v2, Alexa(비공개) | 참조 신호만 넣어 재생 중 명령 검출 | [요약](papers/2022-Implicit-AEC-KWS-DDD.md) |
| IHBench | Salimi 외 (Boson AI) | AAAI 2027 (arXiv 2606.19595) | IHBench | 끼어들기 뒤 업무 복구 평가 | [요약](papers/2026-IHBench.md) |
| Relative Position Cue Speaker Extraction | Eisenberg, Chazan, Gannot | arXiv 2026 (2611.01757) | 미확인 | 왼쪽/오른쪽 같은 상대 위치로 화자 지정 | [요약](papers/2026-Relative-Position-Cue-TSE.md) |
| Context-Aware Preface Generation | Okafuji, Inoue, Ohira | arXiv 2026 (2607.23204) | 쇼핑몰 현장 실험 | 응답 전 짧은 서두로 로봇 지연 완화 | [요약](papers/2026-Context-Aware-Preface-Dialogue-Robot.md) |
| Joint Echo/Reverb/Noise Reduction | Carbajal, Serizel, Vincent, Humbert | IEEE/ACM TASLP 2020 | 자체(스마트 스피커) | 에코·잔향·잡음 다채널 동시 제거 | [요약](papers/2020-Joint-Echo-Reverb-Noise-Reduction.md) |
| Ego-noise Reduction with SCM Learning + MVDR | Lagacé, Ferland, Grondin | IROS 2023 | 자체(Jackal, 16마이크) | 90초 보정으로 이동 로봇 잡음 제거 | [요약](papers/2023-Ego-Noise-SCM-MVDR-Jackal.md) |
| Joint Control of AEC, Beamforming, Postfiltering | Haubner, Kellermann | EUSIPCO 2022 | 미확인 | 신경망 하나로 전단 세 모듈의 적응 제어 | [요약](papers/2022-Joint-Control-AEC-Beamforming-Postfilter.md) |
| Multi-Channel AEC Based on DOA | Zhao, Zhang, Wang | Interspeech 2025 | 미확인 | 음원 방향을 이용한 다채널 에코 제거 | [요약](papers/2025-Multichannel-AEC-DOA.md) |
| iPhonMatchNet | Lee, Cho (NCSOFT) | arXiv 2023 (2309.06096) | 미확인 | 재생 중 사용자 정의 키워드 검출 | [요약](papers/2023-iPhonMatchNet.md) |
| Building for Speech | Addlesee, Papaioannou | Frontiers in Robotics and AI 2025 | 없음 | 음성 상호작용용 로봇 하드웨어 권고 | [요약](papers/2025-Building-for-Speech-Social-Robots.md) |
| Spatial Speech Perception Systems Survey | Shao, Kanoulas | arXiv 2026 (2607.02296) | 해당 없음 | 위치 추정·향상·ASR 통합 서베이 | [요약](papers/2026-Spatial-Speech-Perception-Survey.md) |
| trajectoRIR | Damiano 외 | EURASIP JASMP 2026 | trajectoRIR | 이동 마이크 음향 데이터베이스 | [요약](papers/2026-trajectoRIR.md) |
| DuplexWorld-Omni | 미확인 | arXiv 2026 (2612.14354) | DuplexWorld-Omni | 전이중 시청각 에이전트 실시간 평가 | [요약](papers/2026-DuplexWorld-Omni.md) |
| InteractionBench | He 외 | arXiv 2026 (2611.02430) | InteractionBench | 실시간 음성 시스템 응답 시점·과제 평가 | [요약](papers/2026-InteractionBench.md) |
| CU-Move | Hansen 외 | Eurospeech 2001 | CU-Move | 차량 잡음 분석과 다채널 코퍼스 구축 | [요약](papers/2001-CU-Move.md) |
| Australian English In-Car Corpus | Kleinschmidt 외 | ICASSP 2009 | Australian English In-Car | 운전자 음성 코퍼스와 기준 인식 실험 | [요약](papers/2009-Australian-English-In-Car.md) |
| Passenger Intents in Autonomous Vehicles (AMIE) | Okur 외 | CICLing 2019 | 자체(AMIE) | 자율주행차 승객 발화의 의도·슬롯 인식 | [요약](papers/2019-AMIE-Passenger-Intents.md) |
| Talk2Drive | Cui 외 | arXiv 2023 (2312.09397) | 자체 실차 실험 | 음성 명령→LLM→실차 제어, 개입률 감소 | [요약](papers/2023-Talk2Drive.md) |
| Listen, Look, Drive (EchoVLA) | 미확인 | arXiv 2026 (2601.12142) | nuScenes+합성 음성 | 감정 포함 음성 직접 입력 주행 VLA | [요약](papers/2026-Listen-Look-Drive.md) |
| Vehicle Voice Command Authorization | Afroze 외 | arXiv 2026 (2609.19630) | 자체 202개 시나리오(텍스트) | 음성 명령 실행 허가 판단의 안전성 평가 | [요약](papers/2026-Vehicle-Voice-Command-Authorization.md) |
| Safeguards for Speech2Speech Assistants | Endler 외 | KI 2026 | 미확인 | 차량 음성 대화 모델의 안전 검사와 지연 | [요약](papers/2026-Speech2Speech-Safeguards-Automotive.md) |
| When Robots Mishear Us | Jia, Lemon | Safe AI 워크숍 2026 (2608.28518) | SafeAgentBench, POEX | ASR 오류로 유해 지시가 실행되는 위험 분석 | [요약](papers/2026-When-Robots-Mishear-Us.md) |
| Dependable Voice Command for Multi-UAV Swarms | Ameri 외 | arXiv 2026 (2611.18924) | 자체 합성(TTS) | 신뢰도 2단계 임계값으로 실행·확인·되묻기 구분 | [요약](papers/2026-Multi-UAV-Voice-Command-SLM.md) |
| Ask, Don't Guess (PARDON) | Parashar, Jyothi, Sarawagi | arXiv 2026 (2610.24809) | 미확인 | 잘못 들은 구간만 되묻기, 상대 WER 최대 24% 감소 | [요약](papers/2026-PARDON-Targeted-Clarification.md) |
| Proactive for Uncertainty | Peng 외 | arXiv 2026 (2605.25404) | 미확인 | ASR 오류 원인 진단 후 되묻기 계획 | [요약](papers/2026-Cause-Aware-Clarification-SDS.md) |
| SGGNet² | Kim 외 | IEEE RO-MAN 2023 | 한국어 내비게이션 데이터 | 음성 잠재 벡터와 장면 그래프로 오인식 복구, 4족 로봇 | [요약](papers/2023-SGGNet2.md) |
| Whisper Hallucinations Induced by Non-Speech Audio | Barański 외 | ICASSP 2025 | AudioSet, MUSAN 등 비음성 | 비음성 입력의 환각 문구 목록과 후처리 | [요약](papers/2025-Whisper-Hallucinations-Non-Speech.md) |
| Audio2Tool | Pahwa 외 | Interspeech 2026 | Audio2Tool | 음성 기능 호출 벤치마크, ASR+LLM이 여전히 경쟁력 | [요약](papers/2026-Audio2Tool.md) |
| Full-Duplex-Bench-v3 | 미확인 (NTU) | arXiv 2026 (2604.04847) | Full-Duplex-Bench v3 | 비유창 발화에서 연쇄 도구 호출 평가 | [요약](papers/2026-Full-Duplex-Bench-v3.md) |
| Talk2Agent | Chiba 외 | arXiv 2026 (2609.38867) | Talk2Agent | 음성 인터페이스만 분리한 과제 기준 평가 | [요약](papers/2026-Talk2Agent.md) |
| Kite: Automatic Speech Recognition for UAVs | Oneata, Cucu | Interspeech 2019 | KITE | 드론 명령 언어 모델 적응, WER 56.2%(미적응) 대 11.7%(정답 문법) | [요약](papers/2019-KITE-UAV-ASR.md) |
| Multimodal speech recognition for UAVs | Oneata, Cucu | Computers & Electrical Engineering 2021 | KITE | 카메라 장면을 언어 모델 문맥으로 사용, 잡음이 클 때 효과 | [요약](papers/2021-Multimodal-ASR-UAV.md) |
| Speaker-Keyword Classification for Drone-assisted Inspection | Li, Parsan, Wang, Dong, Yao, Qin | EAAI 2023 (2207.04027) | BIRDS 드론 점검 키워드 | 명령과 화자 동시 분류, 미허가자 탐지 76.1% | [요약](papers/2023-Speaker-Keyword-Drone-Inspection.md) |
| UAV Control through Domain-Based ASR | Contreras, Ayala, Cruz | Computers 2020 (2009.04215) | 자체(영어·스페인어) | 음소 비교로 48개 명령에 맞춰 영어 74.81% → 93.33% | [요약](papers/2020-UAV-Domain-Based-ASR.md) |
| Evaluating Voice Command Pipelines for Drone Control | Simões 외 | arXiv 2024 (2407.08658) | 자체(방향 명령 6종) | STT+LLM, 직접 분류, 샴 네트워크 비교 | [요약](papers/2024-Voice-Command-Pipelines-Drone.md) |
| End-to-End Voice Intent Recognition for Human-Drone Interaction | Henry 외 | arXiv 2026 (2606.24910), RO-MAN 2026 추정 | VoiceStick | 자발 발화에서 의도를 바로 추정, 정확도 82% | [요약](papers/2026-E2E-Voice-Intent-Drone.md) |
| MM-OR | Özsoy 외 | CVPR 2025 | MM-OR | 로봇 수술실 멀티모달 장면 이해, 음성·로봇 로그 포함 | [요약](papers/2025-MM-OR.md) |
| PoCaP Corpus | Demir 외 | TSD 2022 | PoCaP | 실제 시술 음성 인식 WER 11.52%(초록), 일부 구간 85.80% | [요약](papers/2022-PoCaP-Corpus.md) |
| Smart speaker to confirm surgical sites for cataract surgeries | Yoo 외 | PLoS ONE 2020 | 백내장 수술 타임아웃 키워드 | 타임아웃 발화 정확도 93.5% | [요약](papers/2020-Cataract-Smart-Speaker.md) |
| When De-noising Hurts | Chondhekar 외 | arXiv 2025 (2512.17562) | Denoising Impact Evaluation | 최신 ASR 4종 모두 잡음 제거 후 성능 저하(40개 조합, CSV로 확인) | [요약](papers/2025-When-Denoising-Hurts.md) |
| Voice control interface for surgical robot assistants | Davila, Colan, Hasegawa | IEEE MHS 2024 (2409.10225) | 자체 | Whisper+ROS 수술 보조 로봇 음성 제어 | [요약](papers/2024-Voice-Control-Surgical-Robot-Assistants.md) |
| Speech-mediated manipulation of da Vinci | 미확인 | Biomedical Engineering Letters 2024 | 자체 | "Endo" 접두어로 내시경 음성 조작, 의사 20명 참여 | [요약](papers/2024-Speech-Mediated-da-Vinci.md) |
| A Natural Language Interface for an Autonomous Camera Control System | Elazzazi, Jawad, Hilfi, Pandya | Robotics 2022 | 자체 | da Vinci 자율 카메라, 온라인·오프라인 인식 비교 | [요약](papers/2022-NL-Interface-da-Vinci-Camera.md) |
| Evaluation of a Voice-Enabled Autonomous Camera Control System | Paul 외 | Robotics 2024 | 자체 | 사람 조작자와 비교, 20명 중 13명이 음성 자율 방식 선호 | [요약](papers/2024-Voice-Autonomous-Camera-da-Vinci-Eval.md) |
| RoboNurse-VLA | Li 외 | IROS 2025 (2409.19590) | 자체 | 음성 요청으로 수술 도구를 건네는 VLA | [요약](papers/2025-RoboNurse-VLA.md) |
| Embodied AI in the operating room | 미확인 | 2026 (PubMed 42658368) | 자체 | Whisper+π0.5 로봇 간호사, 병목은 음성이 아니라 집기 | [요약](papers/2026-Embodied-AI-OR-Scrub-Nurse.md) |
| Voice-Interactive Surgical Agent | Park, Kim 외 | arXiv 2025 (2511.07392) | 자체(명령 240개) | 로봇 수술 중 환자 정보 음성 제어 | [요약](papers/2025-VISA-Surgical-Agent.md) |
| Domain-adapted ASR for gastrointestinal endoscopy | 미확인 | arXiv 2026 (2604.01705) | 자체(중국어) | CER 20.52% → 14.14%, 이득 대부분이 어휘 적응 | [요약](papers/2026-EndoASR.md) |
| Benchmarking speech-to-text in noisy emergency medical dialogues | Moser, Stanic, Sariyar | JAMIA Open 2025 | 자체(독일어 합성) | 구급 잡음 4종·5단계에서 STT 6종 비교 | [요약](papers/2025-EMS-STT-Noise-Benchmark.md) |

## Daily 로그
- [2026-10-29](daily/2026-10-29.md)
- [2026-10-30](daily/2026-10-30.md)
- [2026-10-31](daily/2026-10-31.md)
- [2026-11-01](daily/2026-11-01.md)
- [2026-11-02](daily/2026-11-02.md)
- [2026-11-03](daily/2026-11-03.md)
- [2026-11-04](daily/2026-11-04.md)
- [2026-11-05](daily/2026-11-05.md)
- [2026-11-06](daily/2026-11-06.md)
- [2026-11-07](daily/2026-11-07.md)
- [2026-11-08](daily/2026-11-08.md)
- [2026-11-09](daily/2026-11-09.md)
- [2026-11-10](daily/2026-11-10.md)
- [2026-11-11](daily/2026-11-11.md)
- [2026-11-12](daily/2026-11-12.md)
- [2026-11-13](daily/2026-11-13.md)
- [2026-11-14](daily/2026-11-14.md)
- [2026-11-15](daily/2026-11-15.md)
- [2026-11-16](daily/2026-11-16.md)
- [2026-11-17](daily/2026-11-17.md)
- [2026-11-18](daily/2026-11-18.md)
- [2026-11-19](daily/2026-11-19.md)
- [2026-11-20](daily/2026-11-20.md)
- [2026-11-21](daily/2026-11-21.md)
- [2026-11-22](daily/2026-11-22.md)
- [2026-11-23](daily/2026-11-23.md)
- [2026-11-24](daily/2026-11-24.md)
- [2026-11-25](daily/2026-11-25.md)
- [2026-11-26](daily/2026-11-26.md)
- [2026-11-27](daily/2026-11-27.md)
- [2026-11-28](daily/2026-11-28.md)
- [2026-11-29](daily/2026-11-29.md)
- [2026-11-30](daily/2026-11-30.md)
- [2026-12-01](daily/2026-12-01.md)
- [2026-12-02](daily/2026-12-02.md)
- [2026-12-03](daily/2026-12-03.md)
- [2026-12-04](daily/2026-12-04.md)
- [2026-12-05](daily/2026-12-05.md)
- [2026-12-06](daily/2026-12-06.md)
- [2026-12-07](daily/2026-12-07.md)
- [2026-12-08](daily/2026-12-08.md)
- [2026-12-09](daily/2026-12-09.md)
- [2026-12-10](daily/2026-12-10.md)
- [2026-12-11](daily/2026-12-11.md)
- [2026-12-12](daily/2026-12-12.md)
- [2026-12-13](daily/2026-12-13.md)
- [2026-12-14](daily/2026-12-14.md)
- [2026-12-15](daily/2026-12-15.md)
- [2026-12-16](daily/2026-12-16.md)
- [2026-12-17](daily/2026-12-17.md)
- [2026-12-18](daily/2026-12-18.md)
- [2026-12-19](daily/2026-12-19.md)
- [2026-12-20](daily/2026-12-20.md)
- [2026-12-21](daily/2026-12-21.md)
- [2026-12-22](daily/2026-12-22.md)
- [2026-12-23](daily/2026-12-23.md)
- [2026-12-24](daily/2026-12-24.md)
- [2026-12-25](daily/2026-12-25.md)
- [2026-12-26](daily/2026-12-26.md)
- [2026-12-27](daily/2026-12-27.md)
- [2026-12-28](daily/2026-12-28.md)
- [2026-12-29](daily/2026-12-29.md)
- [2026-12-30](daily/2026-12-30.md)
- [2026-12-31](daily/2026-12-31.md)
- [2027-01-01](daily/2027-01-01.md)
- [2027-01-02](daily/2027-01-02.md)
