---
name: to-questionnaire
description: "Turn a decision you can't fully answer into a questionnaire for someone else to fill in. | 한국어: 혼자 완전히 답할 수 없는 결정을 다른 사람이 채울 설문지로 바꿉니다."
disable-model-invocation: true
---

사용자가 혼자 답할 수 없는 것을 **설문지**로 바꾸세요: 사용자가 한 사람에게 건네 비동기로 채우거나, 회의에서 함께 채울 Markdown 문서. 받는 사람은 사용자에게 없는 지식을 가졌고, 설문지가 그것을 끌어냅니다.

**주제가 아니라 보내는 일을 그릴링하세요.** 항상 답할 수 있는 _보내는 일_에 대해서만 사용자를 인터뷰하세요: 누구에게 가고, 무엇을 돌려받아야 하는지. 문서의 질문들은 받는 사람이 아는 것과 사용자가 필요한 것 사이의 **간극**을 겨냥합니다.

1. **누구에게 가나?** 한 번의 주고받기로 받는 사람의 역할, 전문성, 사용자와의 관계를 물으세요. 이것이 설문지의 톤과 얼마나 많은 맥락을 담아야 하는지 정합니다. 받는 사람이 누구이고 사용자가 모르는 무엇을 아는지 알면 완료.

2. **무엇을 돌려받아야 하나?** 한 번의 주고받기로 사용자가 혼자 해결할 수 없어 이 사람에게 필요한 구체적 결정이나 사실을 물으세요. 사용자가 돌아갈 때 할 수 있거나 결정할 수 있어야 하는 것의 구체적 목록이 있으면 완료.

3. **설문지 쓰기.** 1~2단계의 간극을 겨냥한 질문을 아래 문서 구조로 초안하세요. 현재 디렉터리의 `to-questionnaire-<slug>.md`(slug는 주제에서)에 쓰고 경로를 보고하세요. 파일이 있고 2단계에서 사용자가 말한 모든 항목이 질문 하나로 덮이면 완료.

## 문서 구조

문서를 **발견 설문지**로 틀 잡으세요: 사용자에게 맥락이 없고 받는 사람이 가졌습니다. 비동기라 한 번만 받을 수 있으니 질문은 가장 중요한 것부터 정렬하고, 몇 개를 넘으면 주제별 `##` 제목으로 묶으세요. 아래 템플릿으로 쓰세요.

<questionnaire-template>

# <Questionnaire title>

**Purpose:** 이 설문지가 왜 있고 어떤 결정이 걸려 있는지.

**From:** <the user>, **To:** <the recipient>, **How your answers will be used:** <where they go>

## Context

사용자의 머릿속에 없던 받는 사람을 위한 방향 잡기 한 단락. 잘 답할 만큼이지 한 페이지가 아님.

## How to answer

마감과 대략의 수고. 부분 답과 "모르겠습니다"도 유용합니다: 확실치 않은 것은 건너뛰지 말고 표시해 주세요.

## <Theme heading>

주제마다 `##` 섹션 하나. 각 아래에 질문을 가장 중요한 것부터. 모든 질문은 한 아이디어여야 하고 절대 복합이 아니며, 바로 아래에 답 자리와, 오해될 수 있거나 대충 답하게 만들 질문에만 한 줄 _왜 중요한지_ 를 붙이세요.

<question-example>
### What load is the system expected to handle at launch?

_Why this matters: it decides whether we provision for burst traffic now or defer it._

>
</question-example>

## Anything else?

마무리 잡담: 우리가 묻지 않았지만 알아야 할 게 있나요?

</questionnaire-template>
