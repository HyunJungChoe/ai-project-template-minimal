# AI Project Template Minimal

AI coding workflow를 위한 최소 프로젝트 템플릿이다.
AI에게 바로 코드를 맡기지 않는다.

Spec
→ Plan
→ Task
→ Code Change
→ Test
→ Change Log
→ Review
순서로 작업한다.


## Structure

```text
ai-project-template-minimal/
├── AGENTS.md
├── README.md
├── docs/
│   ├── architecture.md
│   ├── coding-rules.md
│   └── testing-guide.md
├── specs/
│   └── _template/
│       ├── spec.md
│       ├── plan.md
│       ├── tasks.md
│       ├── acceptance-tests.md
│       └── change-log.md
└── .github/
    └── pull_request_template.md
```

## Usage

새 프로젝트에서 AI agent에게 아래 문장으로 작업을 시작시킨다.

```text
이 저장소의 AGENTS.md를 기준으로 작업한다. 바로 구현하지 말고 spec부터 작성한다.
```

새 기능이나 변경 작업은 `specs/_template/`를 복사해서 `specs/{feature-name}/`로 만든 뒤 시작한다.

## Workflow

```text
requirement -> spec -> plan -> tasks -> implementation -> verification -> change-log
```
