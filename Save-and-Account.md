[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 저장과 계정

> 개발 및 아키텍처

계정에 따른 저장 상태와 기기 전환 시 복원 경로를 살펴봅니다.
## 진행을 이어가는 구조

로컬 진행 저장과 Firebase 계정, 클라우드 복원을 연결합니다. 게스트와 Google 계정, 로그아웃, 전환, 취소, 오프라인 복귀와 다른 기기에서 이어하기를 구분해 다룹니다.

최근 변경에서는 공유 냉장고, 실내 조리, 음식 보관, 야외 메뉴, 재고, 하루 시간, 가구 배치, 창고처럼 새로 추가된 진행 상태의 보존이 중요해졌습니다.

## 안정적인 씬 객체 식별

씬 배치 객체는 저장 ID로 연결합니다. 누락된 ID를 채우는 작업과 복제된 객체에 새 ID를 부여하는 작업을 분리해, 기존 진행이 가리키는 대상을 불필요하게 바꾸지 않습니다.

공개된 [SaveId](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Data/SaveId.cs)와 [SaveIdSetup](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Editor/SaveIdSetup.cs)에서 이 연결과 에디터 도구를 확인할 수 있습니다.

## 최근 복원 문제와 수정

비활성 테이블은 초기화가 실행되지 않은 상태로 복원 경로에 들어가 예외를 냈습니다. AI가 복원 전에 필요한 참조를 준비하도록 수정하고, 이후 초기화가 복원 상태를 다시 지우지 않도록 보호했습니다.

11월 19일 기록에서 격리 EditMode 8개와 실제 씬의 테이블 16개를 대상으로 한 메모리 캡처, 복원 검사가 통과했습니다. 원래 계정으로 계속하기와 최신 Android 재현은 남아 있습니다. [수정 과정 보기](AI-Feedback-Cases)

## 현재 확인 범위

<table>
<thead><tr><th>구분</th><th>기록된 상태</th><th>현재 후속</th></tr></thead>
<tbody>
<tr><td>로컬 저장</td><td>이전 빌드의 개발자 실기기 복원 확인</td><td>최신 영업, 가구 변경 포함 복원</td></tr>
<tr><td>계정, 클라우드</td><td>이전 두 기기 세션 흐름 확인</td><td>계정 전환, 오프라인, 마지막 업로드 재검증</td></tr>
<tr><td>업데이트 호환</td><td>기존 자료형, 객체 ID를 고려한 복원 경로</td><td>신규 설치와 기존 APK 위 업데이트 비교</td></tr>
<tr><td>중단, 재진입</td><td>상태별 보존 검사 범위 정리</td><td>조리, 운반, 판매 도중 중단 후 손실, 중복 확인</td></tr>
</tbody>
</table>

[저장 ID, 마이그레이션 이슈](https://github.com/mjoon31/ham-pocha/issues/6) | [계정 전환 이슈](https://github.com/mjoon31/ham-pocha/issues/13) | [클라우드 기본 검증 이력](https://github.com/mjoon31/ham-pocha/issues/5)


다음 문서 | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)
