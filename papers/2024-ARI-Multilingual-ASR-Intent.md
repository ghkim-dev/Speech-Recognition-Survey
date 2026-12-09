# Dataset and Evaluation of Automatic Speech Recognition for Multi-lingual Intent Recognition on Social Robots
- **저자**: Antonio Andriella, Raquel Ros, Yoav Ellinson, Sharon Gannot, Séverin Lemaignan (IIIA-CSIC·Bar-Ilan·PAL Robotics) / ACM/IEEE HRI 2024 (Late-Breaking/short, pp. 865-869)
- **문제**: ASR은 통제 환경에서는 잘 되지만 로봇 탑재 마이크·기구 구성 같은 로봇 특유의 조건에서는 성능이 떨어짐
- **방법**: ARI 로봇으로 5개 언어 로봇 명령 데이터셋을 녹음(커버 유/무). Vosk, Whisper(오픈소스), Google Speech, NVIDIA Riva 4종을 WER로 비교하고, 하위 과제로 Rasa 의도·개체 인식률 측정
- **데이터셋/벤치마크**: [ARI 다국어 로봇 명령 데이터셋](../datasets/ARI-Multilingual-Robot-Instructions.md)
- **결과**: 언어별·커버 조건별 WER과 의도 인식률 표를 제시(구체 수치는 원문 미확인)
- **Physical AI 시사점**: 로봇 외장(커버) 같은 하드웨어 설계가 ASR 품질 변수라는 점을 데이터로 보여 줌. 클라우드 vs 로컬 ASR 비교 근거로도 쓸 수 있음
- **링크**: https://www.iiia.csic.es/~raquel.ros/publications/2024_HRI_Andriella_dataset.pdf , https://dl.acm.org/doi/proceedings/10.1145/3610977
