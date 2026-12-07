# NAVIR: Neuromorphic Audio-Visual Speech Recognition for Robust Human-Robot Interaction on Edge Hardware
- **저자**: 미확인 (EU Horizon Europe dAIEDGE 지원) / arXiv 2609.24391 (2026)
- **문제**: 공장 등 산업 현장은 소음이 커서 음성만으로는 명령 인식이 무너짐. 입술 영상을 더하는 AVSR은 3D 합성곱·RNN·어텐션을 써서 엣지 기기에서 돌리기 어려움
- **방법**: BrainChip Akida 뉴로모픽 프로세서(순차 2D 합성곱 추론만 지원)에 맞춰 설계한 end-to-end 시청각 음성 인식 파이프라인. 저자들은 이 등급의 뉴로모픽 하드웨어에서 돌아가는 첫 완전 AVSR이라고 주장. 스파이킹 신경망(SNN) 형태로 변환
- **데이터셋/벤치마크**: 과제 특화 산업 명령 코퍼스(규모·공개 여부 미확인). LRS 계열 사용 여부 미확인
- **결과** (초록 일부 기준): 산업 명령 코퍼스에서 WER 1.5% 수준의 명령 인식(문장이 잘린 요약이라 정확한 지표 미확인). 연산량 분석상 평균 발화율 27.6%에서 ANN 대비 에너지 13배 이점(실측 아닌 연산 수 추정). 지연 수치 미확인
- **Physical AI 시사점**: 협동로봇·산업용 로봇에서 저전력 상시 명령 인식에 시각(입술)을 결합하는 방향. 고정 어휘 명령 인식이라 범용 ASR과는 다름
- **링크**: https://arxiv.org/abs/2609.24391
