---
name: new
description: 신규 - 없던 기능을 만드는 팀 표준 절차
argument-hint: "<만들 기능>"
disable-model-invocation: true
---

# 신규 기능 개발

대상: $ARGUMENTS

먼저 `${CLAUDE_SKILL_DIR}/../../rules.md`를 읽고 따른다.

1. **요구 정리**: 명세가 없으면 `oh-my-claudecode:deep-interview`를 실행한다. 명세가 나오면 그 스킬의 실행 옵션으로 넘어가지 않고 이 절차로 돌아온다. 완료 조건을 확인 가능한 문장으로 적는다.
2. **계획**: `oh-my-claudecode:ralplan`. 승인을 기다린다.
3. **테스트 경계 합의**: 어느 경계에서 테스트할지 사용자와 정한다.
4. **구현**: `oh-my-claudecode:execute`를 `oh-my-claudecode:tdd` 방식으로 진행한다.
5. **마무리**: 공통 규칙의 "마무리"를 따른다.

PR 추가 항목: 완료 조건별 확인 결과.
