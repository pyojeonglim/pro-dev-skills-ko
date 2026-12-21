# 🧰 진짜 엔지니어를 위한 AI 개발 스킬 — 기획 질문부터 TDD·리뷰·PR까지 (Skills for Real Engineers 한국어판)

한국어 · [English](README.en.md)

> **원본 출처 (Original Repository)**: [mattpocock/skills](https://github.com/mattpocock/skills) (License: MIT) — 본 저장소는 인기 AI 스킬을 한국어 환경에서 바로 쓰기 쉽게 번역·현지화한 버전입니다.

**매일 쓰는 실전 엔지니어링용 에이전트 스킬 모음**입니다. 바이브 코딩이 아니라, 사람이 통제권을 쥔 채로 AI가 실제 애플리케이션을 만들도록 돕습니다.

## 3초 훅 (빠른 요약)

- **무엇인가요?** 에이전트에게 **되묻기(grilling) → 스펙 → 티켓 → TDD 구현 → 2축 코드 리뷰 → PR** 흐름을 씌우는 27개 공개 스킬(+ 실험실 스킬)입니다. 모든 모델에서 동작합니다.
- **어떻게 쓰나요?** 프로젝트에서 `/setup-matt-pocock-skills`를 한 번 실행한 뒤, `/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement` 순서로 쓰면 됩니다.
- **3초 설치**

  ```bash
  # 어떤 에이전트든 (Cursor, Codex, OpenCode, Windsurf, Pi 등)
  npx skills@latest add pyojeonglim/pro-dev-skills-ko -a <agent>
  ```

  ```bash
  # Claude Code
  claude plugin marketplace add pyojeonglim/pro-dev-skills-ko
  claude plugin install mattpocock-skills@mattpocock
  ```
- **한국어판 안내:** README를 한국어로 번역했습니다. 안정 버킷(`engineering/`, `productivity/`)의 `SKILL.md`는 한국어로 번역되어 있고, 원문은 같은 폴더의 `SKILL.en.md`에 그대로 보존했습니다. `in-progress/`, `misc/` 스킬과 스크립트·문서 원문은 영문 그대로입니다. 프런트매터의 `name`·`disable-model-invocation` 등 기능 키와 코드는 원본 그대로 유지했습니다.

## 원본 소개

실전 애플리케이션을 개발하는 일은 어렵습니다. GSD, BMAD, Spec-Kit 같은 접근은 프로세스를 소유해서 도우려 하지만, 그 대가로 통제권을 빼앗고 프로세스 속 버그를 고치기 어렵게 만듭니다.

이 스킬들은 **작고, 적응하기 쉽고, 조합 가능**하도록 설계되었습니다. 어떤 모델과도 동작합니다. 수십 년의 엔지니어링 경험을 바탕으로 합니다. 마음껏 뜯어고치고, 내 것으로 만드세요.

원작자 Matt Pocock의 뉴스레터(약 6만 명의 개발자)에서 업데이트를 받아볼 수 있습니다: [뉴스레터 가입](https://www.aihero.dev/s/skills-newsletter)

## 설치 (30초 세팅)

플러그인은 스스로 업데이트됩니다. [skills.sh](https://skills.sh/mattpocock/skills)는 편집 가능한 파일을 프로젝트에 복사하므로 직접 업데이트합니다. 에이전트마다 하나만 고르세요. 둘 다 설치하면 모든 스킬이 두 번씩 들어옵니다.

> 아래 명령은 원본 저장소(`mattpocock/skills`) 기준입니다. 이 한국어판 저장소(`pyojeonglim/pro-dev-skills-ko`)를 설치하려면 위의 **3초 설치** 명령을 쓰세요. 아래 명령을 그대로 실행하면 원본 저장소가 설치됩니다.

### 1. 스킬 받기

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

기본으로 스스로 업데이트됩니다.

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add mattpocock/skills
codex plugin add mattpocock-skills@mattpocock
```

시작할 때 스스로 업데이트됩니다.

</details>

<details>
<summary><strong>GitHub Copilot</strong> (CLI와 VS Code)</summary>

```bash
copilot plugin marketplace add mattpocock/skills
copilot plugin install mattpocock-skills@mattpocock
```

그다음 한 번만, `~/.copilot/settings.json`에 추가하세요:

```json
{
  "extraKnownMarketplaces": {
    "mattpocock": { "source": { "source": "github", "repo": "mattpocock/skills" }, "autoUpdate": true }
  }
}
```

VS Code에서는 **Chat: Install Plugin From Source**를 실행하고 `https://github.com/mattpocock/skills`를 입력하세요. 매일 업데이트됩니다.

</details>

<details>
<summary><strong>Gemini CLI</strong> (수동 업데이트)</summary>

```bash
gemini skills install https://github.com/mattpocock/skills.git --path skills/engineering
gemini skills install https://github.com/mattpocock/skills.git --path skills/productivity
```

업데이트하려면 두 명령을 다시 실행하세요.

</details>

<details>
<summary><strong>다른 에이전트, 또는 편집 가능한 파일</strong> (수동 업데이트)</summary>

```bash
npx skills@latest add mattpocock/skills -a <agent>  # cursor, opencode, devin, windsurf, amp, pi; omit -a to choose
```

설치 프로그램이 어떤 스킬을 가져올지 물으면 `setup-matt-pocock-skills`를 포함하세요. 업데이트는 `npx skills@latest update`, 새 스킬을 받으려면 `add`를 다시 실행하세요.

특정 커밋 시점의 스킬 하나를 그대로 설치하려면 설치 프로그램 버전을 고정하고 전체 SHA를 쓰세요:

```bash
npx skills@1.10.1 add https://github.com/mattpocock/skills/tree/<full-sha>/skills/engineering/domain-modeling --copy
```

`skills-lock.json`이 어느 커밋에서 왔는지 기록합니다.

</details>

### 2. `/setup-matt-pocock-skills` 실행

에이전트에서 저장소마다 한 번 실행하세요. 다음을 물어봅니다:

- 어떤 이슈 트래커를 쓸지 (GitHub, GitLab, 로컬 파일, 또는 설명하는 다른 것)
- 티켓을 트리아지할 때 어떤 라벨을 붙이는지 (`/triage`가 라벨을 사용)
- 우리가 만든 문서를 어디에 저장할지

### 3. 끝. 준비 완료입니다.

## 왜 이 스킬들이 있나

Claude Code, Codex 및 다른 코딩 에이전트에서 자주 보는 실패 유형을 고치려고 만들었습니다.

### #1: 에이전트가 내가 원한 걸 안 했다

> "자신이 정확히 무엇을 원하는지 아는 사람은 없다."
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**문제.** 소프트웨어 개발에서 가장 흔한 실패 유형은 불일치입니다. 개발자가 내가 원하는 걸 안다고 생각하는데, 결과물을 보고는 전혀 이해하지 못했다는 걸 깨닫습니다.

AI 시대에도 같습니다. 나와 에이전트 사이에 소통의 간극이 있습니다. 해법은 **그릴링 세션(grilling session)** 입니다. 에이전트가 만드는 것에 대해 나에게 자세히 묻도록 만드는 것입니다.

**해법:**
- [`/grill-me`](./skills/productivity/grill-me/SKILL.md) - 코드가 아닌 용도
- [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md) - [`/grill-me`](./skills/productivity/grill-me/SKILL.md)와 같지만 보너스가 더 붙습니다 (아래 참고)

가장 인기 있는 스킬입니다. 시작하기 전에 에이전트와 정렬하고, 하려는 변경을 깊이 생각하게 돕습니다. 변경을 할 때마다 **매번** 쓰세요.

### #2: 에이전트가 너무 장황하다

> 공통 언어(ubiquitous language)가 있으면 개발자 간의 대화와 코드 표현이 모두 같은 도메인 모델에서 나온다.
>
> Eric Evans, [Domain-Driven Design](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**문제:** 프로젝트 초기에는 개발자와 소프트웨어를 쓰는 사람(도메인 전문가)이 보통 다른 언어를 씁니다.

에이전트와도 같은 긴장을 느낍니다. 에이전트는 보통 프로젝트에 던져져 용어를 대충 익히며 일합니다. 그래서 한 단어면 될 곳에 스무 단어를 씁니다.

**해법**은 공유 언어입니다. 프로젝트에서 쓰는 용어를 에이전트가 해독하도록 돕는 문서입니다.

<details>
<summary>예시</summary>

제 `course-video-manager` 저장소의 용어집 예시([glossary](https://github.com/mattpocock/course-video-manager/blob/076a5a7a182db0fe1e62971dd7a68bcadf010f1c/CONTEXT.md), 그 커밋에서는 아직 스킬이 관례를 바꾸기 전이라 `CONTEXT.md`라는 이름)입니다. 어느 쪽이 읽기 쉬운가요?

- **BEFORE**: "코스의 한 섹션 안에 있는 레슨이 '실제'가 될 때(즉, 파일 시스템에 자리를 받을 때) 문제가 생긴다"
- **AFTER**: "materialization cascade에 문제가 생긴다"

이 간결함이 세션마다 계속 이자를 냅니다.

</details>

이것이 [`/grill-with-docs`](./skills/engineering/grill-with-docs/SKILL.md)에 내장되어 있습니다. 그릴링 세션이면서, AI와 공유 언어를 만들고 설명하기 어려운 결정을 ADR에 기록하도록 돕습니다.

얼마나 강력한지 설명하기 어렵습니다. 이 저장소에서 가장 멋진 기법일지도 모릅니다. 한번 써 보세요.

> [!TIP]
> 공유 언어는 장황함을 줄이는 것 외에도 많은 이점이 있습니다:
>
> - 변수, 함수, 파일 이름이 공유 언어로 **일관되게** 지어짐
> - 그 결과 에이전트가 **코드베이스를 더 쉽게 탐색**
> - 더 간결한 언어를 쓰게 되므로 에이전트가 **생각에 쓰는 토큰도 줄어듦**

### #3: 코드가 동작하지 않는다

> "항상 작고 의도적인 단계를 밟아라. 피드백의 속도가 당신의 속도 제한이다. 너무 큰 일은 맡지 마라."
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**문제**: 나와 에이전트가 무엇을 만들지 정렬했다고 해 봅시다. 그런데 에이전트가 **여전히** 쓰레기를 만든다면?

피드백 루프를 볼 차례입니다. 코드가 실제로 어떻게 도는지에 대한 피드백 없이 에이전트는 눈을 감고 날게 됩니다.

**해법**: 정적 타입, 브라우저 접근, 자동화 테스트 같은 표준 피드백 루프가 필요합니다.

자동화 테스트에서는 레드-그린-리팩터 루프가 핵심입니다. 에이전트가 실패하는 테스트를 먼저 쓰고, 그다음 테스트를 통과하게 고칩니다. 일관된 수준의 피드백을 주어 훨씬 나은 코드를 만듭니다.

어느 프로젝트에나 끼워 넣을 수 있는 **[`/tdd` 스킬](./skills/engineering/tdd/SKILL.md)** 을 만들었습니다. 레드-그린-리팩터를 장려하고 좋은 테스트와 나쁜 테스트가 무엇인지 많이 안내합니다.

디버깅을 위해 **[`/diagnosing-bugs`](./skills/engineering/diagnosing-bugs/SKILL.md)** 스킬도 만들었습니다. 최고의 디버깅 관행을 단계별 관문이 있는 규율 있는 루프로 감쌉니다.

### #4: 진흙 덩어리를 만들었다

> "시스템의 설계에 **매일** 투자하라."
>
> Kent Beck, [Extreme Programming Explained](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "가장 좋은 모듈은 깊다. 단순한 인터페이스로 많은 기능에 접근할 수 있게 한다."
>
> John Ousterhout, [A Philosophy Of Software Design](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**문제**: 에이전트로 만든 앱은 대개 복잡하고 바꾸기 어렵습니다. 에이전트가 코딩 속도를 크게 높이므로 소프트웨어 엔트로피도 가속합니다. 코드베이스가 전례 없는 속도로 복잡해집니다.

**해법**은 AI 기반 개발에 대한 급진적인 새 접근입니다. 코드 설계를 신경 쓰는 것입니다.

이것이 이 스킬들의 모든 층에 내장되어 있습니다:

- [`/to-spec`](./skills/engineering/to-spec/SKILL.md)은 스펙을 만들기 전에 어떤 모듈을 건드리는지 퀴즈로 묻습니다

그리고 결정적으로, [`/improve-codebase-architecture`](./skills/engineering/improve-codebase-architecture/SKILL.md)가 코드베이스에서 깊게 만들 기회를 조사해 후보를 건넵니다. 며칠에 한 번 돌려 보기를 권합니다. 조사일 뿐 구조대는 아닙니다. 정말 오래된 코드베이스에서는 진짜 후보를 찾아 주지만, 진흙을 풀어 주지는 않습니다.

### 요약

소프트웨어 엔지니어링의 기본기는 그 어느 때보다 중요합니다. 이 스킬들은 그 기본기를 반복 가능한 실천으로 압축하려는 최선의 시도입니다. 경력 최고의 앱을 출시하는 데 도움이 되길 바랍니다.

## 레퍼런스

이 스킬들은 누가 호출할 수 있는지라는 한 축으로 나뉩니다. **사용자 호출(user-invoked)** 스킬은 직접 입력할 때만 닿을 수 있고(예: `/grill-me`) 조율이 일입니다. **모델 호출(model-invoked)** 스킬은 사용자가 부르거나 에이전트가 작업에 맞을 때 자동으로 불러 재사용 가능한 규율을 담습니다. 사용자 호출 스킬은 모델 호출 스킬을 부를 수 있지만, 다른 사용자 호출 스킬은 부를 수 없습니다.

> **한국어판 번역 현황:** 아래 `engineering/` 20개와 `productivity/` 7개, 총 27개 스킬의 `SKILL.md`를 한국어로 번역했습니다. 원문은 각 폴더의 `SKILL.en.md`에 있습니다. `in-progress/`(9개)와 `misc/`(4개) 스킬은 원문 유지입니다.

### Engineering

코드 작업에 매일 쓰는 스킬입니다.

**사용자 호출**

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)**: 어떤 스킬이나 흐름이 내 상황에 맞는지 물어보기. 이 저장소의 사용자 호출 스킬을 안내하는 라우터.
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)**: 프로젝트 도메인 모델도 함께 만들며 용어를 다듬고 `GLOSSARY.md`와 ADR을 바로바로 갱신하는 그릴링 세션.
- **[triage](./skills/engineering/triage/SKILL.md)**: 이슈를 트리아지 역할의 상태 기계로 옮기기.
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)**: 코드베이스에서 깊게 만들 기회를 스캔해 시각적 HTML 보고서로 제시하고, 고른 것에 대해 그릴링.
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)**: 이 저장소를 엔지니어링 스킬용으로 설정(이슈 트래커, 트리아지 라벨, 도메인 문서 배치). 다른 엔지니어링 스킬을 쓰기 전에 저장소마다 한 번 실행.
- **[to-spec](./skills/engineering/to-spec/SKILL.md)**: 현재 대화를 스펙으로 바꿔 이슈 트래커에 게시. 인터뷰 없이 이미 논의한 것을 종합만 함.
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)**: 계획·스펙·대화를 트레이서 불릿 티켓 묶음으로 나누기. 각 티켓이 막는 관계(blocking edges)를 선언하고, 로컬 파일의 텍스트나 실제 트래커의 네이티브 블로킹 링크로 표현.
- **[implement](./skills/engineering/implement/SKILL.md)**: 스펙이나 티켓 묶음이 설명하는 작업을 구현. 미리 합의한 심(seam)에서 `/tdd`를 돌리고, 커밋 전에 `/code-review`로 마무리.
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)**: 스펙 전체를 하나의 통합 브랜치에서 구현. 티켓을 작업 그래프로 다루며 준비된 프런티어에 구현자 서브에이전트를 최대 동시성으로 돌리고 `/code-review`로 마무리.
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)**: 에이전트 세션 하나가 담기엔 너무 큰 작업을 이슈 트래커의 결정 티켓 공유 지도로 계획하고, 목적지로 가는 길이 보일 때까지 하나씩 해결.
- **[retro](./skills/engineering/retro/SKILL.md)**: 세션 후 코딩 에이전트의 환경(탐색, 자동 검사, 코딩 표준, 스티어링 파일, 도구) 개선안을 심각한 것부터 제안.

**모델 호출**

- **[prototype](./skills/engineering/prototype/SKILL.md)**: 설계 질문에 답할 일회용 프로토타입 만들기. 상태/로직 질문이면 공유 가능한 HTML 파일 하나, UI 질문이면 한 경로에서 토글되는 확연히 다른 UI 변형 여러 개.
- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)**: 어려운 버그와 성능 회귀를 위한 규율 있는 진단 루프: 이 버그에서 빨간불이 되는 피드백 루프 만들기 → 최소화 → 가설 → 계측 → 수정 → 회귀 테스트.
- **[research](./skills/engineering/research/SKILL.md)**: 신뢰도 높은 1차 자료로 질문을 조사하고 결과를 인용이 붙은 Markdown 파일로 저장소에 남기기. 백그라운드 에이전트로 실행.
- **[tdd](./skills/engineering/tdd/SKILL.md)**: 레드-그린-리팩터 루프의 테스트 주도 개발. 기능을 만들거나 버그를 고치되 한 번에 세로 조각 하나씩.
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)**: 프로젝트 도메인 모델을 적극적으로 만들고 다듬기: 용어집과 대조하며 용어에 도전하고, 엣지 케이스 시나리오로 스트레스 테스트하고, `GLOSSARY.md`와 ADR을 바로 갱신.
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)**: 깊은 모듈 설계를 위한 공유 규율과 어휘: 작은 인터페이스 뒤에 많은 동작, 깔끔한 심에 배치, 그 인터페이스로 테스트 가능.
- **[code-review](./skills/engineering/code-review/SKILL.md)**: 기준점 이후 diff를 두 축으로 리뷰: **Standards**(저장소 코딩 표준과 Fowler 냄새 기준선을 따르나?)와 **Spec**(원래 이슈/스펙을 충실히 구현했나?). 병렬 서브에이전트로 돌려 서로 오염되지 않게 함.
- **[pr](./skills/engineering/pr/SKILL.md)**: PR 본문의 모양: 변경을 가장 작게 분명히 보여 주는 시각 요약, 작동 전/후 증거, 머지 위험도(일방통행/양방통행 문, 폭발 반경).
- **[wizard](./skills/engineering/wizard/SKILL.md)**: 사람만 할 수 있는 단계를 안내하는 대화형 bash 마법사 생성: 인프라 프로비저닝, 자격 증명·CI 시크릿 설정, 낯선 서드파티 대시보드 따라가기, 일회성 마이그레이션·컷오버.

### Productivity

코드 전용이 아닌 일반 워크플로 도구입니다.

**사용자 호출**

- **[grill-me](./skills/productivity/grill-me/SKILL.md)**: 설계 트리의 모든 가지가 해결될 때까지 계획이나 설계에 대해 끊임없이 인터뷰받기.
- **[handoff](./skills/productivity/handoff/SKILL.md)**: 현재 대화를 인계 문서로 압축해 다른 에이전트가 이어서 작업하게 하기.
- **[teach](./skills/productivity/teach/SKILL.md)**: 현재 디렉터리를 상태를 가진 학습 작업장으로 삼아 여러 세션에 걸쳐 새 기술·개념 가르치기.
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)**: 혼자 답할 수 없는 결정을, 답할 수 있는 한 사람에게 보낼 Markdown 설문지로 만들기. 비동기로 작성하거나 회의에서 함께 작성.
- **[wait-what](./skills/productivity/wait-what/SKILL.md)**: 방금 메시지가 이해되지 않을 때 바로 쓰기. 에이전트가 빠진 맥락을 붙여 `GLOSSARY.md` 용어로 다시 설명.

**모델 호출**

- **[grilling](./skills/productivity/grilling/SKILL.md)**: 계획·결정·아이디어에 대해 설계 트리의 모든 가지가 해결될 때까지 끊임없이 인터뷰하는 재사용 원시 연산. `grill-me`, `grill-with-docs`, `triage`, `wayfinder`, `improve-codebase-architecture`의 뒤에 있습니다.
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)**: 에이전트가 소비하는 문서 쓰기: 스킬, AGENTS.md/CLAUDE.md, 포인터로 닿는 모든 문서.

## 라이선스 및 원작자

- **원작자**: Matt Pocock ([mattpocock](https://github.com/mattpocock), [aihero.dev](https://www.aihero.dev))
- **원본 저장소**: https://github.com/mattpocock/skills (MIT)
- **번역 기준 원본 커밋**: `mattpocock/skills@6634aff` (2026-12-19)
- **한국어판**: [pyojeonglim](https://github.com/pyojeonglim) — 원본의 라이선스(MIT)와 저작권 고지를 유지한 번역·현지화판입니다. 자세한 내용은 [LICENSE](LICENSE)를 참고하세요.
