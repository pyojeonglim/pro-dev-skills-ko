---
name: wizard
description: "Generate an interactive bash wizard that walks a human through steps only they can perform. Use when provisioning infrastructure, setting up credentials or CI secrets, walking an unfamiliar third-party dashboard, or running a one-off migration or cutover. Don't invoke this for steps the agent can perform itself. | 한국어: 사람만 할 수 있는 단계를 안내하는 대화형 bash 마법사를 생성합니다. 인프라 프로비저닝, 자격 증명이나 CI 시크릿 설정, 낯선 서드파티 대시보드 따라가기, 일회성 마이그레이션이나 컷오버 실행에 사용. 에이전트가 스스로 할 수 있는 단계에는 부르지 마세요."
---

# 마법사 (Wizard)

**마법사**는 손으로 하기 번거롭고 AI에게 매번 다시 설명하기 번거로운 수동 절차를 사람에게 단계별로 안내하는 bash 스크립트입니다. 각 URL을 열고, 정확히 무엇을 클릭하고 복사할지 말하고, 값을 받아서, 있어야 할 곳(`.env`, GitHub 시크릿)에 쓰고, 매 단계 확인하며, 남은 단계 수를 보여 줍니다. 서드파티 서비스 설정, 일회성 마이그레이션, 프로젝트를 다른 상태로 옮기기에 쓸 수 있습니다.

기분 좋은 UX는 [template.sh](template.sh)가 이미 해결했습니다: 단계별 진행, 확인 관문, 크로스 플랫폼 URL 열기(WSL 포함), 숨김 시크릿 입력, 멱등 `.env` upsert, `gh secret`/`gh variable` 쓰기, 마무리 요약. **당신의 일은 절차의 범위를 정하고 단계를 쓰는 것뿐입니다.** `STAGES` 표식 위의 라이브러리는 모든 마법사에서 동일합니다. 그 일관성이 핵심이니 절대 손으로 편집하지 마세요.

마법사는 기본적으로 일회용입니다: 한 번 실행을 위해 만들고, 스크래치나 `scripts/` 경로에 저장하고, 일이 끝나면 삭제합니다. 사용자가 저장소에 남길 반복 가능한 설정 경로를 원할 때만 커밋하세요.

## 과정

### 1. 절차의 범위 정하기

사람이 해야 할 수동 단계와 그 과정에서 받게 될 값을 모두 파악하세요. 저장소를 먼저 읽고, 무턱대고 묻지 마세요:

- 설정이라면: `.env`, `.env.example`, `.env.*`, `README`, `docker-compose*`, 프레임워크 설정, `.github/workflows/*` (모든 `secrets.*`/`vars.*` 참조는 마법사가 만들어야 할 값입니다).
- 마이그레이션이나 전환이라면: 현재 상태, 목표 상태, 그 사이의 되돌릴 수 없는 행동.

그런 다음 사용자에게 순서대로 된 단계 목록과 각 단계가 생산하는 값을 보여 주고 확인받으세요. 사용자가 추가, 삭제, 재배치할 수 있습니다.

**완료 기준:** 모든 단계가 순서대로 이름 붙었고, 받는 각 값마다 (a) 사람이 어디서 얻는지, (b) 어디에 쓰이는지(`.env`, GitHub 시크릿, 둘 다, 또는 아무 데도: 일부 단계는 순수 행동), (c) 시크릿인지(숨김 입력) 공개인지 알고 있다.

### 2. 각 단계의 경로 그리기

단계마다 사람이 따를 정확한 경로를 쓰세요: 어느 URL을 열고, 거기서 무엇을 하고, 어디에 값이 보이고, 어느 변수를 채우는지. 예: "Dashboard → Developers → API keys → Reveal test key → copy". 현재 UI나 정확한 명령을 실제로 모르면 그렇다고 말하고 사용자에게 묻거나 문서를 확인하세요. 존재하지 않을 수도 있는 단계를 지어내지 마세요.

**완료 기준:** 모든 단계가 낯선 사람도 따라갈 수 있는 구체적 지침으로 이어진다.

### 3. 마법사 작성

`template.sh`를 대상 경로에 복사하세요. 예시 단계를 단계마다 `stage` 하나로, 의존 순서대로 교체하세요. 라이브러리 헬퍼를 쓰세요: `stage`, `say`/`step`, `open_url`, `ask`/`ask_secret`, `write_env`, `set_secret`/`set_var`, `pause`/`confirm`. `TOTAL_STAGES`를 쓴 단계 수로 설정하세요.

템플릿이 정한 기준을 지키세요: 값을 묻기 전에 URL을 열고, 시크릿에는 `ask_secret`, 저장하는 모든 값은 `write_env`, CI가 실제로 필요로 하는 값만 `set_secret`, 되돌릴 수 없는 행동 전에는 `confirm`. 각 `stage`는 화면을 지워 현재 단계만 보이게 합니다: 한 단계는 한 가지에 집중해 사람이 필요한 것이 스크롤돼 사라지지 않게 하세요. 표식 위 라이브러리는 건드리지 마세요.

### 4. 검증하고 넘기기

- `bash -n <script>` 실행, `shellcheck`가 있으면 실행.
- `chmod +x <script>`.
- 끝까지 직접 실행하지 마세요: 브라우저를 열고 사람 입력에서 멈춥니다. 대신 정적으로 추적하세요: 1단계의 모든 값이 받아져 1단계가 말한 곳에 들어가고, 모든 `set_secret` 이름이 CI의 `secrets.*` 참조와 정확히 일치하는지.
- 사용자에게 실행 방법을 알리세요. 반복 가능한 설정 경로라면 커밋하고 README에서 링크해, 다음 사람이 AI에게 묻지 않고 스크립트를 실행하게 하세요.
