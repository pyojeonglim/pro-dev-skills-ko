---
name: domain-modeling
description: "Build and sharpen a project's domain model. Use when discussing codebase terminology, writing or editing a GLOSSARY.md, or recording or editing an ADR. | 한국어: 프로젝트의 도메인 모델을 만들고 다듬습니다. 코드베이스 용어를 논의할 때, GLOSSARY.md를 쓰거나 편집할 때, ADR을 기록하거나 편집할 때 사용."
---

# 도메인 모델링

설계하면서 프로젝트의 도메인 모델을 적극적으로 만들고 다듬으세요. 이것은 _능동적인_ 규율입니다: 용어에 도전하고, 엣지 케이스 시나리오를 지어내고, 결정이 결정되는 순간 용어집과 결정을 적습니다. (용어를 위해 `GLOSSARY.md`를 _읽기만_ 하는 것은 이 스킬이 아닙니다: 어느 스킬이나 할 수 있는 한 줄 습관입니다. 이 스킬은 모델을 소비만 하는 게 아니라 바꿀 때 씁니다.)

## 파일 구조

대부분 저장소는 DDD 의미의 [바운디드 컨텍스트](https://martinfowler.com/bliki/BoundedContext.html)가 하나입니다:

```
/
├── GLOSSARY.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

루트에 `GLOSSARY-MAP.md`가 있으면 저장소에 문맥이 여러 개입니다. 지도가 각 문맥이 사는 곳을 가리킵니다:

```
/
├── GLOSSARY-MAP.md
├── docs/
│   └── adr/                          ← system-wide decisions
├── src/
│   ├── ordering/
│   │   ├── GLOSSARY.md
│   │   └── docs/adr/                 ← context-specific decisions
│   └── billing/
│       ├── GLOSSARY.md
│       └── docs/adr/
```

파일은 게으르게 만드세요: 쓸 게 있을 때만. `GLOSSARY.md`가 없으면 첫 용어가 정해질 때 만드세요. `docs/adr/`이 없으면 첫 ADR이 필요할 때 만드세요.

## 세션 중

### 용어집에 도전하기

사용자가 `GLOSSARY.md`의 기존 언어와 충돌하는 용어를 쓰면 즉시 짚으세요. "용어집은 'cancellation'을 X로 정의하는데, 지금은 Y를 뜻하는 것 같습니다. 어느 쪽인가요?"

### 모호한 언어 다듬기

사용자가 모호하거나 과부하된 용어를 쓰면 정확한 표준 용어를 제안하세요. "'account'라고 하셨는데 Customer를 뜻하나요, User를 뜻하나요? 둘은 다릅니다."

### 구체적 시나리오 논의하기

도메인 관계를 논의할 때 구체적 시나리오로 스트레스 테스트하세요. 엣지 케이스를 찌르고 사용자가 개념 사이 경계를 정확히 말하게 만드는 시나리오를 지어내세요.

### 코드와 대조하기

사용자가 무언가가 어떻게 동작하는지 말하면 코드가 동의하는지 확인하세요. 모순을 찾으면 드러내세요: "코드는 Order 전체를 취소하는데, 방금 부분 취소가 가능하다고 하셨습니다. 어느 쪽이 맞나요?"

### GLOSSARY.md 바로 갱신하기

용어가 정해지면 그 자리에서 `GLOSSARY.md`를 갱신하세요. 모아 두지 말고 일어나는 대로 기록하세요. 형식은 [GLOSSARY-FORMAT.md](./GLOSSARY-FORMAT.md)를 쓰세요.

`GLOSSARY.md`에는 구현 세부가 전혀 없어야 합니다. `GLOSSARY.md`를 스펙, 메모장, 구현 결정 저장소로 취급하지 마세요. 용어집이고 그 이상 아무것도 아닙니다.

### ADR은 아껴서 제안하기

세 가지가 모두 참일 때만 ADR 작성을 제안하세요:

1. **되돌리기 어려움**: 나중에 마음을 바꾸는 비용이 의미 있음
2. **맥락 없이 놀라움**: 미래의 독자가 "왜 이렇게 했지?" 하고 궁금해함
3. **진짜 트레이드오프의 결과**: 진짜 대안이 있었고 구체적 이유로 하나를 골랐음

셋 중 하나라도 빠지면 ADR은 건너뛰세요. 형식은 [ADR-FORMAT.md](./ADR-FORMAT.md)를 쓰세요.
