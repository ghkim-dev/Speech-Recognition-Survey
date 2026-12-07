# Enhancing Speech Instruction Understanding and Disambiguation in Robotics via Speech Prosody
- **저자**: David Sasu, Kweku Andoh Yamoah, Benedict Quartey, Natalie Schluter / Interspeech 2025, arXiv 2506.02057
- **문제**: ASR→텍스트 파이프라인은 강세·억양 같은 운율 정보를 버리기 때문에 "빨간 컵 옆에 있는 상자를 가져와"처럼 중의적인 명령에서 화자의 의도(무엇이 목표이고 무엇이 수식 정보인지)를 놓침
- **방법**: 운율 특징을 입력으로 받는 BiLSTM·Transformer encoder-decoder가 토큰마다 "목표(goal)/세부(detail)" 의도를 분류. 예측된 의도를 LLM in-context learning에 넣어 후보 작업 계획 중 하나를 선택
- **데이터셋/벤치마크**: [로봇 중의적 음성 명령 데이터셋](../datasets/Prosody-Ambiguous-Robot-Instructions.md)(중의적 발화 1,540개, 저자들은 로봇용 첫 중의적 음성 데이터셋이라고 주장)
- **결과** (초록 기준): 참조 의도 검출 정확도 95.79%, 중의적 명령의 의도한 작업 계획 선택 정확도 71.96%
- **Physical AI 시사점**: 음성 명령 로봇에서 ASR 텍스트만 LLM에 넘기면 잃는 정보가 있음을 보여줌. VLAS·Speech-π0.5 같은 음성 직접 입력 VLA가 왜 필요한지에 대한 근거로도 읽을 수 있음. 다만 실제 원거리·잡음 조건 평가는 확인 못 함
- **링크**: https://arxiv.org/abs/2506.02057 , https://www.isca-archive.org/interspeech_2025/sasu25b_interspeech.html
