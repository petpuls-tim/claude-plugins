# petpuls-dev

작업 유형별 팀 표준 절차입니다.

| 명령 | 유형 |
| --- | --- |
| `/petpuls-dev:new <만들 기능>` | 신규 |
| `/petpuls-dev:improve <개선할 내용>` | 개선 |
| `/petpuls-dev:fix <증상> [긴급]` | 수정 |
| `/petpuls-dev:adapt <바뀐 외부 조건>` | 적응 |
| `/petpuls-dev:maintain <정비할 대상>` | 정비 |

공통 규칙은 [rules.md](rules.md)에 있습니다.

## 필요한 것

- oh-my-claudecode 플러그인

## 각 프로젝트에 둘 것

- `.claude/skills/verify/`: 그 저장소의 검증 스킬 (`/verify`)
- `CLAUDE.md` 또는 `.claude/rules/`: 추가 위험 항목, 지원 언어 등 고유 규칙
