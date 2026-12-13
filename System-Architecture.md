[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 시스템 아키텍처

> 개발 및 아키텍처

플레이어가 포차를 떠나도 조리와 손님 행동이 이어지도록 설계했습니다.<br>
공통 상태는 `Main`에 유지하고, 이동할 지역만 별도 씬으로 불러옵니다.

<p><br></p>

<p><br></p>

## 시작과 지역 전환

<div><br></div>

- **시작** — `Title`에서 준비와 로그인을 거칩니다.
- **지역 이동** — 공통 시스템이 있는 `Main`을 유지한 채 지역 씬을 추가로 불러옵니다.
- **도착** — `SceneRegion`이 지역 식별 정보와 도착점을 제공합니다.

~~~mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 340}}}%%
flowchart TD
    A["Title<br/>준비와 로그인"] --> B["시작 로딩"]
    B --> C["Main<br/>공통 시스템"]
    C --> D["시작 연결과<br/>저장 복원 요청"]
    D --> E["지역 로더"]
    E --> F["Home, Village,<br/>Forest 01~04"]
    E --> G["암전과 입력 차단"]
    F --> H["Village와 PochaInterior<br/>동시 영업"]
~~~

<p><br></p>

<p><br></p>

## 책임 분리

<div><br></div>

<table>
<thead><tr><th>영역</th><th>주요 구성</th><th>책임</th></tr></thead>
<tbody>
<tr><td>시작, 지역</td><td>MainSceneLoader, SceneRegion,<br>SceneLoadManager</td><td>최초 연결, 지역, 도착점 조회, 전환 진행</td></tr>
<tr><td>시간, 생활</td><td>WorldClock, VillageNpc</td><td>하루 시간, 주민 행동과 일정</td></tr>
<tr><td>실내외 영업</td><td>PochaKitchen, KitchenStock,<br>CookingStation, TableOrder</td><td>공유 재고, 조리, 주문, 운반, 정산 상태</td></tr>
<tr><td>성장, 콘텐츠</td><td>Growth, ContentCatalog,<br>RecipeData, OutdoorMenu</td><td>해금 조건, 가격, 메뉴 자료</td></tr>
<tr><td>표시, 입력</td><td>KitchenHud, InventoryHud,<br>MinimapHud</td><td>상태 표시와 조작 선택</td></tr>
<tr><td>진행 복원</td><td>GameSave, 게임 진행 상태</td><td>지역과 영업, 생활 상태의 저장, 복원 연결</td></tr>
</tbody>
</table>

<p><br></p>

<p><br></p>

## 실내외 전환을 별도로 다루는 이유

<div><br></div>

일반 지역 전환은 이전 지역 루트를 끄지만, 영업 공간 전환에서 같은 방식을 쓰면 화면 밖의 주문, 조리가 정지할 수 있습니다.<br>
Village에 PochaInterior를 추가 로드하고, 두 공간 사이에서는 카메라, 오디오 리스너, 조작 대상을 전환합니다.

한 번에 한 카메라와 리스너를 사용하고, 조작하지 않는 캐릭터의 이동을 멈춥니다.<br>
조리와 손님 행동은 계속 진행하며 실내외 재고와 운반 상태는 공통 영업 상태에서 관리합니다.

<p><br></p>

<p><br></p>

## 공개 코드로 볼 수 있는 부분

<div><br></div>

[시작 연결](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/MainSceneLoader.cs) | [지역 식별, 도착점](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/SceneRegion.cs) | [전환 표시](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/UI/SceneTransitionFade.cs)

공개 저장소는 승인된 연결 코드와 문서를 제공합니다.<br>
해당 파일은 전체 Unity 프로젝트의 일부이며, 단독 실행 패키지로 제공하는 구성은 아닙니다.

[공개 씬 흐름 문서](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Architecture/Scene_Flow.md) | [저장과 계정](Save-and-Account)

[스크립트 연결 구조와 클래스별 책임](Script-Connections) | [첫 영업일의 호출 흐름](First-Business-Day) | [파일별 공개 여부](Public-Source-Index)


다음 문서 | [스크립트 연결 구조](https://github.com/mjoon31/ham-pocha/wiki/Script-Connections)
