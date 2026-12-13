[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 트러블슈팅

> 진행 현황

개발 중 발생한 현상에서 실제 수정과 검증 기록으로 이동할 수 있습니다.

<p><br></p>

<p><br></p>

## 수정과 재검증을 연결하기

<div><br></div>

현재 추적 중인 문제와 이미 수정한 사례를 구분합니다.

<table>
<thead><tr><th>분야</th><th>문제와 현재 작업</th><th>연결</th></tr></thead>
<tbody>
<tr><td>저장 복원</td><td>비활성 객체 초기화 누락 수정, 최신 계정, 업데이트 복원 후속</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/6">#6</a> | <a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Feedback-Cases">수정 사례</a></td></tr>
<tr><td>정식 서비스</td><td>포차 실내 설비 사이 끼임 수정, 안전 위치로 이동하는 긴급 탈출 추가. 코드 114 실기기 검증 및 업데이트 게시 완료</td><td><a href="https://github.com/mjoon31/ham-pocha/wiki/Validation-and-Status#정식-서비스-긴급-패치--코드-114">긴급 패치와 검증</a></td></tr>
<tr><td>실내외 영업</td><td>공유 재고, 조리, 진열, 운반, 정산의 최신 동선 검증</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/16">#16</a></td></tr>
<tr><td>계정 전환</td><td>로그아웃, 게스트, Google 전환과 저장 복구</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/13">#13</a></td></tr>
<tr><td>성능</td><td>저장, 전환, UI의 긴 프레임과 최신 빌드 재측정</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/11">#11</a></td></tr>
<tr><td>월드, 주민</td><td>동선, 경계 정체와 현재 아트, 낮밤 표시 검수</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/7">#7</a> | <a href="https://github.com/mjoon31/ham-pocha/issues/15">#15</a></td></tr>
<tr><td>시간, 피로</td><td>회복, 수면, 복귀와 현재 시간 규칙의 연동</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/8">#8</a></td></tr>
<tr><td>첫 안내</td><td>튜토리얼 중단 복귀, 음식, 숲 해금</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/12">#12</a></td></tr>
<tr><td>공개 자동화</td><td>주소 생성 오류 수정과 외부 권한 문제 분리</td><td><a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Automation">실패, 보완 과정</a></td></tr>
</tbody>
</table>

<p><br></p>

<p><br></p>

## 기록할 때 남기는 내용

<div><br></div>

재현 조건과 기대, 실제 결과를 먼저 남깁니다.<br>
이어서 원인, 실제 수정, 검사 조건과 실행자, 재검사 결과를 연결합니다.<br>
같은 문직접 다시 나타나면 이전 실패를 지우지 않고 다음 회차로 이어갑니다.

[전체 공개 이슈](https://github.com/mjoon31/ham-pocha/issues) | [검증 현황](Validation-and-Status)


다음 문서 | [남은 개발과 서비스 준비](https://github.com/mjoon31/ham-pocha/wiki/Remaining-Work)
