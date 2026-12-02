[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 첫 영업일: 채집부터 결산까지

새 게임에서 숲의 재료가 실내 포차의 첫 판매로 이어지는 순서입니다. 야외 판매는 구역을 해금한 뒤 같은 영업일에 합류합니다.

## 화면으로 보는 첫 영업일

<table>
<tr>
<td><a href="https://mjoon31.github.io/mjoon31/assets/media/ham-pocha/04-forest-harvest.png"><img src="https://mjoon31.github.io/mjoon31/assets/media/ham-pocha/04-forest-harvest.png" width="100%" alt="숲에서 당근 채집"></a><br>숲에서 당근을 캐 가방에 담습니다.</td>
<td><a href="https://mjoon31.github.io/mjoon31/assets/media/ham-pocha/02-cook-to-order.png"><img src="https://mjoon31.github.io/mjoon31/assets/media/ham-pocha/02-cook-to-order.png" width="100%" alt="포차에서 주문받은 음식 조리"></a><br>냉장고에 입고한 재료를 꺼내 주문한 음식을 조리합니다.</td>
</tr>
<tr>
<td><a href="https://mjoon31.github.io/mjoon31/assets/media/ham-pocha/03-table-service.png"><img src="https://mjoon31.github.io/mjoon31/assets/media/ham-pocha/03-table-service.png" width="100%" alt="손님에게 완성 음식 서빙"></a><br>완성된 음식을 손님에게 전달해 골드와 경험치를 얻습니다.</td>
<td><a href="https://mjoon31.github.io/mjoon31/assets/media/ham-pocha/10-end-of-day.png"><img src="https://mjoon31.github.io/mjoon31/assets/media/ham-pocha/10-end-of-day.png" width="100%" alt="마감 결산 화면"></a><br>새 주문을 마감하고 판매 결과를 확인한 뒤 집에서 쉽니다.</td>
</tr>
</table>

<table>
<thead><tr><th width="148">순서</th><th>플레이어 행동</th><th>코드 연결과 확인할 결과</th></tr></thead>
<tbody>
<tr><td nowrap width="148">1.&nbsp;첫&nbsp;안내</td><td>집에서 출발해 포차와 숲 입구로 이동</td><td><a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/MainSceneLoader.cs">MainSceneLoader</a>가 첫 지역을 준비하면 <a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/UI/Tutorial/TutorialUi.cs">TutorialUi</a>가 실제 이동과 목표 달성을 확인합니다.</td></tr>
<tr><td nowrap width="148">2.&nbsp;채집</td><td>당근을 캐고 크루상을 사냥해 빵을 획득</td><td><a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Exploration/HarvestTarget.cs">HarvestTarget</a>이 획득을 판정하고 <a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Inventory/Inventory.cs">Inventory</a>에 넣습니다. 같은 채집 지점에서 보상이 반복되지 않는지 확인합니다.</td></tr>
<tr><td nowrap width="148">3.&nbsp;입고</td><td>포차 냉장고의 일괄 입고 선택</td><td><a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Business/PochaKitchen.cs">PochaKitchen</a> → <a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Business/KitchenStock.cs">KitchenStock.DepositBag</a> → <a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Inventory/Inventory.cs">Inventory.DepositAll</a>. 입고 수량과 가방, 냉장고 합계가 맞는지 확인합니다.</td></tr>
<tr><td nowrap width="148">4.&nbsp;개점</td><td>포차 입장 후 모니터에서 개점 확인</td><td><a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Session/GameSessionState.cs">GameSessionState</a>가 개점 시간과 당일 개점 여부, 재고를 확인합니다. 피로를 지불하면 영업 시작 상태로 전환합니다.</td></tr>
<tr><td nowrap width="148">5.&nbsp;조리,&nbsp;서빙</td><td>주문을 받고 재료를 하나씩 넣어 조리한 뒤 한 접시 전달</td><td><a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Business/PochaKitchen.cs">PochaKitchen</a>이 주문과 조작을 연결하고, <a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Business/KitchenStock.cs">KitchenStock</a>은 음식의 위치와 남은 조리 시간을 관리합니다. 정상 판매 결과는 <a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Business/CookingStation.cs">CookingStation</a>에서 반영합니다.</td></tr>
<tr><td nowrap width="148">6.&nbsp;마감과&nbsp;취침</td><td>자정에 남은 주문을 마치고 결산한 뒤 집에서 취침</td><td><a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Core/Time/WorldClock.cs">WorldClock</a> → <a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Session/GameSessionState.cs">GameSessionState</a> → <a href="https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Gameplay/Business/CookingStation.cs">CookingStation</a> 순으로 신규 접수 종료와 결산을 처리합니다. 취침 완료 뒤 06:00에 새 영업일을 시작합니다.</td></tr>
</tbody>
</table>

## 경계에서 확인한 결과

- **마감 화면:** 원형 선택창이 열린 채 자정이 되면 결산이 생성돼도 화면이 열리지 않는 증상을 재현했습니다. 수정 후 Unity 편집 모드에서 수동, 자동 마감과 판매 0/1건의 결산을 확인했습니다. 결산을 닫은 뒤 중복 표시나 추가 보상이 발생하지 않았습니다.
- **야외 예약:** Unity 편집 모드에서 예약마다 재료를 한 번 차감하고, 화로별 한도, 재고 부족, 저장 복원, 마감 환불을 확인했습니다. 완성 진열은 다음 영업으로 이월합니다.
- **통합 검수:** 위 검사는 격리 조건을 사용했습니다. 최신 앱에서 실제 손님 판매, 화면 전환, 앱 종료 후 복귀까지 이어지는 결과는 [검증 현황](Validation-and-Status)에서 구분해 확인할 수 있습니다.

## 공개 구조도와 검증 기록

- [첫 영업일 구조도](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Architecture/Scene_Flow.md#첫-영업일의-게임-진행)에서 지역 전환과 영업 상태를 연결하는 컴포넌트를 확인할 수 있습니다.
- [첫 영업일 흐름과 튜토리얼 생략 검증](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Test/Logs/2026-11-23_first-day-flow.md)은 Editor에서 확인한 개점, 결산, 생략 조건을 기록합니다. 이 로그의 전체 플레이와 Android 터치 검증은 미실행입니다.
- [마감과 야시장 화로 검증](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Test/Logs/2026-11-21_pocha-close-and-outdoor-queue.md)은 마감 결산과 화로 예약, 재료 반환을 격리 검사한 기록입니다.

[코어 루프와 영업](Core-Loop-and-Business) | [원본, 검증 공개 현황](Public-Source-Index)


다음 문서 | [공개 소스와 검증 기록](https://github.com/mjoon31/ham-pocha/wiki/Public-Source-Index)
