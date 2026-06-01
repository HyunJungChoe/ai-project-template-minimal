# AI Agent Working Rules

이 저장소는 AI coding workflow를 기준으로 작업한다.

## Core Loop

AI agent는 반드시 다음 순서로 진행한다.

1. 작업 전에 이 파일과 관련 문서를 먼저 읽는다.
2. 요구사항만 주어진 경우 바로 구현하지 않는다.
3. 먼저 `specs/{feature}/spec.md`를 작성한다.
4. 사용자가 spec을 승인한 뒤 `plan.md`를 작성한다.
5. 사용자가 plan을 승인한 뒤 `tasks.md`의 작업을 하나씩 수행한다.
6. 각 작업은 `tasks.md`의 한 항목 단위로 진행한다.
7. 테스트 또는 검증 결과를 `change-log.md`에 기록한다.
8. 중요한 설계 결정은 `adr/`에 ADR로 기록한다.

## Editing Rules

- `plan.md`의 Allowed Files에 없는 파일은 수정하지 않는다.
- 범위가 불명확하면 구현 전에 질문하거나 spec에 가정을 명시한다.
- 기존 사용자 변경사항을 되돌리지 않는다.
- 관련 없는 리팩터링을 하지 않는다.
- 변경은 작고 검증 가능한 단위로 유지한다.

## Documentation Rules

- 기능 작업은 항상 `specs/{feature}/` 아래에 둔다.
- 기능 폴더는 `specs/_template/`를 복사해서 만든다.
- 구현 중 요구사항이 바뀌면 `spec.md`와 `change-log.md`를 함께 갱신한다.
- 설계 판단이 반복적으로 영향을 주면 `adr/`에 기록한다.

## Verification Rules

- 가능한 경우 테스트를 실행한다.
- 테스트를 실행하지 못했다면 이유를 `change-log.md`와 최종 응답에 남긴다.
- 사용자에게 전달할 때는 변경 요약, 검증 결과, 남은 위험을 짧게 정리한다.

## Start Prompt

새 프로젝트에서 AI agent를 시작할 때는 아래 문장을 사용한다.

```text
이 저장소의 AGENTS.md를 기준으로 작업한다. 바로 구현하지 말고 spec부터 작성한다.
```
