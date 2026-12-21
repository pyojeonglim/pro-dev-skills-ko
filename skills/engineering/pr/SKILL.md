---
name: pr
description: "Use when writing a PR body. | 한국어: PR 본문을 작성할 때 사용."
metadata:
  credits:
    skill: show-me
    author: Dex Horthy
    organisation: Humanlayer
    url: "https://github.com/humanlayer/skills/blob/main/plugins/show-me/skills/show-me/SKILL.md"
---

PR 본문을 쓸 때 이 템플릿을 쓰세요:

```markdown
## Summary

<diagram, diff-sketch, or tree>

## Evidence

- **Before:** <screenshot/output/failing test run>
  **After:** <screenshot/output/passing test run>

## Merge Danger

**Door:** <one-way or two-way>

<optional: description>

**Blast Radius:** <one-word description>

<optional: potential ramifications of merge>
```

## 섹션

서두는 모두 건너뛰고 산문은 짧게. `GLOSSARY.md`의 사용자 도메인 언어를 쓰세요.

### Summary

핵심을 분명히 보여 주는 가장 작은 뷰를 고르세요.

- 로직이나 알고리즘은 의사 코드로:

```text
on(save)
  if content is unchanged
    return cached result
  write new content
  return fresh result
```

- 런타임 제어 흐름은 호출 트리로:

```text
submitForm
  createSession
    persistPrompt
    launchAgent
  navigateToSession
```

- UI 구조는 중요한 상태와 모듈 경계를 포함한 컴포넌트 트리로:

```text
<SessionPage> (apps/example/src/routes/session.tsx)
  useSessionEvents()
  <SessionToolbar>
    <RunSkillButton> (packages/ui)
```

- 파일 책임이나 큰 리팩터링은 얕은 파일 트리로:

```text
src/
├── commands/       # parses user actions
├── sessions/       # owns session state
└── transport/      # sends API requests
```

- 컴포넌트 상호작용, 제어 흐름, 데이터 흐름은 Mermaid로:

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant Daemon
    User->>UI: choose command
    UI->>Daemon: send expanded prompt
    Daemon-->>UI: stream result
```

- 바뀌는 것과 주변 모양이 이미 있을 때는 `diff`를 쓰세요. diff 모양은 주제에 맞추세요.

컴포넌트 변경:

```diff
 <SessionPage>
   useSessionEvents()
   <SessionToolbar>
+    <RunSkillButton />
   <SessionTimeline>
+    <SkillResultCard />
```

파일 배치 변경:

```diff
 src/
 ├── commands/
+│   └── show-me.ts       # expands the slash command
 ├── sessions/
-└── transport.ts
+└── transport/
+    ├── client.ts
+    └── stream.ts
```

호출 트리나 호출 스택 변경:

```diff
 submitForm
   createSession
     persistPrompt
+    expandSkillMention
     launchAgent
-  navigateToSession
+  navigateToSession
+    subscribeToEvents
```

상태나 제어 흐름 변경:

```diff
 on(save)
-  write content
+  if content is unchanged
+    return cached result
+  write new content
+  invalidate cache
```

- 대부분이 새 내용일 때, 생략된 맥락이 소유권이나 순서를 가릴 때, 사용자가 복사할 수 있는 대상 모양이 필요할 때는 블록 전체를 보여 주세요:

```ts
function expandSkill(command: string): string {
  const skillName = command.slice(1);
  return `use the ${skillName} skill`;
}
```

#### 안내

각 시각 자료는 그것이 뒷받침하는 짧은 글 옆에 두세요. 사용자의 현재 질문에 답하거나 현재 논의 지점을 해결하는 데 필요한 호출, 파일, prop, 상태, 경계만 남기세요.

하나를 써도 되고 여러 개를 써도 되지만, 전부 다 쓰는 일은 드뭅니다. 판단을 쓰고 사용자를 압도하지 마세요.

### Evidence

변경이 동작한다는 구체적 증거. 전후를 보여 주세요.

스크린샷은 S티어입니다. 환경이 준비됐고 변경이 시각적일 때.

실행 기반 증거는 A티어입니다. 테스트 결과, 콘솔 출력. 이제 실패하고 통과하는 정확한 테스트를 의사 코드로 보여 주세요.

### Merge Danger

일방통행 문인지 양방통행 문인지 설명하세요. 양방통행 문은 되돌아 나올 수 있지만 일방통행 문은 아닙니다. 되돌리기 싼 PR은 위험이 낮습니다. 파괴적 행동이나 되돌리기 어려운 결정이 들어간 변경은 일방통행 문입니다.

폭발 반경은 이 PR이 도입하는 변경의 잠재적 영향이나 범위입니다. 가능성을 모두 고려하세요. 예: 레이아웃 시프트, 소비자에게 생기는 고장, 모바일 반응형 등.
