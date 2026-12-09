---
name: maintain
description: 정비 - 동작은 그대로 두고 코드, 테스트, 개발 환경을 손보는 팀 표준 절차
argument-hint: "<정비할 대상>"
disable-model-invocation: true
---

# 정비

대상: $ARGUMENTS

먼저 `${CLAUDE_SKILL_DIR}/../../rules.md`를 읽고 따른다.

1. **기준선**: 기존 테스트를 실행해 결과를 기록한다. 대상에 테스트가 없으면 현재 동작을 고정하는 테스트부터 만든다.
2. **계획**: `oh-my-claudecode:plan --direct`. 승인을 기다린다. 함수 시그니처나 데이터 형태가 바뀌면 `oh-my-claudecode:blast-radius`를 실행한다.
3. **구현**: `oh-my-claudecode:execute`. 중복·죽은 코드 정리에는 `oh-my-claudecode:ai-slop-cleaner`를 쓸 수 있다.
4. **동작 동일 확인**: 1번과 같은 테스트를 다시 실행해 비교한다. 동작이 달라지면 멈추고 알린다.
5. **마무리**: 공통 규칙의 "마무리"를 따른다.

PR 추가 항목: 정비 전후 테스트 결과.
