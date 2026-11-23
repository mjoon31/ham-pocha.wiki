[🏠 홈](https://github.com/mjoon31/ham-pocha/wiki) | [📚 전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 🏗️ 시스템 아키텍처

> **개발 및 아키텍처** | Ham Pocha Wiki

## 시작과 지역 전환

Title의 준비, 로그인, Main의 공통 시스템, 각 지역의 플레이 공간을 나눕니다. Main을 유지한 채 지역 씬을 추가 로드하고, 지역 식별과 도착점은 SceneRegion에서 제공합니다.

~~~mermaid
flowchart TD
    A["Title, 준비와 로그인"] --> B["시작 로딩"]
    B --> C["Main, 공통 시스템"]
    C --> D["시작 연결과 저장 복원 요청"]
    D --> E["지역 로더"]
    E --> F["Home, Village, Forest 01~04"]
    E --> G["암전과 입력 차단"]
    F --> H["Village와 PochaInterior 동시 영업"]
~~~

## 책임 분리

<table width="100%">
<thead><tr><th width="150">영&#8288;역</th><th width="340">주&#8288;요 구&#8288;성</th><th width="390">책&#8288;임</th></tr></thead>
<tbody>
<tr><td>시&#8288;작, 지&#8288;역</td><td>MainSceneLoader, SceneRegion,<br>SceneLoadManager</td><td>최&#8288;초 연&#8288;결, 지&#8288;역, 도&#8288;착&#8288;점 조&#8288;회, 전&#8288;환 진&#8288;행</td></tr>
<tr><td>시&#8288;간, 생&#8288;활</td><td>WorldClock, VillageNpc</td><td>하&#8288;루 시&#8288;간, 주&#8288;민 행&#8288;동&#8288;과 일&#8288;정</td></tr>
<tr><td>실&#8288;내&#8288;외 영&#8288;업</td><td>PochaKitchen, KitchenStock,<br>CookingStation, TableOrder</td><td>공&#8288;유 재&#8288;고, 조&#8288;리, 주&#8288;문, 운&#8288;반, 정&#8288;산 상&#8288;태</td></tr>
<tr><td>성&#8288;장, 콘&#8288;텐&#8288;츠</td><td>Growth, ContentCatalog,<br>RecipeData, OutdoorMenu</td><td>해&#8288;금 조&#8288;건, 가&#8288;격, 메&#8288;뉴 자&#8288;료</td></tr>
<tr><td>표&#8288;시, 입&#8288;력</td><td>KitchenHud, InventoryHud,<br>MinimapHud</td><td>상&#8288;태 표&#8288;시&#8288;와 조&#8288;작 선&#8288;택</td></tr>
<tr><td>진&#8288;행 복&#8288;원</td><td>GameSave, 게&#8288;임 진&#8288;행 상&#8288;태</td><td>지&#8288;역&#8288;과 영&#8288;업, 생&#8288;활 상&#8288;태&#8288;의 저&#8288;장, 복&#8288;원 연&#8288;결</td></tr>
</tbody>
</table>

## 실내외 전환을 별도로 다루는 이유

일반 지역 전환은 이전 지역 루트를 끄지만, 영업 공간 전환에서 같은 방식을 쓰면 화면 밖의 주문, 조리가 정지할 수 있습니다. Village에 PochaInterior를 추가 로드하고, 두 공간 사이에서는 카메라, 오디오 리스너, 조작 대상을 전환합니다.

한 번에 한 카메라와 리스너를 사용하고, 조작하지 않는 캐릭터의 이동을 멈춥니다. 조리와 손님 행동은 계속 진행하며 실내외 재고와 운반 상태는 공통 영업 상태에서 관리합니다.

## 공개 코드로 볼 수 있는 부분

[시작 연결](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/MainSceneLoader.cs) | [지역 식별, 도착점](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/SceneRegion.cs) | [전환 표시](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/UI/SceneTransitionFade.cs)

공개 저장소는 승인된 연결 코드와 문서를 제공합니다. 해당 파일은 전체 Unity 프로젝트의 일부이며, 단독 실행 패키지로 제공하는 구성은 아닙니다.

[공개 씬 흐름 문서](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Architecture/Scene_Flow.md) | [저장과 계정](Save-and-Account)

[스크립트 연결 구조와 클래스별 책임](Script-Connections) | [첫 영업일의 호출 흐름](First-Business-Day) | [파일별 공개 여부](Public-Source-Index)
