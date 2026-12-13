[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 스크립트 연결 구조

햄포차는 Main에 공통 상태를 유지하고, 집, 마을, 숲의 지역 씬을 필요할 때 연결합니다.<br>
아래는 시작과 첫 영업일에서 주요 클래스가 만나는 지점입니다.<br>
코드별 공개 상태는 [공개 소스와 검증 기록](Public-Source-Index)에서 확인할 수 있습니다.

~~~mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 340}}}%%
flowchart TD
    Boot["MainSceneLoader<br/>시작 연결"] --> Router["지역 전환 로더"]
    Router --> Region["SceneRegion<br/>지역과 도착점"]
    Router --> Fade["SceneTransitionFade<br/>암전과 입력 잠금"]
    Boot --> Guide["TutorialUi<br/>첫날 안내"]
    Boot --> Kitchen["PochaKitchen<br/>주문과 주방 조작"]
    Harvest["HarvestTarget<br/>채집 성공"] --> Bag["Inventory<br/>가방과 냉장고"]
    Kitchen --> Stock["KitchenStock<br/>입고, 조리, 진열 대기"]
    Kitchen --> Hud["KitchenHud<br/>주문, 필요 재료, 진열 대기 표시"]
    Stock --> Bag
    Kitchen --> Sales["CookingStation<br/>판매 보상과 결산"]
    Clock["WorldClock<br/>하루의 시각"] --> Session["GameSessionState<br/>개점, 마감, 수면"]
    Session --> Sales
~~~

<p><br></p>

<p><br></p>

## 시작과 지역 이동

<div><br></div>

| 클래스 | 연결 지점 |
| --- | --- |
| [MainSceneLoader](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/MainSceneLoader.cs) | Main에서 첫날 안내와 포차 연결을 준비합니다. 처음 시작하면 기본 지역을 요청하고, 이어하기에서는 저장 복원 단계에 첫 지역 선택을 맡깁니다. |
| 지역 전환 로더 | 일반 전환 시 이전 지역의 활성 상태와 새 도착점을 적용합니다. 포차 실내외는 두 공간의 진행을 유지하면서 화면과 조작 대상을 교체합니다. |
| [SceneRegion](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/SceneRegion.cs) | 지역 식별과 입장 위치를 연결합니다. 같은 지역에도 출발한 방향에 따라 다른 도착점을 지정할 수 있습니다. |
| [SceneTransitionFade](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/UI/SceneTransitionFade.cs) | 지역 전환 중 암전과 입력 차단을 담당합니다. 전환의 표시 상태와 지역 활성화는 각각 담당 컴포넌트가 관리합니다. |

<p><br></p>

<p><br></p>

## 첫 영업일의 상태

<div><br></div>

| 클래스 | 책임과 다음 연결 |
| --- | --- |
| `TutorialUi` | 현재 지역, 재료, 영업 등 실제 진행을 읽고 다음 안내를 표시합니다. |
| `HarvestTarget` | 채집 조건을 통과하면 `Inventory.TryAdd`에 재료 종류와 획득량을 전달합니다. |
| `Inventory` | 이번에 모은 재료는 가방에 보관합니다. `DepositAll`은 공유 냉장고로 옮기고 넘치는 분량을 가방에 남깁니다. |
| `PochaKitchen` | 냉장고, 조리대, 주문과 서빙 상호작용을 연결합니다. 주문 결과는 `CookingStation.RecordOrderOutcome`으로 보냅니다. |
| `KitchenStock` | 재료 입고와 투입, 조리 타이머, 음식 보관을 맡습니다. 직원이 구운 꼬치의 메뉴와 진열 대기 수량, 화로별 남은 진열 간격도 관리합니다. |
| `KitchenHud` | 손님 머리 위 주문과 타이머, 조리대 메뉴 아래 필요 재료와 남은 수량을 표시합니다. 야시장 화로에는 굽는 메뉴와 진열을 기다리는 메뉴를 각각 표시합니다. |
| `WorldClock` | 영업일과 자정, 06:00을 판단하는 시각을 제공합니다. |
| `GameSessionState` | 활동 가능 여부를 판정합니다. 자정부터 신규 주문을 닫고, 수락한 주문이 끝나면 결산을 요청합니다. 취침이 끝나면 시계와 피로를 갱신합니다. |
| `CookingStation` | 정상 판매 보상과 판매, 오배송, 미제공 집계를 기록하고 해당 영업일의 결산을 확정합니다. |

[첫 영업일 따라가기](First-Business-Day) | [공개 씬 흐름 문서](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Architecture/Scene_Flow.md)


다음 문서 | [첫 영업일: 채집부터 결산까지](https://github.com/mjoon31/ham-pocha/wiki/First-Business-Day)
