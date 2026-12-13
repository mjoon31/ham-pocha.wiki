[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 메뉴와 데이터

> 게임 기획

메뉴 성장과 해금 조건을 영업 중 유저가 내리는 선택에 연결합니다.

<p><br></p>

<p><br></p>

## 실내 메뉴

<div><br></div>

각 레시피는 표시된 재료를 한 개씩 사용합니다. 실내 3재료 메뉴의 조리 시간은 현재 8초입니다.

<table>
<thead><tr><th>메뉴</th><th>필요 재료</th></tr></thead>
<tbody>
<tr><td>당근 수프</td><td>당근</td></tr>
<tr><td>바삭 토스트</td><td>빵</td></tr>
<tr><td>당근 샌드위치</td><td>당근, 빵</td></tr>
<tr><td>토마토 빵피자</td><td>토마토, 빵</td></tr>
<tr><td>고기 타코</td><td>고기, 토마토</td></tr>
<tr><td>옥수수 샐러드</td><td>옥수수, 양상추, 당근</td></tr>
<tr><td>고기 버거</td><td>고기, 빵, 양상추</td></tr>
</tbody>
</table>

<p><br></p>

<p><br></p>

## 야외 꼬치

<div><br></div>

<table>
<thead><tr><th>메뉴</th><th>재료</th><th>판매가</th><th>조리</th></tr></thead>
<tbody>
<tr><td>구운 버섯 꼬치</td><td>버섯</td><td>120골드</td><td>4초</td></tr>
<tr><td>통새우 꼬치</td><td>새우</td><td>150골드</td><td>4초</td></tr>
<tr><td>파프리카 소시지 꼬치</td><td>파프리카, 소시지</td><td>220골드</td><td>6초</td></tr>
<tr><td>구운 채소 꼬치</td><td>양파, 파프리카</td><td>190골드</td><td>6초</td></tr>
<tr><td>새우 소시지 꼬치</td><td>새우, 소시지</td><td>240골드</td><td>6초</td></tr>
</tbody>
</table>

모든 야외 메뉴는 재료별 한 개를 사용하고 판매 XP는 1입니다.<br>
업데이트 전에 만든 음식은 기존 음식, 가격으로 먼저 판매하도록 호환 경로를 둡니다.

<p><br></p>

<p><br></p>

## 데이터와 실행 책임

<div><br></div>

레시피, 성장, 야외 메뉴의 수치와 프리팹, 아이콘 참조를 데이터로 관리하고, 조리, 판매, UI에서 이를 사용합니다.<br>
재료 소모량과 조리 시간, 판매 보상은 메뉴 데이터를 기준으로 처리합니다.

<table>
<thead><tr><th>구성</th><th>관리 대상</th><th>연결되는 기능</th></tr></thead>
<tbody>
<tr><td><code>RecipeData</code></td><td>실내 레시피와 표시 자료</td><td>메뉴 선택, 조리, 주문</td></tr>
<tr><td><code>ContentCatalog</code></td><td>메뉴, 성장 기준</td><td>해금, 가격, 강화 미리보기</td></tr>
<tr><td><code>OutdoorMenu</code></td><td>야외 꼬치 5종의 자료</td><td>화로, 진열, 구매</td></tr>
<tr><td>성장 가격 계산</td><td>5골드 단위 실내 판매가</td><td>성장 UI, 신규 주문 보상</td></tr>
</tbody>
</table>

다음 문서 | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)
