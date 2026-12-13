[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 확인된 검증 결과

> 진행 현황

2026.12.13 기준 | **1.2.0 (121) Google Play 스토어 배포 확인** | **Play 설치본 실기기 검수 완료** (개발자 확인)

## 프로덕션 업데이트 | 코드 121

- 마을 어디에서든 개점할 수 있습니다. 영업 중에도 집으로 이동할 수 있고 포차 직원이 업무를 시작하면 기존 해금·피로 조건으로 숲에 입장할 수 있습니다. 집과 숲에서 같은 영업을 이어가고 마감 정산을 확인할 수 있습니다.
- 포차 실내 주문 수락은 35초, 수락 후 서빙은 60초로 늘었습니다. 다른 기기의 진행을 이어받기 전에는 확인과 취소를 선택할 수 있습니다.
- 숲과 마을의 나무, 캐릭터, 몬스터와 채집물 그림자를 보정했습니다. 몬스터 그림자는 몸통 방향을 따라가며, code120과 비교해 가로와 세로를 30% 줄였습니다.

| 검증 및 게시 | 상태 |
| --- | --- |
| 개발자 내부 테스트 | **검증 완료** |
| Google Play 프로덕션 게시 | **게시 완료** (개발자 확인) |
| Google Play 스토어 배포 | **확인 완료** (개발자 확인) |
| Play 설치본 실기기 검수 | **검수 완료** (개발자 확인) |
| 보관 AAB 및 Unity | 매니페스트 1.2.0 (121), 번들 구조·서명 및 그림자 리소스 확인. 분리 컴파일 12건과 Unity 씬 9개·프리팹 3,398개 검사 통과. |

[코드 121 프로덕션 설치본 검수표](https://github.com/mjoon31/ham-pocha/blob/main/Docs/Test/Android_Test_Plan.md#코드-121-프로덕션-설치본-검수)

2026.12.13 기준 | **1.1.1 (114) 긴급 패치 업데이트 게시 완료** | **[실기기 검증완료]** (개발자 확인)

<p><br></p>

<p><br></p>

## 정식 서비스 긴급 패치 | 코드 114

<div><br></div>

첫 정식 출시 버전에서 냉장고와 음식 보관대 사이에 플레이어가 끼이는 문직접 제보됐습니다.<br>
틈을 막고 기존 설비 앞 통로를 확보했습니다.<br>
설정의 분홍색 **긴급 탈출** 버튼을 누르면 현재 지역의 안전한 위치로 이동하고 도착 위치를 저장합니다.<br>
이전 저장에서 끼인 채로 불러오는 경우의 복구도 확인했습니다.

| 검증 | 확인 내용 |
| --- | --- |
| Unity Editor | 정면 통로와 설비 조작, 기존 끼임 위치 복구, 지역별 도착과 저장 후 복원 확인. 씬 9개와 프리팹 3,398개 검사 통과. |
| Android AAB | 내부 버전 1.1.1 (114), 번들 구조 및 서명 무결성 검사 통과. |
| 실기기 및 업데이트 | 개발자 확인 기준 실기기 검증 완료, Google Play 긴급 패치 업데이트 게시 완료. |

[Google Play](https://play.google.com/store/apps/details?id=com.mjoon31.hampocha&hl=ko&gl=KR)

<p><br></p>

<p><br></p>

## 첫 정식 출시 | 코드 113

<div><br></div>

2026.12.12 Google Play 정식 출시 | **1.1.1 (113)** | Play 설치본 실기기 검수 완료(개발자 확인)

[코드 113 Android 실기기 검수표](https://github.com/mjoon31/ham-pocha/blob/main/Docs/Test/Android_Test_Plan.md#최신-조리-수정-실기기-검수)

<p><br></p>

<p><br></p>

## 결과를 읽는 방법

<div><br></div>

각 행의 날짜와 빌드는 그때 검사한 범위를 가리킵니다.<br>
12월 Editor 결과와 11월 Android 관찰은 실행 환경이 다릅니다.

<p><br></p>

<p><br></p>

## 11월 작업본의 검사

<div><br></div>

<table>
<thead><tr><th width="110">기록일</th><th>대상, 환경</th><th>기록된 결과</th><th>남은 범위</th><th>근거</th></tr></thead>
<tbody>
<tr><td nowrap width="110">11월&nbsp;19일</td><td>AI, 저장 복원<br>격리 EditMode와 씬 객체</td><td>8개 검사 PASS<br>테이블 16개 메모리 캡처, 복원 PASS</td><td>실제 계정 계속하기, 최신 Android</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/16">#16 비활성 테이블 복원</a>, <a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Feedback-Cases">8개 검사와 16개 테이블 요약</a></td></tr>
<tr><td nowrap width="110">11월&nbsp;20일</td><td>AI, 시간, 세션 코드<br>격리 컴파일, 합성 데이터</td><td>후속 회차에서 시간, 세션 29개 PASS<br>음식 정리, 손실 규칙 13개 PASS</td><td>실제 주민, 야간 숲, 수면, 결산 연동</td><td><a href="https://github.com/mjoon31/ham-pocha/blob/main/Docs/Test/Logs/2026-11-20_daily-gameplay.md">시간, 세션 합성 검사</a></td></tr>
<tr><td nowrap width="110">11월&nbsp;21일</td><td>AI, 야외 해금, 주민 일정</td><td>별도 C# 컴파일 PASS<br>당시 빌드의 야시장 개방 조건 확인(Lv.5, 5,000골드)</td><td>구매 경계, 기존 저장, 실제 귀가, 외출</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/16">#16 야외 해금 후속</a> (당시 일정 컴파일 로그 비공개)</td></tr>
<tr><td nowrap width="110">11월&nbsp;21일</td><td>AI, 미니맵<br>Unity EditMode 프리뷰</td><td>지역별 렌더, 표시, 참조 검사 PASS</td><td>정상 플레이, 터치, 화면비, 장시간 성능</td><td><a href="https://github.com/mjoon31/ham-pocha/wiki/Validation-and-Status/d1e2a4f208e2fc27f57026e41fdf9fae1bd3e162">11월 검수 요약</a>, 당시 EditMode 원본 비공개</td></tr>
</tbody>
</table>

시간, 세션 검사와 음식 정리 검사는 서로 다른 대상을 확인한 결과입니다.<br>
Unity 배치 복원 검사는 한 시도에서 라이선스 연결 단계에 종료되어 **NOT RUN**으로 남았습니다.<br>
다른 날짜의 EditMode 통과와 구분합니다.

11월 21일 마감, 야외 예약 검증에서는 결산 화면 누락을 재현하고, 수정 후 편집 모드에서 결산 표시와 예약, 재고 경계를 확인했습니다.<br>
[첫 영업일의 검증 범위](First-Business-Day)

<p><br></p>

<p><br></p>

## 11월 23~24일 Android 검증 범위

<div><br></div>

<table>
<thead><tr><th width="148">빌드</th><th>확인한 범위</th><th>근거</th></tr></thead>
<tbody>
<tr><td nowrap width="148">0.7.0&nbsp;/&nbsp;code37</td><td>Galaxy S22의 임시 콘텐츠 시험에서 야시장 꼬치 조리, 구매와 마감 결산을 확인했습니다.</td><td><a href="https://github.com/mjoon31/ham-pocha/wiki/Validation-and-Status/d1e2a4f208e2fc27f57026e41fdf9fae1bd3e162">11월 Android 검수 요약</a>, code37 개별 로그 비공개</td></tr>
<tr><td nowrap width="148">0.7.0&nbsp;/&nbsp;code47</td><td>Galaxy S26 Ultra에서 개발 빌드 업데이트와 앱 진입을 확인했습니다.</td><td><a href="https://github.com/mjoon31/ham-pocha/wiki/Validation-and-Status/d1e2a4f208e2fc27f57026e41fdf9fae1bd3e162">11월 Android 검수 요약</a>, code47 개별 로그 비공개</td></tr>
</tbody>
</table>

code37에서는 야시장을 임시 해금한 상태로 조리, 구매, 마감 결산을 시험했습니다.

<p><br></p>

<p><br></p>

## 12월 2일 공개된 후속 검사

<div><br></div>

| 환경 | 대상과 확인 결과 | 남은 범위 | 근거 |
| --- | --- | --- | --- |
| Unity Editor, 합성 저장 | 수급과 성장 경계, 피로, v19/v20 저장 호환 검사 통과 | 장기 Play, 실계정, 광고 SDK, Android | [밸런스 검수 #20](https://github.com/mjoon31/ham-pocha/issues/20) |
| Unity Editor, Roslyn | 전처리 4개 구성 비교, 재컴파일과 도메인 리로드, Console 오류 0건 | 실제 도구 조작, Play, Android | [코드 정리 검사 #21](https://github.com/mjoon31/ham-pocha/issues/21) |

<p><br></p>

<p><br></p>

## 이전 개발자 검수 이력

<div><br></div>

<table>
<thead><tr><th>확인된 이력</th><th>공개 기록</th><th>현재 해석</th></tr></thead>
<tbody>
<tr><td>기본 1배속 3일 핵심 루프 플레이</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/1">#1, PoC 검수</a></td><td>당시 흐름의 개발자 확인</td></tr>
<tr><td>UID별 로컬 저장, 실기기 복원</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/2">#2, 로컬 저장</a></td><td>당시 저장 기준의 확인</td></tr>
<tr><td>Android 두 기기 실행, 익명 인증</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/3">#3, 기기 검증</a></td><td>당시 빌드의 실행 기록</td></tr>
<tr><td>Google 로그인 빌드 오류, 취소 수정</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/4">#4, 로그인 수정</a></td><td>후속 계정 전환 검증과 구분</td></tr>
<tr><td>클라우드, 활성 기기 세션 기본 흐름</td><td><a href="https://github.com/mjoon31/ham-pocha/issues/5">#5, 클라우드 저장</a></td><td>—</td></tr>
</tbody>
</table>

[남은 개발](Remaining-Work) | [성능 이슈](https://github.com/mjoon31/ham-pocha/issues/11) | [실내외 영업 검증](https://github.com/mjoon31/ham-pocha/issues/16)


다음 문서 | [트러블슈팅](https://github.com/mjoon31/ham-pocha/wiki/Troubleshooting)
