### 조형우

AI 엔지니어를 목표로 공부하고 있는 학부 4학년입니다.
모델을 학습시키는 데서 끝내지 않고, 작은 보드나 게임 안에서 실제로 돌아가게 만드는 일에 관심이 많습니다.

#### 프로젝트

**[outfit-rag](https://github.com/vjhw2035/outfit-rag)** · 개인 프로젝트

한국어 요청이나 옷 사진을 받아 H&M 상품 10만여 개에서 옷을 찾고, 상품 정보에 근거한 이유를 붙여 추천하는 RAG입니다. 모델은 모두 RTX 3060 8GB 한 대에서 돌아갑니다.
직접 만든 질문셋으로 검색 방식과 모델 구성을 비교했습니다. 개발 질문 63개에서 Precision@5는 0.749입니다(정답은 대부분 AI가 판정).

**[AI 스마트 쥐 트랩](https://github.com/vjhw2035/iot-rat-trap)** · 팀 프로젝트, 카메라 판정·모델 담당

트랩 안을 찍어 쥐인지 Arduino Nano에서 직접 판정하고, 결과를 BLE로 ESP32 허브에 넘겨 문을 닫습니다.
MobileNetV1을 전이학습한 뒤 지식 증류와 INT8 변환으로 약 295KB까지 줄여 보드에 올렸습니다.

**[AbyssRPG](https://github.com/vjhw2035/AbyssRPG-AI-Dungeon)** · 캡스톤 팀 프로젝트, 몬스터 AI·던전 생성 담당

턴제 던전 RPG에서 FSM·규칙·Utility AI를 섞은 몬스터 AI와 절차적 던전 생성기를 만들었습니다.
한 라운드 처리에 걸리는 최악 시간을 44.53ms에서 5.34ms로 줄였고, 게임은 [itch.io](https://spatiumstella.itch.io/abyss-rpg)에 공개돼 있습니다.

**[CIFAR-10 학습 개선](https://github.com/vjhw2035/cifar10-training-techniques)** · 딥러닝 수업 텀프로젝트

모델 구조와 50 epoch을 고정한 조건에서 학습 곡선을 보고 문제를 하나씩 찾아 BN, AdamW, warm restart를 쌓았습니다.
정확도를 67.86%에서 90.86%로 올렸습니다.

**[fit-check](https://github.com/vjhw2035/fit-check-web)** · 몸 치수와 쇼핑몰 사이즈표를 비교해 사이즈를 골라 주는 참고용 웹 화면 ([써 보기](https://vjhw2035.github.io/fit-check-web/))

#### 주로 쓰는 것

Python · PyTorch · TensorFlow Lite · C++ (Arduino) · C# (Unity)
