<div align="center">

# 🐹 햄포차 · HAM POCHA

### 숲에서 모은 재료가, 포차의 한 끼가 되기까지

**탐험 · 직접 조리 · 서빙 · 포차 성장**

Unity 2022.3.62f3 · C# · URP · Android · 싱글 플레이

[🎮 게임 살펴보기](https://github.com/mjoon31/ham-pocha/wiki/Game-Overview)　[🤖 AI 협업 과정과 주요 사례](https://github.com/mjoon31/ham-pocha/wiki/AI-Collaboration)　[⚙️ 개발 자동화](https://github.com/mjoon31/ham-pocha/wiki/AI-Automation)

</div>

---

## 프로젝트 소개

귀여운 햄스터가 숲에서 재료를 모으고, 실내 포차에서 직접 요리와 서빙을 하며 가게를 키워가는 3D 게임입니다. 성장하면 야외 꼬치 영업과 새로운 숲을 열고, 집의 가구도 직접 배치할 수 있습니다.

**1인 개발자가 게임 방향과 범위, 결과의 채택을 결정하고 AI를 조사·구현·검증·반복 작업 도구 제작에 활용합니다.** 이 위키는 게임 시스템과 함께 그 작업 과정, 수정 사례, 자동화의 실제 적용 범위를 소개합니다.

> 🗓️ **2026-11-21 개발 작업본 반영**<br>
> 현재 비공개 프로젝트의 코드·기획·검증 기록을 확인해 요약했습니다. 진행 중인 변경을 포함하므로 공개 저장소의 마지막 커밋이나 배포 APK와 동일한 상태를 뜻하지 않습니다.

## 한눈에 보는 플레이

~~~mermaid
flowchart LR
    A["🌳 탐험·수집"] --> B["🧊 재료 입고"]
    B --> C["🍳 주문·조리"]
    C --> D["🍽️ 서빙·판매"]
    D --> E["✨ 성장·확장"]
    E --> A
~~~

## 문서 둘러보기

<table width="100%">
<thead><tr><th width="190">분&#8288;야</th><th width="690">주&#8288;요 내&#8288;용</th></tr></thead>
<tbody>
<tr><td>🎮&nbsp;게&#8288;임&nbsp;기&#8288;획</td><td><a href="https://github.com/mjoon31/ham-pocha/wiki/Game-Overview">게&#8288;임 개&#8288;요</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/Core-Loop-and-Business">코&#8288;어 루&#8288;프&#8288;와 영&#8288;업</a><br><a href="https://github.com/mjoon31/ham-pocha/wiki/World-and-Progression">월&#8288;드&#8288;와 성&#8288;장</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/Content-and-Balance">메&#8288;뉴&#8288;와 데&#8288;이&#8288;터</a></td></tr>
<tr><td>🏗️&nbsp;시&#8288;스&#8288;템&nbsp;설&#8288;계</td><td><a href="https://github.com/mjoon31/ham-pocha/wiki/System-Architecture">시스템 아키텍처</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/Script-Connections">스크립트 연결 구조</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/Save-and-Account">저장과 계정</a><br><a href="https://github.com/mjoon31/ham-pocha/wiki/First-Business-Day">첫 영업일: 채집부터 결산까지</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/Public-Source-Index">공개 소스와 검증 기록</a></td></tr>
<tr><td>🎨&nbsp;표&#8288;현&#8288;과&nbsp;조&#8288;작</td><td><a href="https://github.com/mjoon31/ham-pocha/wiki/Art-and-UI">아&#8288;트&#8288;와 UI</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/Animation-and-Audio">애&#8288;니&#8288;메&#8288;이&#8288;션&#8288;과 사&#8288;운&#8288;드</a></td></tr>
<tr><td>🤖&nbsp;AI&nbsp;협&#8288;업</td><td><a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Workflow">역&#8288;할&#8288;과 개&#8288;발 프&#8288;로&#8288;세&#8288;스</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Implementation-Management">구&#8288;현·변&#8288;경 관&#8288;리</a><br><a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Editor-Tools">에&#8288;디&#8288;터 도&#8288;구</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Automation">공&#8288;개 동&#8288;기&#8288;화 자&#8288;동&#8288;화</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/AI-Feedback-Cases">피&#8288;드&#8288;백&#8288;과 수&#8288;정 사&#8288;례</a></td></tr>
<tr><td>🔎&nbsp;진&#8288;행&nbsp;현&#8288;황</td><td><a href="https://github.com/mjoon31/ham-pocha/wiki/Validation-and-Status">확&#8288;인&#8288;된 검&#8288;증 결&#8288;과</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/Troubleshooting">트&#8288;러&#8288;블&#8288;슈&#8288;팅</a> · <a href="https://github.com/mjoon31/ham-pocha/wiki/Remaining-Work">남&#8288;은 개&#8288;발</a></td></tr>
</tbody>
</table>

## AI를 활용한 작업

- **방향을 정하는 과정:** 조사 결과와 대안을 정리하고, 개발자가 선택한 규칙을 기획·구현·검증에 연결합니다.
- **반복 작업을 줄이는 도구:** 저장 ID 부여, 프리팹 격자 배치, 조리 데이터 연결 검사, 모션 미리보기를 프로젝트 도구로 관리합니다.
- **실패를 추적하는 검증:** 비활성 객체 복원 오류와 가격 반올림 오류를 재현 조건·수정·재검사 결과로 남깁니다.
- **공개 기록 자동화:** 승인된 파일과 개발 기록을 선별해 공개 저장소로 동기화하고, 경로·권한 오류도 별도 원인으로 구분합니다.

## 현재 확인할 점

최신 실내외 영업, 하루 시간, 가구 창고와 계정 복귀 흐름은 **최신 Android 빌드의 통합 검증이 남아 있습니다.** 과거 실기기 통과와 최근 격리 검사 결과는 [검증 현황](https://github.com/mjoon31/ham-pocha/wiki/Validation-and-Status)에서 조건별로 구분합니다.

[📂 공개 저장소](https://github.com/mjoon31/ham-pocha) · [🐛 GitHub Issues](https://github.com/mjoon31/ham-pocha/issues) · [📚 전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)
