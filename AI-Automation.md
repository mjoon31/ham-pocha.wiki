[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 공개 기록 동기화 자동화

> AI 협업과 개발 자동화

허용한 파일과 커밋만 공개 브랜치로 전달하는 과정을 자동화했습니다.

<p><br></p>

<p><br></p>

## 해결하려던 문제

<div><br></div>

비공개 프로젝트에서 개발한 코드와 기록 중 승인한 항목만 공개합니다.<br>
수동으로 파일을 복사할 때는 세 가지 위험이 있었습니다.

- 원본과 공개본의 기여 기록이나 커밋 단위가 달라질 수 있습니다.
- 내부 자료가 공개 대상에 섞일 수 있습니다.
- 같은 작업을 다시 실행하면 이력이 중복될 수 있습니다.

개발자가 공개 범위와 원본 기록 보존 방식을 결정하고, AI가 Git, Node.js 기반 동기화와 GitHub Actions 연동, 격리 테스트를 구현, 보완했습니다.

<p><br></p>

<p><br></p>

## 처리 흐름

<div><br></div>

~~~mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 340}}}%%
flowchart TD
    A["원본 작업, 변경 기록"] --> B["커밋안과 공개 대상<br/>검토"]
    B --> C["개발자 승인"]
    C --> D["원본 dev 반영"]
    D --> E["자동 검사와 대상<br/>선별"]
    E --> F["허용 파일, 기여,<br/>검증 기록 추출"]
    F --> G["공개 dev와 검수 이슈<br/>반영"]
    D --> H["원본 PR 검토"]
    H --> I["개발자 병합"]
    I --> J["공개 PR, main 연동"]
~~~

<p><br></p>

<p><br></p>

## 자동화에 넣은 경계

<div><br></div>

<table>
<thead><tr><th>처리</th><th>의도</th></tr></thead>
<tbody>
<tr><td>명시적 허용 목록</td><td>파일별 공개 범위를 확인하고 승인하지 않은 신규 자료를 제외합니다.</td></tr>
<tr><td>내용, 승인 대조</td><td>검토한 내용과 실제 커밋이 달라지면 중단합니다.</td></tr>
<tr><td>기록 보존</td><td>원본 커밋의 요청, 판단, 기여, 실패, 후속을 유지하고 민감 위치만 가립니다.</td></tr>
<tr><td>공개 부모 이력 사용</td><td>공개 저장소의 이력을 바탕으로 커밋해 비공개 Git 이력을 복제하지 않습니다.</td></tr>
<tr><td>중복, 충돌 검사</td><td>중간 실패 재시도에서 성공분을 중복 생성하지 않고, 공개 수동 변경을 덮어쓰지 않습니다.</td></tr>
<tr><td>PR 범위 검사</td><td>나중 작업을 앞선 PR에 끼워 넣지 않도록 대상 범위를 확인합니다.</td></tr>
</tbody>
</table>

같은 논리적 변경도 공개 대상 파일과 부모 이력이 달라 원본, 공개 커밋 SHA는 다를 수 있습니다.<br>
자동화는 원본 PR을 대신 승인, 병합하거나 빌드를 배포하는 역할까지 포함하지 않습니다.

<p><br></p>

<p><br></p>

## 실제 실패에서 보완한 점

<div><br></div>

첫 원격 실행에서는 격리 테스트가 통과했지만 저장소 메타데이터 요청이 404로 실패했습니다.<br>
원인은 저장소 주소 끝의 불필요한 슬래시였습니다.<br>
AI가 URL 생성 경로를 고치고 정확한 요청 주소를 검사하는 회귀 항목을 추가했습니다.

다음 권한 오류는 코드 오류와 구분해 개발자가 설정을 보완하도록 기록했습니다.<br>
따라서 로컬 테스트 통과와 실제 원격 전송 성공을 별도 상태로 남겼습니다.

2026년 11월 6일 URL 수정 후 격리 검사 21개가 통과했습니다.<br>
현재 공개 dev에는 실제 동기화된 커밋과 개발 이슈가 존재합니다.

<p><br></p>

<p><br></p>

## 결과 확인

<div><br></div>

[공개 dev 커밋](https://github.com/mjoon31/ham-pocha/commits/dev/) | [공개 이슈](https://github.com/mjoon31/ham-pocha/issues) | [동기화 절차 문서](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Git/Public_Sync_Workflow.md)

[당시 검사 기록](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Test/Logs/2026-11-06_public-sync.md) | [요청, 수정, 실패 이력](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Issue_Records/Records/IR-20261106-003_public-sync.md)

위 수치는 2026.11.06 공개 동기화 검사 기록에 해당합니다.<br>
최신 빌드의 게임 플레이 검증은 [검증 현황](Validation-and-Status)에서 확인할 수 있습니다.


다음 문서 | [AI 피드백과 수정 사례](https://github.com/mjoon31/ham-pocha/wiki/AI-Feedback-Cases)
