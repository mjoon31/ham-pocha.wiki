<p align="center"><img src="https://mjoon31.github.io/mjoon31/assets/media/ham-pocha/app-icon.png" width="150" height="150" alt="햄포차 앱 아이콘"></p>

<div align="center">

# 🐹 햄포차 | HAM POCHA

### 숲에서 모은 재료가 포차의 한 끼가 되기까지

**탐험 | 직접 조리 | 서빙 | 포차 성장**

Unity 2022.3.62f3 | C# | URP | Android | 싱글 플레이

[🎮 게임 살펴보기](https://github.com/mjoon31/ham-pocha/wiki/Game-Overview) | [🤖 AI 협업 과정과 주요 사례](https://github.com/mjoon31/ham-pocha/wiki/AI-Collaboration) | [⚙️ 개발 자동화](https://github.com/mjoon31/ham-pocha/wiki/AI-Automation)

</div>

---

## 처음 읽는 순서

1. [첫 영업일: 채집부터 결산까지](https://github.com/mjoon31/ham-pocha/wiki/First-Business-Day) | 첫날 안내에서 채집, 입고, 조리, 결산까지 실제 화면과 호출 흐름을 순서대로 확인합니다.
2. [AI 피드백과 수정 사례](https://github.com/mjoon31/ham-pocha/wiki/AI-Feedback-Cases) | 비활성 객체 복원과 미니맵 초기화에서 놓친 조건을 추적합니다.
3. [확인된 검증 결과](https://github.com/mjoon31/ham-pocha/wiki/Validation-and-Status) | 출시 준비 중 | 공개 Android 검수 기록 2026.11.23~11.24 | code37 야시장 임시 해금, code47 업데이트와 앱 진입

## 프로젝트 소개

햄포차는 햄스터가 숲에서 재료를 모아, 마을의 포차를 운영하는 캐주얼 경영 시뮬레이션 게임입니다.  
성장하면 야외 꼬치 영업과 새로운 숲을 열고, 집의 가구도 직접 배치할 수 있습니다.

**1인 개발자가 게임 방향과 범위, 결과의 채택을 결정하고 AI를 조사, 구현, 검증, 반복 작업 도구 제작에 활용합니다.**  
이 위키는 게임 시스템과 함께 그 작업 과정, 수정 사례, 자동화의 실제 적용 범위를 소개합니다.

> **출시 준비 중** | 2026.12.02 기준<br>
> 아래 실기기 결과는 11월 23~24일 공개 기록 기준입니다.  
게임 설명과 빌드별로 확인한 결과를 각각 [게임 개요](Game-Overview)와 [검증 현황](Validation-and-Status)에 정리했습니다.

## 한눈에 보는 플레이

~~~mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 340}}}%%
flowchart LR
    A["🌳 탐험, 수집"] --> B["🧊 재료 입고"]
    B --> C["🍳 주문, 조리"]
    C --> D["🍽️ 서빙, 판매"]
    D --> E["✨ 성장, 확장"]
    E --> A
~~~


## AI를 활용한 작업

- **방향을 정하는 과정:** 조사 결과와 대안을 정리하고, 개발자가 선택한 규칙을 기획, 구현, 검증에 연결합니다.
- **반복 작업을 줄이는 도구:** 저장 ID 부여, 프리팹 격자 배치, 조리 데이터 연결 검사, 모션 미리보기를 프로젝트 도구로 관리합니다.
- **실패를 추적하는 검증:** 비활성 객체 복원 오류와 미니맵 초기화 오류를 재현 조건, 수정, 재검사 결과로 남깁니다.
- **공개 기록 자동화:** 승인된 파일과 개발 기록을 선별해 공개 저장소로 동기화하고, 경로, 권한 오류도 별도 원인으로 구분합니다.

## 현재 확인할 점

야시장 판매와 마감 결산은 지정한 개발 빌드의 실기기 시험에서 확인했습니다.  
신규 설치 후 첫날부터 결산, 수면, 재접속까지 이어지는 전체 흐름은 제출 대상 빌드에서 확인할 예정입니다. [검증 현황](Validation-and-Status)

[📂 공개 저장소](https://github.com/mjoon31/ham-pocha) | [🐛 GitHub Issues](https://github.com/mjoon31/ham-pocha/issues) | [📚 전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)
