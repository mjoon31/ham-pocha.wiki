[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 확인된 검증 결과

> 진행 현황

출시 준비 중 | 공개 Android 검수 기록 2026.11.23~11.24 | code37 야시장 임시 해금, code47 업데이트와 앱 진입
## 결과를 읽는 방법

아래는 기존 개발 기록의 요약입니다. 이번 위키 작성에서 게임 검사나 Android 빌드를 새로 실행하지 않았습니다. **실행자, 날짜, 환경, 검사 대상을 함께 읽어야 하며, 특정 검사 통과를 전체 게임 완료로 확대하지 않습니다.**

## 최근 작업본의 검사

<table>
<thead><tr><th>기록일</th><th>대상, 환경</th><th>기록된 결과</th><th>남은 범위</th></tr></thead>
<tbody>
<tr><td>11월 19일</td><td>AI, 저장 복원<br>격리 EditMode와 씬 객체</td><td>8개 검사 PASS<br>테이블 16개 메모리 캡처, 복원 PASS</td><td>실제 계정 계속하기, 최신 Android</td></tr>
<tr><td>11월 20일</td><td>AI, 시간, 세션 코드<br>격리 컴파일, 합성 데이터</td><td>후속 회차에서 시간, 세션 29개 PASS<br>음식 정리, 손실 규칙 13개 PASS</td><td>실제 주민, 야간 숲, 수면, 결산 연동</td></tr>
<tr><td>11월 21일</td><td>AI, 야외 해금, 주민 일정</td><td>별도 C# 컴파일 PASS<br>Lv.5, 5,000골드 에셋 정적 확인 PASS</td><td>구매 경계, 기존 저장, 실제 귀가, 외출</td></tr>
<tr><td>11월 21일</td><td>AI, 미니맵<br>Unity EditMode 프리뷰</td><td>지역별 렌더, 표시, 참조 검사 PASS</td><td>정상 플레이, 터치, 화면비, 장시간 성능</td></tr>
</tbody>
</table>

시간, 세션 검사와 음식 정리 검사는 서로 다른 대상을 확인한 결과입니다. Unity 배치 복원 검사는 한 시도에서 라이선스 연결 단계에 종료되어 **NOT RUN**으로 남았습니다. 다른 날짜의 EditMode 통과와 구분합니다.

11월 21일 마감, 야외 예약 검증에서는 결산 화면 누락을 재현하고, 수정 후 편집 모드에서 결산 표시와 예약, 재고 경계를 확인했습니다. [첫 영업일의 검증 범위](First-Business-Day)

## 11월 23~24일 Android 검증 범위

| 빌드 | 확인한 범위 |
| --- | --- |
| 0.7.0 / code37 | Galaxy S22의 임시 콘텐츠 시험에서 야시장 꼬치 조리, 구매와 마감 결산을 확인했습니다. |
| 0.7.0 / code47 | Galaxy S26 Ultra에서 개발 빌드 업데이트와 앱 진입을 확인했습니다. |

code37의 야시장 시험은 임시 해금을 사용했습니다. 정상 진행에서 메뉴와 화로를 해금하기까지의 속도, 최신 빌드에서 첫날부터 결산과 재접속까지의 전체 흐름은 별도로 확인할 예정입니다.

## 이전 개발자 검수 이력

<table>
<thead><tr><th>확인된 이력</th><th>공개 기록</th><th>현재 해석</th></tr></thead>
<tbody>
<tr><td>기본 1배속 3일 핵심 루프 플레이</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/1">#1, PoC 검수</a></td><td>당시 흐름의 개발자 확인</td></tr>
<tr><td>UID별 로컬 저장, 실기기 복원</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/2">#2, 로컬 저장</a></td><td>당시 저장 기준의 확인</td></tr>
<tr><td>Android 두 기기 실행, 익명 인증</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/3">#3, 기기 검증</a></td><td>당시 빌드의 실행 기록</td></tr>
<tr><td>Google 로그인 빌드 오류, 취소 수정</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/4">#4, 로그인 수정</a></td><td>후속 계정 전환 검증과 구분</td></tr>
<tr><td>클라우드, 활성 기기 세션 기본 흐름</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/5">#5, 클라우드 저장</a></td><td>최근 영업, 계정 변경의 재검증 필요</td></tr>
</tbody>
</table>

## 최신 Android 통합 검증이 필요한 이유

실내외 영업, 하루 시간, 야간 전투와 주민 일정, 가구 창고, 계정 전환이 이어지는 과정에서는 개별 계산 검사만으로 확인할 수 없는 문제가 생길 수 있습니다. 최신 빌드 식별 후 신규 설치, 기존 앱 업데이트, 중단 복귀를 같은 조건에서 확인해야 합니다.

[남은 개발](Remaining-Work) | [성능 이슈](https://github.com/mjoon31/ham-pocha/issues/11) | [실내외 영업 검증](https://github.com/mjoon31/ham-pocha/issues/16)


다음 문서 | [트러블슈팅](https://github.com/mjoon31/ham-pocha/wiki/Troubleshooting)
