# Reachy RENS Motor Noise Dataset (Reachy Ego-Noise Suppression)
- **언어**: 음성 없음 (로봇 모터 잡음 전용)
- **규모**: 미확인. 참여자당 약 60초(room tone + idle + 춤 동작 클립), 참여자 수·총 시간은 확인 못 함
- **녹음 환경**: 크라우드소싱. 각 참여자가 자기 Reachy Mini(Pollen Robotics 소형 데스크톱 휴머노이드)로 방 잡음, 대기 상태, 동작(dance motion) 중 모터 소리를 녹음. 16 kHz 모노 WAV, 동작 라벨 포함, 참여자 ID는 해시로 익명화
- **목적**: DTLN 기반 실시간 모터 잡음 제거(모터 whine 제거) 모델 학습
- **Physical AI 활용 포인트**: 공개된 휴머노이드 ego-noise 녹음이 거의 없는 상황에서, 같은 기종 여러 대·여러 방에서 모은 모터 잡음. 깨끗한 음성(LibriSpeech 등)과 섞어 로봇 탑재 ASR/KWS 강건성 학습·평가에 쓸 수 있음. 단, 음성과 동시에 녹음한 것이 아니고 동작 종류도 제한적
- **라이선스/연구 이용**: CC BY 4.0 (데이터셋 카드 기준)
- **접근 방식**: 공개 (Hugging Face, 개인 계정 TwinPeaksTownie 업로드. Pollen Robotics 공식 배포 아님)
- **주요 사용 논문**: 없음 (관련 논문 확인 못 함)
- **출처**: https://huggingface.co/datasets/TwinPeaksTownie/Reachy_RENS (웹 검색 결과로만 확인, 직접 접속 불가)
