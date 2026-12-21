---
name: handoff
description: "Compact the current conversation into a handoff document for another agent to pick up. | 한국어: 현재 대화를 인계 문서로 압축해 다른 에이전트가 이어받게 합니다."
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

새 에이전트가 작업을 이어갈 수 있게 현재 대화를 요약한 인계 문서를 쓰세요. 사용자 OS의 임시 디렉터리(`$TMPDIR`, 없으면 `/tmp`; Windows는 `%TEMP%`)에 저장하세요. 현재 작업 공간이 아닙니다.

문서 맨 앞에 쓴 날짜와 시간을 적고, 다음 에이전트에게 모든 주장은 그때 참이었지만 그사이 바뀌었을 수 있다고 알리세요: 행동하기 전에 브랜치, PR, 이슈 같은 상태를 확인해야 한다고요.

문서에 "suggested skills" 섹션을 넣어 다음 에이전트가 Skill 도구로 불러야 할 스킬을 이름으로 적으세요.

다른 산출물(스펙, 계획, ADR, 이슈, 커밋, diff)에 이미 담긴 내용을 복제하지 마세요. 대신 경로나 URL로 참조하세요.

API 키, 비밀번호, 개인 식별 정보 같은 민감한 정보는 가리세요(redact).

사용자가 인자를 넘기면 다음 세션이 집중할 내용에 대한 설명으로 보고 문서를 맞추세요.
