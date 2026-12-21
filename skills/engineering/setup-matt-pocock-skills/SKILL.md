---
name: setup-matt-pocock-skills
description: "Configure this repo for the engineering skills: set up its issue tracker, triage label vocabulary, and domain doc layout. Run once before first use of the other engineering skills. | 한국어: 이 저장소를 엔지니어링 스킬용으로 설정합니다: 이슈 트래커, 트리아지 라벨 어휘, 도메인 문서 배치. 다른 엔지니어링 스킬을 처음 쓰기 전에 한 번 실행하세요."
disable-model-invocation: true
---

# Setup Matt Pocock's Skills

엔지니어링 스킬들이 전제하는 저장소별 설정을 스캐폴드하세요:

- **이슈 트래커**: 이슈가 사는 곳 (기본은 GitHub; 로컬 마크다운도 바로 지원)
- **트리아지 라벨**: 다섯 표준 트리아지 역할에 쓰는 문자열
- **도메인 문서**: `GLOSSARY.md`와 ADR이 사는 곳, 그리고 그것을 읽는 소비자 규칙

이것은 결정적 스크립트가 아니라 프롬프트 주도 스킬입니다. 탐색하고, 찾은 것을 제시하고, 사용자와 확인한 뒤 쓰세요.

## 과정

### 1. 탐색

현재 저장소의 시작 상태를 이해하려고 살펴보세요. 있는 것을 읽고, 가정하지 마세요:

- `git remote -v`와 `.git/config`: GitHub 저장소인가? 어느 것인가?
- 저장소 루트의 `AGENTS.md`와 `CLAUDE.md`: 있는가? 둘 중 하나에 이미 `## Agent skills` 섹션이 있는가?
- 루트의 `GLOSSARY.md`, `GLOSSARY-MAP.md`, 그리고 레거시 `CONTEXT.md`/`CONTEXT-MAP.md`. 레거시 파일이 도메인 용어 용어집이면(CLAUDE.md가 링크하는 에이전트 컨텍스트 파일 같은 게 아니라), `GLOSSARY` 이름으로 `git mv`하고 `docs/agents/domain.md`의 이름을 다시 쓰자고 제안.
- `docs/adr/`과 `src/*/docs/adr/` 디렉터리
- `docs/agents/`: 이 스킬의 이전 산출물이 이미 있는가?
- `.scratch/`: 로컬 마크다운 이슈 트래커 관례가 이미 쓰이고 있다는 신호
- `triage` 스킬이 설치되어 있나? (이 폴더 옆의 `triage` 스킬 폴더, 또는 사용 가능한 스킬에 `triage`.) 이것이 B 섹션을 실행할지 정합니다.
- DDD 의미의 [바운디드 컨텍스트](https://martinfowler.com/bliki/BoundedContext.html). 거의 모든 저장소는 하나입니다.

### 2. 발견 제시하고 묻기

있는 것과 없는 것을 요약하세요. 그런 다음 섹션을 순서대로 다룹니다. 섹션 하나, 답 하나, 그다음.

각 섹션은 추천 답으로 시작해 사용자가 한 마디로 받아들일 수 있게 하세요. 선택이 정말로 갈라질 때만 한 줄 설명을 붙이고, 탐색이 이미 정한 섹션은 아예 건너뛰세요(`triage`가 없으면 B, 바운디드 컨텍스트가 하나면 C).

**A 섹션: 이슈 트래커.**

> 설명: "이슈 트래커"는 이 저장소의 이슈가 사는 곳입니다. `to-tickets`, `triage`, `to-spec` 같은 스킬이 거기서 읽고 씁니다. `gh issue create`를 부를지, `.scratch/` 아래 마크다운 파일을 쓸지, 사용자가 설명한 다른 워크플로를 따를지 알아야 합니다. 이 저장소에서 실제로 작업을 추적하는 곳을 고르세요.

기본 태도: 이 스킬들은 GitHub용으로 설계되었습니다. `git remote`가 GitHub를 가리키면 그것을 제안. GitLab(`gitlab.com` 또는 셀프 호스트)을 가리키면 GitLab을 제안. 아니면(또는 사용자가 선호하면) 제안:

- **GitHub**: 이슈는 저장소의 GitHub Issues에 ( `gh` CLI 사용)
- **GitLab**: 이슈는 저장소의 GitLab Issues에 ([`glab`](https://gitlab.com/gitlab-org/cli) CLI 사용)
- **로컬 마크다운**: 이슈는 이 저장소 `.scratch/<feature>/` 아래 파일로 (솔로 프로젝트나 원격 없는 저장소에 좋음)
- **기타** (Jira, Linear 등): 워크플로를 한 단락으로 설명해 달라고 하고, 자유 형식 산문으로 기록

선택을 `docs/agents/issue-tracker.md`에 기록하세요. GitHub와 GitLab 템플릿에는 "PR을 요청 표면으로" 플래그가 있고 기본은 **꺼짐**입니다. 꺼 둔 채로 두세요. 외부 PR을 트리아지 대기열에 넣고 싶은 사용자가 나중에 파일에서 켤 수 있습니다.

GitHub/GitLab 트래커는 닿을 수 있는 저장소가 필요합니다. 사용자가 고르는데 `git remote`가 그 호스트를 안 가리키면 저장소 URL을 받아 연결하세요(필요하면 `git init`, `git remote add origin <url>`). 이 디렉터리 안에서 `gh repo view`/`glab repo view`가 프로젝트를 출력하면 완료. 못 하면 멈추고 무엇이 빠졌는지 사용자에게 알리세요.

**B 섹션: 트리아지 라벨 어휘.** `triage` 스킬이 설치되어 있지 않으면(탐색이 알려 줌) 이 섹션을 아예 건너뛰세요.

설치되어 있으면 정확히 한 질문:

> 기본 트리아지 라벨을 유지할까요? (추천: **예**)

기본값은 다섯 표준 역할이고 각 라벨 문자열은 이름과 같습니다: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. **예**면 그대로 쓰세요. 아니오일 때만(보통 트래커가 이미 다른 이름을 써서, 예: `needs-triage` 대신 `bug:triage`), 덮어쓸 값을 받아 `triage`가 중복 라벨을 만들지 않고 기존 라벨을 쓰게 하세요.

**C 섹션: 도메인 문서.** **단일 문맥**(루트에 `GLOSSARY.md` 하나 + `docs/adr/`)으로 기본합니다. 거의 모든 저장소에 맞으니 묻지 않고 쓰세요.

**다중 문맥**(루트 `GLOSSARY-MAP.md`가 문맥별 `GLOSSARY.md`를 가리킴)은 탐색에서 바운디드 컨텍스트가 여러 개 나왔을 때만 제안하세요. 그러면 어느 배치를 원하는지 확인하세요.

### 3. 확인하고 편집

사용자에게 초안을 보여 주세요:

- `CLAUDE.md`/`AGENTS.md` 중 편집할 파일에 추가할 `## Agent skills` 블록(선택 규칙은 4단계)
- `docs/agents/issue-tracker.md`, `docs/agents/domain.md`, `docs/agents/triage-labels.md`의 내용(마지막은 `triage`가 설치됐을 때만)

쓰기 전에 사용자가 편집하게 하세요.

### 4. 쓰기

**편집할 파일 고르기:**

- `CLAUDE.md`가 있으면 그것을 편집.
- 없고 `AGENTS.md`가 있으면 그것을 편집.
- 둘 다 없으면 어느 것을 만들지 사용자에게 물어보세요. 대신 고르지 마세요.

`CLAUDE.md`가 이미 있으면 절대 `AGENTS.md`를 만들지 마세요(반대도). 이미 있는 것을 편집하세요.

고른 파일에 `## Agent skills` 블록이 이미 있으면 중복을 덧붙이지 말고 내용을 제자리에서 갱신하세요. 주변 섹션의 사용자 편집을 덮어쓰지 마세요.

블록:

```markdown
## Agent skills

### Issue tracker

[one-line summary of where issues are tracked]. See `docs/agents/issue-tracker.md`.

### Triage labels

[one-line summary of the label vocabulary]. See `docs/agents/triage-labels.md`.

### Domain docs

[one-line summary of layout: "single-context" or "multi-context"]. See `docs/agents/domain.md`.
```

GitLab에서는 `### Issue tracker` 요약 끝에: "Write merge request (MR) descriptions with the `pr` skill."를 붙이세요.

`### Triage labels` 하위 블록과 `docs/agents/triage-labels.md`는 `triage`가 설치되고 B 섹션이 실행됐을 때만 넣으세요. 아니면 둘 다 뺍니다.

B 섹션이 GitHub/GitLab에서 실행됐으면 트래커에 없는 설정 라벨을 만드세요(`gh label create` / `glab label create`).

그런 다음 이 스킬 폴더의 시드 템플릿을 시작점으로 문서 파일을 쓰세요:

- [issue-tracker-github.md](./issue-tracker-github.md): GitHub 이슈 트래커
- [issue-tracker-gitlab.md](./issue-tracker-gitlab.md): GitLab 이슈 트래커
- [issue-tracker-local.md](./issue-tracker-local.md): 로컬 마크다운 이슈 트래커
- [triage-labels.md](./triage-labels.md): 라벨 매핑 (`triage`가 설치됐을 때만)
- [domain.md](./domain.md): 도메인 문서 소비자 규칙 + 배치

"기타" 이슈 트래커는 사용자 설명으로 `docs/agents/issue-tracker.md`를 처음부터 쓰세요.

### 5. 완료

설정이 끝났다고 사용자에게 알리세요. 나중에 `docs/agents/*.md`를 직접 편집할 수 있고, 이 스킬을 다시 실행하는 것은 이슈 트래커를 바꾸거나 처음부터 다시 시작하고 싶을 때만 필요하다고 말하세요.
