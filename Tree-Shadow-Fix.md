[홈](https://github.com/mjoon31/ham-pocha/wiki/Home) | [전체 목차](https://github.com/mjoon31/ham-pocha/wiki/Contents)

# 나무 그림자 수정이 몬스터에게까지 미친 영향

> AI 협업과 개발 자동화 | 햄포차

[포트폴리오 상세 페이지 | 사례 4](https://mjoon31.github.io/mjoon31/projects/ham-pocha/#shadow-case)

꽃바람 숲에서 일부 나무의 그림자가 누락된 것을 확인하고 Codex에 해당 나무의 그림자를 복구하도록 지시했습니다.<br>나무 그림자를 복구한 뒤에는 **몬스터와 풀의 그림자 모양까지 달라졌습니다.**

<details open>
<summary><strong>나무 그림자 누락</strong></summary>

[![꽃바람 숲의 나무 세 그루 가운데 양옆 두 그루의 그림자가 빠진 모습](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/Tree-Shadow-Fix/Tree-Before.png)](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/Tree-Shadow-Fix/Tree-Before.png)

좌우 나무의 그림자 누락.

</details>

<details>
<summary><strong>첫 수정 후</strong></summary>

| 정상 형태 재현 | 첫 수정 후 오류 재현 |
| --- | --- |
| [![크루상 모양을 따라 표시되는 그림자](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/Tree-Shadow-Fix/Monster-Mask-Reproduction.png)](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/Tree-Shadow-Fix/Monster-Mask-Reproduction.png) | [![그림자 마스크를 끈 상태에서 다른 형태로 표시되는 그림자](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/Tree-Shadow-Fix/Monster-Mask-Error-Reproduction.png)](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/Tree-Shadow-Fix/Monster-Mask-Error-Reproduction.png) |

그림자 형상 파악을 위해 몬스터를 위로 띄운 장면.<br>
그림자 윤곽을 정하는 마스크 처리 변경으로 잘못 변형된 그림자.

</details>

<details>
<summary><strong>재수정 후</strong></summary>

[![꽃바람 숲에 나무와 햄스터, 크루상이 함께 보이는 재수정 후 검수 장면](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/Tree-Shadow-Fix/Flower-Forest-Restored.png)](https://raw.githubusercontent.com/wiki/mjoon31/ham-pocha/images/Tree-Shadow-Fix/Flower-Forest-Restored.png)

재수정 후 정상 복원된 그림자 형상.

</details>

<p><br></p>

<p><br></p>

## 다른 그림자까지 바뀐 이유

<div><br></div>

**첫 수정**<br>
Codex가 나무와 몬스터, 풀이 함께 쓰는 셰이더에서 그림자 윤곽을 정하는 마스크 처리를 바꿨습니다.

**재수정**<br>
공용 셰이더를 원래대로 돌리고 **나무 그림자에만 보정**을 적용했습니다.

숲 네 곳에서 나무뿐 아니라 몬스터와 풀의 그림자까지 다시 확인했습니다. 이후 몬스터는 종류별로 몸통과 꼬리 모양에 맞춰 그림자를 통일했습니다.

공용 메모로 각 기능의 진행 상황을 공유했지만, 한 곳을 고칠 때 함께 검수할 대상까지 파악하기는 어려웠습니다. 이후 제작 파이프라인에 **수정할 대상과 그대로 유지할 대상**을 먼저 정하는 절차를 추가했습니다.

[파이프라인의 변경 범위 검증 보기](https://github.com/mjoon31/game-dev-pipeline-public/wiki/Shadow-Regression)
