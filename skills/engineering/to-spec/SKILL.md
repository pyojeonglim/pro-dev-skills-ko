---
name: to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed. | 한국어: 현재 대화를 스펙으로 바꿔 프로젝트 이슈 트래커에 게시합니다. 인터뷰 없이 이미 논의한 것을 종합만 합니다."
disable-model-invocation: true
---

이 스킬은 현재 대화 맥락과 코드베이스 이해를 가져와 스펙을 만듭니다. 사용자를 인터뷰하지 마세요. 이미 아는 것을 종합만 하세요.

이슈 트래커와 트리아지 라벨 어휘가 제공되었어야 합니다. 아니라면 사용자에게 `/setup-matt-pocock-skills`를 실행하라고 알리세요.

## 과정

1. 아직 안 했으면 저장소를 탐색해 코드베이스의 현재 상태를 이해하세요. 스펙 전체에서 프로젝트 도메인 용어집 어휘를 쓰고, 건드리는 영역의 ADR을 존중하세요.

2. 기능을 테스트할 심(seam)을 스케치하세요. 기존 심이 새 심보다 좋습니다. 가능한 가장 높은 심을 쓰세요. 새 심이 필요하면 가능한 가장 높은 지점에서 제안하세요. 코드베이스 전반의 심은 적을수록 좋습니다. 이상적인 수는 하나입니다.

이 심이 사용자의 기대와 맞는지 확인하세요.

3. 아래 템플릿으로 스펙을 쓰고 프로젝트 이슈 트래커에 게시하세요. `ready-for-agent` 트리아지 라벨을 붙이세요. 추가 트리아지는 필요 없습니다.

<spec-template>

## Problem Statement

사용자가 겪는 문제, 사용자 관점에서.

## Solution

문제의 해결책, 사용자 관점에서.

## User Stories

길고 번호가 붙은 사용자 스토리 목록. 각 사용자 스토리 형식:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

이 사용자 스토리 목록은 아주 포괄적이어야 하며 기능의 모든 측면을 다뤄야 합니다.

## Implementation Decisions

내린 구현 결정 목록. 포함될 수 있는 것:

- 만들거나 수정할 모듈
- 수정될 모듈의 인터페이스
- 개발자의 기술적 명확화
- 아키텍처 결정
- 스키마 변경
- API 계약
- 구체적 상호작용

구체적 파일 경로나 코드 조각은 넣지 마세요. 금방 낡을 수 있습니다.

예외: 프로토타입이 산문보다 결정을 더 정확히 담은 조각을 만들었다면(상태 기계, 리듀서, 스키마, 타입 모양), 해당 결정 안에 인라인하고 프로토타입에서 왔음을 짧게 적으세요. 동작하는 데모가 아니라 결정이 풍부한 부분만 남기세요.

## Testing Decisions

내린 테스트 결정 목록. 포함:

- 좋은 테스트가 무엇인지 설명 (외부 동작만 테스트, 구현 세부 아님)
- 테스트할 모듈
- 테스트의 선행 사례 (코드베이스의 비슷한 테스트)

## Out of Scope

이 스펙에서 범위 밖인 것.

## Further Notes

기능에 대한 추가 메모.

</spec-template>
