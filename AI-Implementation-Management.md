[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# AI 구현과 변경 관리

> AI 협업과 개발 자동화

기능을 요청할 때 유지해야 할 동작과 완료 조건을 명시하고 변경 결과를 검수합니다.

<p><br></p>

<p><br></p>

## AI에 맡기는 작업을 구체화하기

<div><br></div>

작업 입력에는 원하는 결과와 현재 증상, 이미 확정한 규칙, 수정 대상, 실행할 검사를 포함합니다.<br>
AI는 기존 구현과 변경 중인 파일을 먼저 확인하고 작은 범위로 수정합니다.<br>
게임 방향을 바꾸는 새 기능과 단순 구현 세부를 구분해 관리합니다.

예를 들어 “야외 영업을 개선”한다는 요청은 현재 메뉴, 공유 냉장고, 화로, 진열, 구매 정산, 기존 저장의 연결로 풀어봅니다.<br>
야외 영업 작업은 메뉴 표시, 재료 차감, 판매 정산, 저장 복원을 나눠 검수합니다.

<p><br></p>

<p><br></p>

## 기여를 구분하는 기록

<div><br></div>

커밋은 변경 내용과 함께 **요청, 제안, 개발자 판단, 개발자 직접 작업, 실제 수정, AI 작업, 검증, 후속**을 남깁니다.<br>
Git 계정의 작성자와 실제 작업 기여는 별도로 설명합니다.

<table>
<thead><tr><th>표기</th><th>의미</th></tr></thead>
<tbody>
<tr><td>[ai]</td><td>AI가 제안, 수행한 작업</td></tr>
<tr><td>[directed]</td><td>개발자 지시에 따라 AI가 수행한 작업</td></tr>
<tr><td>[manual]</td><td>개발자가 직접 수행한 작업</td></tr>
<tr><td>[mixed]</td><td>개발자와 AI가 함께 수행한 작업</td></tr>
<tr><td>[review]</td><td>검토, 검수 성격의 작업</td></tr>
</tbody>
</table>

실제 적용에서는 연결된 요청과 변경 기록을 대조해 태그와 본문을 정합니다.<br>
“개발자가 요청했다”와 “개발자가 직접 코드를 수정했다”를 같은 기여로 쓰지 않습니다.

<p><br></p>

<p><br></p>

## 같은 문제의 이력을 유지하기

<div><br></div>

문직접 재발하거나 재검수에서 실패하면 같은 이슈 기록의 다음 회차에 누적합니다.<br>
원래 실패와 첫 제안, 개발자의 지적, 바뀐 수정, 재검사 결과를 보존합니다.

**요청 → AI 제안 → 개발자 결정 → 실제 수정 → 검사 → 피드백 → 다음 회차**를 연결하므로, 최종 결과뿐 아니라 왜 방법이 달라졌는지도 확인할 수 있습니다.

<p><br></p>

<p><br></p>

## 검사와 최종 판단을 구분하기

<div><br></div>

- **PASS** — 명시한 조건과 대상에서 검사를 통과했습니다.
- **FAIL** — 기대와 달랐던 결과를 재현 조건과 함께 남깁니다.
- **NOT RUN** — 실행하지 못한 검사와 필요한 환경, 다음 확인 범위를 적습니다.

정적 확인, 격리 C# 검사, Unity EditMode, 실제 플레이, Android 실기기를 구분합니다.<br>
AI가 통과한 검사를 보고해도 개발자 최종 수락을 대신 기록하지 않습니다.

[공개 커밋 양식](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Git/Commit_Template.md) | [개발 기록 규칙](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Rules/Development_Records_Rules.md) | [이슈 기록 구조](https://github.com/mjoon31/ham-pocha/blob/dev/Docs/Issue_Records/README.md)


다음 문서 | [AI와 만든 에디터 도구](https://github.com/mjoon31/ham-pocha/wiki/AI-Editor-Tools)
