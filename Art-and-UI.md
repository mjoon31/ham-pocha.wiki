[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 아트와 UI

> 아트 및 에셋

계절 숲의 색, 조리 대상과 영업 HUD가 작은 화면에서 어떤 정보를 전달하는지 살펴봅니다.

<p><br></p>

<p><br></p>

## 시각 방향

<div><br></div>

2등신 햄스터, 낮은 폴리곤의 소품과 음식, URP 기반 카툰 명암으로 마을과 포차의 분위기를 맞춥니다.<br>
계절 숲은 수관, 풀, 바닥의 색으로 구분하고, 재료, 음식은 월드 프리팹과 UI 아이콘의 연결을 함께 관리합니다.

- **봄** — 분홍 수관과 밝은 초록 바닥
- **여름** — 기본 녹색 팔레트
- **가을** — 은행잎색, 붉은 단풍과 따뜻한 바닥
- **겨울** — 수관 위의 눈과 눈 덮인 바닥

건물, 나무가 플레이어와 상호작용 대상을 가릴 때의 표시, 그림자, 이동 가능 구역을 외형과 함께 검수합니다.

<p><br></p>

<p><br></p>

## 영업 HUD와 조작

<div><br></div>

실내외 영업 화면에는 시계와 개점 상태가 표시됩니다.<br>
손님이나 설비에 다가가 주문을 받거나 조리할 수 있습니다.

포차 입장과 개점은 별도입니다.<br>
포차 안이나 마을의 HUD 영업 버튼으로 문을 열고 닫습니다.<br>
손님 대기 경고, 판매 연출, 마감 잔여 주문과 결산 표시는 현재 실기기 검수 범위입니다.

<p><br></p>

<p><br></p>

### 실내 주문과 조리대

주문을 받기 전에는 손님 머리 위에 느낌표가 뜹니다.<br>
주문을 받으면 같은 위치에 음식 아이콘과 남은 시간이 표시됩니다.<br>
이전의 화면 한쪽 주문 카드는 제거했습니다.

조리대에서 메뉴를 고르면 화구 위 음식 아이콘 아래에 아직 넣어야 할 재료와 수량이 뜹니다.<br>
한 개가 필요할 때도 ‘×1’을 표시합니다.<br>
재료를 넣으면 필요한 수량이 줄고, 다 넣은 재료의 아이콘은 사라집니다.<br>
회수한 재료는 다시 표시하며, 조리가 시작되면 재료 줄을 숨깁니다.

![손님 머리 위 주문과 남은 시간](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/gameplay/customer-orders.jpg)

![조리대마다 다른 메뉴와 필요한 재료 수량](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/gameplay/cooker-ingredients.jpg)

<p><br></p>

<p><br></p>

### 야시장 화로

화로의 큰 아이콘과 타이머는 현재 굽는 꼬치를 보여줍니다.<br>
아래의 작은 아이콘과 ‘진열 대기 ×N’은 이미 익은 꼬치의 메뉴와 수량을 보여줍니다.<br>
두 메뉴가 다르면 서로 다른 아이콘이 표시됩니다.<br>
진열대가 가득 차면 ‘진열대 가득 참 ×N’으로 바뀌고, 대기 수량이 0이 되면 작은 아이콘과 문구가 사라집니다.

![화로의 현재 조리 메뉴와 별도로 표시되는 진열 대기 꼬치](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/gameplay/market-grill-display-queue.jpg)

화로의 진열 간격과 마감 규칙은 영업 문서에서 확인할 수 있습니다. [코어 루프와 영업](Core-Loop-and-Business)

<p><br></p>

<p><br></p>

## 미니맵

<div><br></div>

지역별 지형, 오브젝트, 길의 표시를 조정하고, 마을과 숲의 외곽 장식까지 지도 색과 방향이 맞는지 확인합니다.<br>
11월 21일에는 초기화 순서로 인한 첫 검사 실패와 나무 경로 누락을 수정해 재검사했습니다.

Unity Editor에서 지역별 미니맵 렌더와 참조 연결을 검사했습니다. [검증 현황](Validation-and-Status)

<p><br></p>

<p><br></p>

## 제작과 검수에 쓰는 도구

<div><br></div>

ToonPropBuilder로 팔레트, 카툰 명암을 적용하고, PrefabPlacement로 격자 배치와 형상 미리보기를 사용합니다.<br>
PlacementRegistration은 점유 칸, 바닥 기준점 등록을 보조합니다.<br>
도구의 자동 결과도 실제 외형, 충돌, 보행과 함께 검토합니다.

[AI 에디터 도구](AI-Editor-Tools) | [월드 관련 이슈](https://github.com/mjoon31/ham-pocha/issues/15)


다음 문서 | [애니메이션과 사운드](https://github.com/mjoon31/ham-pocha/wiki/Animation-and-Audio)
