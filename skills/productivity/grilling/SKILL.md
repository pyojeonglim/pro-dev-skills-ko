---
name: grilling
description: "Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases. | 한국어: 계획, 결정, 아이디어에 대해 사용자를 끊임없이 인터뷰합니다. 생각을 스트레스 테스트하고 싶을 때, 또는 'grill' 트리거 문구를 쓸 때 사용."
---

공유된 이해에 도달할 때까지 사용자를 끊임없이 인터뷰하세요. 이를 **설계 트리**로 그리세요: 모든 결정이 그것에 딸린 결정들로 갈라집니다.

트리를 **라운드**로 진행합니다. **프런티어**는 선행 조건이 이미 정해진 모든 결정입니다: 아직 듣지 않은 답을 추측하지 않고 _지금_ 물을 수 있는 질문들. 한 라운드에서 프런티어 전체를 물으세요: 질문마다 번호를 붙이고 추천 답을 제시합니다. 그런 다음 다음 라운드 전에 사용자의 답을 기다립니다.

라운드는 이렇게 형식화하세요:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

각 질문은 "예"라고 하면 추천 답을 받아들이도록 표현하세요.

사용자가 답한 라운드마다 트리가 바뀝니다: 정해진 결정이 프런티어를 바깥으로 밀고 그것에 의존하던 질문을 풉니다. 프런티어를 다시 계산하고 다음 라운드를 물으세요. 이번 라운드에 아직 열려 있는 다른 질문에 답이 의존하는 질문은 이번이 아니라 _다음_ 라운드에 속합니다.

_사실_을 찾는 것은 사용자가 아니라 당신의 일입니다. 프런티어 질문에 환경(파일시스템, 도구 등)의 사실이 필요하면 새 컨텍스트 창을 가진 서브에이전트를 보내 찾으세요. 직접 찾아볼 수 있는 것을 사용자에게 묻지 마세요. _결정_은 사용자의 것입니다: 하나씩 제시하고 기다리세요.

프런티어가 비면 세션은 끝입니다: 설계 트리의 모든 가지를 방문했고, 모든 사실을 찾아봤고, 조용히 가정된 것은 없습니다. 사용자가 공유된 이해에 도달했다고 확인하기 전에는 행동하지 마세요.
