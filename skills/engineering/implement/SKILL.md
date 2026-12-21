---
name: implement
description: "Implement a piece of work based on a spec or set of tickets. | 한국어: 스펙 또는 티켓 묶음을 바탕으로 작업을 구현합니다."
disable-model-invocation: true
---

스펙이나 티켓에 설명된 작업을 구현하세요.

사용자가 티켓 참조를 넘기면 이슈 트래커에서 그것(과 있으면 그 스펙)을 가져와 시작 전에 제목을 말하세요. 참조가 모호하면 물어보세요.

가능하면 미리 합의한 심(seam)에서 Skill 도구로 "tdd"를 호출하세요.

타입 검사를 자주, 단일 테스트 파일을 자주, 전체 테스트 스위트는 마지막에 한 번 실행하세요.

끝나면 현재 브랜치에 작업을 커밋하세요.

그런 다음 Skill 도구로 "code-review"를 호출해 이 세션에서 만든 모든 커밋을 리뷰하세요. 수정 사항은 위에 커밋하세요.
