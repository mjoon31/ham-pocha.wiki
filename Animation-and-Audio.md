[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 애니메이션과 사운드

> 아트 및 에셋

이동과 조리 동작이 바뀌는 순간을 애니메이션과 소리로 전달합니다.

<p><br></p>

<p><br></p>

## 캐릭터의 동작

<div><br></div>

걷기, 달리기, 주민의 이동, 식사, 대기, 짜증, 숲 몬스터의 이동, 공격 예고, 피격 표현을 상황별로 연결합니다.<br>
캐릭터 크기와 야외 테이블 착석 위치를 함께 조정해 몸체, 의자, 음식의 위치가 맞도록 합니다.

<table>
<thead><tr><th>표현</th><th>주요 구성</th><th>검수 내용</th></tr></thead>
<tbody>
<tr><td>이동, 포즈</td><td>PoseMotion, RunDust</td><td>걷기, 달리기의 속도와 발 움직임, 이동 먼지</td></tr>
<tr><td>주민 반응</td><td>NpcMotor, AngryFur</td><td>이동, 대기, 짜증과 영업 상태의 연결</td></tr>
<tr><td>전투 표현</td><td>MonsterMotion,<br>MonsterAttackWarning, HitFlash</td><td>야간 공격 예고와 피격 피드백</td></tr>
<tr><td>보조 움직임</td><td>CoatMotion</td><td>이동 중 부가 동작의 과장 정도</td></tr>
</tbody>
</table>

<p><br></p>

<p><br></p>

## 미리보기로 피드백 반복

<div><br></div>

AnimationPreview 씬의 PosePreview에서 햄스터와 숲 몬스터 4종의 동작, 야간 공격과 전투 효과음을 확인합니다.<br>
동작을 따로 비교한 뒤 실제 마을, 숲에서 이동 속도, 좌석 높이, 상호작용과 어울리는지 다시 봅니다.

<p><br></p>

<p><br></p>

## 사운드

<div><br></div>

최근 변경은 잔디 발소리, 달리기, 손님 짜증과 전투 효과음의 상황 연결을 포함합니다.<br>
지역, 영업 상황의 BGM 전환과 앱 복귀 후 음량도 검수 범위입니다.

[AI 에디터 도구](AI-Editor-Tools) | [남은 개발과 통합 검증](Remaining-Work)


[플레이 영상에서 동작 확인](https://mjoon31.github.io/mjoon31/projects/ham-pocha/#gameplay)

다음 문서 | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)
