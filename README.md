# PetPuls Claude Code 플러그인

| 플러그인 | 내용 |
| --- | --- |
| [petpuls-dev](plugins/petpuls-dev/README.md) | 작업 유형별 팀 개발 절차 |

## 설치 (컴퓨터마다 한 번)

GitHub에 올린 뒤:

```bash
claude plugin marketplace add petpuls-lab/claude-plugins
```

```bash
claude plugin install petpuls-dev@petpuls
```

올리기 전에 시험할 때는 첫 명령의 저장소 이름 대신 이 폴더 경로를 씁니다.

## 업데이트

스킬이나 규칙을 바꾸면 `plugins/petpuls-dev/.claude-plugin/plugin.json`의 `version`을 올립니다. 팀원은 다음을 실행합니다.

```bash
claude plugin marketplace update petpuls
```

```bash
claude plugin update petpuls-dev@petpuls
```
