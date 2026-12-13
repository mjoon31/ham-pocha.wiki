[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# AI와 만든 에디터 도구

> AI 협업과 개발 자동화

여러 프리팹을 한 번에 등록할 때 중복 등록과 기존 설정 변경을 확인합니다.

<p><br></p>

<p><br></p>

## 반복 작업을 프로젝트 도구로 남기기

<div><br></div>

AI 활용은 코드 생성에서 끝나지 않습니다.<br>
반복되는 씬 배치, 객체 식별, 참조 검사, 모션 확인을 에디터 도구로 만들고, 개발자와 AI가 같은 진입점과 제약을 확인해 사용합니다.

<table>
<thead><tr><th>도구</th><th>사용 목적</th><th>확인할 범위</th></tr></thead>
<tbody>
<tr><td><code>SaveIdSetup</code></td><td>누락 저장 ID 부여와 선택 복제 객체의 새 ID 부여</td><td>기존 ID 보존, 변경 대상과 Undo, 별도 씬 저장</td></tr>
<tr><td><code>PrefabPlacement</code></td><td>프리팹 격자 배치, 이동, 회전과 형상 미리보기</td><td>현재 지역 격자, 점유, 진입 동선, Undo</td></tr>
<tr><td><code>PlacementRegistration</code></td><td>점유 칸과 바닥 기준점 계산, 등록</td><td>검수 후 개별, 일괄 등록</td></tr>
<tr><td><code>PlacementChecks</code></td><td>선택 객체의 연결과 배치 검사</td><td>보행 연결, 숲 관문, 집 배치 대조</td></tr>
<tr><td><code>CookingContentChecks</code></td><td>레시피, 야외 메뉴 참조 검사</td><td>현행 카탈로그와 프리팹, 아이콘 연결</td></tr>
<tr><td><code>PosePreview</code></td><td>햄스터와 몬스터 동작, 효과음 비교</td><td>미리보기 후 실제 장면 재검수</td></tr>
<tr><td><code>ToonPropBuilder</code></td><td>소품, 음식의 카툰 표현 적용</td><td>팔레트, 명암, 그림자, 가림 처리</td></tr>
</tbody>
</table>

<p><br></p>

<p><br></p>

## 공개 사례: 저장 ID 도구

<div><br></div>

씬에 객체를 복제하면 저장 연결 ID가 겹치거나 비어 있을 수 있습니다.<br>
SaveIdSetup은 다음 두 작업을 나눕니다.

1. **현재 씬의 누락 ID 채우기** — 이미 있는 ID는 유지합니다.
2. **선택한 복제 객체에 새 ID 부여** — 실제로 선택한 대상을 새 객체로 등록합니다.

Undo와 변경 표시를 제공하며 씬을 자동 저장하지 않습니다.

11월 15일 기록에서 105개 대상의 ID가 서로 다르고, 이미 부여된 ID의 재발급이 없음을 확인했습니다.

[도구 소스](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Editor/SaveIdSetup.cs) | [SaveId 소스](https://github.com/mjoon31/ham-pocha/blob/dev/Assets/02_Scripts/Data/SaveId.cs) | [공개 사용 안내](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Editor_Tools/SaveIdSetup.md)

두 원본 파일과 사용 안내의 공개 위치, 실행에 필요한 씬 의존성은 [공개 소스와 검증 기록](Public-Source-Index)에도 정리했습니다.

<p><br></p>

<p><br></p>

## 도구를 재사용하는 절차

<div><br></div>

1. 기존 도구의 사용 안내를 읽습니다.
2. 도구의 전제와 현재 기획이 맞는지 확인합니다.
3. 변경 대상, 저장 범위와 Undo로 되돌릴 범위를 확인합니다.
4. 도구를 실행합니다.
5. 변경 결과가 실제 게임에 연결됐는지 검수합니다.

예전 포차 배치나 과거 판매 규칙을 전제로 만든 도구는 현재 기획과 비교한 후 사용합니다.<br>
같은 기능의 임시 메뉴를 계속 추가하는 대신 기존 도구와 안내를 함께 갱신합니다.

위 도구 목록은 현재 프로젝트의 구현 요약입니다.

[격자 등록 검사 | 신규 3개, 재실행 추가 0개, Undo](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Test/Logs/2026-11-21_grid-registration.md)

다음 문서 | [공개 기록 동기화 자동화](https://github.com/mjoon31/ham-pocha/wiki/AI-Automation)
