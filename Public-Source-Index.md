[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 공개 소스와 검증 기록

2026.12.02 공개 dev 파일 목록을 확인했습니다.

<p><br></p>

<p><br></p>

## 공개 dev에서 열람할 수 있는 파일

<div><br></div>

| 역할 | 원문 |
| --- | --- |
| 시작과 씬 전환 | [MainSceneLoader](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/MainSceneLoader.cs) &#124; [SceneRegion](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/SceneRegion.cs) &#124; [SceneTransitionFade](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/UI/SceneTransitionFade.cs) &#124; [씬 흐름 문서](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Architecture/Scene_Flow.md) |
| 저장 ID 도구 | [SaveIdSetup](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Editor/SaveIdSetup.cs) &#124; [SaveId](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Data/SaveId.cs) &#124; [도구 사용 안내](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Editor_Tools/SaveIdSetup.md) |
| 개발, 검증 기준 | [커밋 양식](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Git/Commit_Template.md) &#124; [개발 기록 규칙](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Rules/Development_Records_Rules.md) &#124; [테스트 규칙](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Rules/Test_Rules.md) &#124; [공개 동기화 절차](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Git/Public_Sync_Workflow.md) |

`SaveIdSetup`은 씬에서 기존 ID를 유지한 채 누락 ID를 채우거나 선택한 복제본에 새 ID를 부여합니다.<br>
`SaveId`는 각 대상의 고정 식별자를 보관하는 컴포넌트입니다.<br>
씬 탐색에는 게임플레이 타입과 Unity 씬 참조가 필요하므로 공개 자료는 코드 열람용입니다.<br>
[저장 ID 도구의 적용 예](AI-Editor-Tools)

<p><br></p>

<p><br></p>

## 첫 영업일 공개 코드

<div><br></div>

2026.11.21에는 공개 승인 단계였으며, 현재 아래 파일을 공개 dev에서 읽을 수 있습니다.

| 영역 | C# 원본 |
| --- | --- |
| 첫날 안내 | [TutorialUi.cs](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/UI/Tutorial/TutorialUi.cs) |
| 숲 채집과 입고 | [HarvestTarget.cs](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Exploration/HarvestTarget.cs), [Inventory.cs](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Inventory/Inventory.cs) |
| 조리, 주문, 판매 | [PochaKitchen.cs](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Business/PochaKitchen.cs), [KitchenStock.cs](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Business/KitchenStock.cs), [CookingStation.cs](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Business/CookingStation.cs) |
| 시간과 영업일 | [WorldClock.cs](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/Time/WorldClock.cs), [GameSessionState.cs](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Session/GameSessionState.cs) |

연결된 문서 5개는 **튜토리얼 구조, 포차 운영 개편 기록, 튜토리얼 검증, 하루 영업 검증, 마감, 야외 예약 검증**입니다.<br>
씬 흐름 문서에는 첫 영업일 구조도가 추가 허용 범위에 포함됩니다.<br>
해당 구조는 [첫 영업일: 채집부터 결산까지](First-Business-Day)에서 먼저 확인할 수 있습니다.

계정, 클라우드와 씬, 프리팹, 외부 SDK에는 별도 공개 범위가 적용됩니다.<br>
실행에 필요한 의존성이 포함되지 않아 공개 파일만으로 Unity 프로젝트를 실행할 수 없습니다.

[공개 dev 커밋](https://github.com/mjoon31/ham-pocha/commits/dev/) | [공개 기록 동기화](AI-Automation) | [검증 현황](Validation-and-Status)


다음 문서 | [저장과 계정](https://github.com/mjoon31/ham-pocha/wiki/Save-and-Account)
