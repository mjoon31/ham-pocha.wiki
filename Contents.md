<p align="center"><img src="https://mjoon31.github.io/mjoon31/assets/media/ham-pocha/app-icon.png" width="150" height="150" alt="햄포차 앱 아이콘"></p>

[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 전체 목차

## 게임 기획

- [게임 개요](https://github.com/mjoon31/ham-pocha/wiki/Game-Overview) | 숲에서 모은 재료가 포차의 메뉴와 다음 탐험으로 이어집니다.
- [코어 루프와 영업](https://github.com/mjoon31/ham-pocha/wiki/Core-Loop-and-Business) | 실내에서는 주문마다 직접 조리하고 서빙합니다. 야시장은 꼬치를 진열해 자동 판매하므로 두 영업 공간에서 맡는 일이 다릅니다.
- [월드와 성장](https://github.com/mjoon31/ham-pocha/wiki/World-and-Progression) | 계절 숲의 재료와 메뉴 해금이 다음 탐험의 목적을 만듭니다.
- [메뉴와 데이터](https://github.com/mjoon31/ham-pocha/wiki/Content-and-Balance) | 메뉴 성장과 해금 조건을 영업 중 유저가 내리는 선택에 연결합니다.

## 개발 및 아키텍처

- [시스템 아키텍처](https://github.com/mjoon31/ham-pocha/wiki/System-Architecture) | 포차를 나간 동안에도 조리와 손님 행동이 이어져야 합니다. 공통 상태를 Main에 남기고 지역을 별도 씬으로 관리합니다.
- [스크립트 연결 구조](https://github.com/mjoon31/ham-pocha/wiki/Script-Connections) | 하루의 시간, 영업 상태, 화면 표시를 서로 다른 스크립트가 담당합니다. 지역이 바뀔 때 어떤 참조가 유지되는지 따라갈 수 있습니다.
- [첫 영업일: 채집부터 결산까지](https://github.com/mjoon31/ham-pocha/wiki/First-Business-Day) | 첫날 안내에서 채집, 입고, 조리, 결산까지 실제 화면과 호출 흐름을 순서대로 확인합니다.
- [공개 소스와 검증 기록](https://github.com/mjoon31/ham-pocha/wiki/Public-Source-Index) | 영업과 저장 도구의 동작을 공개 코드에서 확인할 수 있습니다.
- [저장과 계정](https://github.com/mjoon31/ham-pocha/wiki/Save-and-Account) | 계정에 따른 저장 상태와 기기 전환 시 복원 경로를 살펴봅니다.

## 아트 및 에셋

- [아트와 UI](https://github.com/mjoon31/ham-pocha/wiki/Art-and-UI) | 계절 숲의 색, 조리 대상과 영업 HUD가 작은 화면에서 어떤 정보를 전달하는지 살펴봅니다.
- [애니메이션과 사운드](https://github.com/mjoon31/ham-pocha/wiki/Animation-and-Audio) | 이동과 조리 동작이 바뀌는 순간을 애니메이션과 소리로 전달합니다.

## AI 협업과 개발 자동화

- [AI 협업 과정과 주요 사례](https://github.com/mjoon31/ham-pocha/wiki/AI-Collaboration) | 게임 규칙과 채택 여부는 개발자가 결정하고 AI에 맡긴 구현을 검사 단위로 나눴습니다.
- [AI 협업과 개발 프로세스](https://github.com/mjoon31/ham-pocha/wiki/AI-Workflow) | 초기에는 기능별 대화로 작업을 분리했고 이후 총괄 대화에서 범위와 인계 내용을 정했습니다.
- [AI 구현과 변경 관리](https://github.com/mjoon31/ham-pocha/wiki/AI-Implementation-Management) | 기능을 요청할 때 유지해야 할 동작과 완료 조건을 명시하고 변경 결과를 검수합니다.
- [AI와 만든 에디터 도구](https://github.com/mjoon31/ham-pocha/wiki/AI-Editor-Tools) | 여러 프리팹을 한 번에 등록할 때 중복 등록과 기존 설정 변경을 확인합니다.
- [공개 기록 동기화 자동화](https://github.com/mjoon31/ham-pocha/wiki/AI-Automation) | 허용한 파일과 커밋만 공개 브랜치로 전달하는 과정을 자동화했습니다.
- [AI 피드백과 수정 사례](https://github.com/mjoon31/ham-pocha/wiki/AI-Feedback-Cases) | 비활성 객체 복원과 미니맵 초기화에서 놓친 조건을 추적합니다.

## 진행 현황

- [확인된 검증 결과](https://github.com/mjoon31/ham-pocha/wiki/Validation-and-Status) | 출시 준비 중 | 공개 Android 검수 기록 2026.11.23~11.24 | code37 야시장 임시 해금, code47 업데이트와 앱 진입
- [트러블슈팅](https://github.com/mjoon31/ham-pocha/wiki/Troubleshooting) | 개발 중 발생한 현상에서 실제 수정과 검증 기록으로 이동할 수 있습니다.
- [남은 개발과 서비스 준비](https://github.com/mjoon31/ham-pocha/wiki/Remaining-Work) | 출시 준비 중입니다. 공개 검수 기록의 code37, code47 이후 전체 영업일과 재접속을 잇는 통합 검증 범위를 확인합니다.
