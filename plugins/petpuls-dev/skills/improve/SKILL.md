---
name: improve
description: 개선 - 있는 기능의 동작, 사용성, 성능을 바꾸는 팀 표준 절차
argument-hint: "<개선할 내용>"
disable-model-invocation: true
---

# 기능 개선

대상: $ARGUMENTS

먼저 `${CLAUDE_SKILL_DIR}/../../rules.md`를 읽고 따른다.

1. **현재 상태 기록**: 바꾸기 전의 동작, 화면, 수치를 남긴다. 성능 개선이면 목표 수치와 측정 조건을 먼저 정한다.
2. **계획**: `oh-my-claudecode:plan`. 승인을 기다린다.
3. **구현**: `oh-my-claudecode:execute`.
4. **전후 비교**: 1번과 같은 조건에서 다시 확인한다.
5. **마무리**: 공통 규칙의 "마무리"를 따른다.

PR 추가 항목: 변경 전후 비교 (화면 변경은 스크린샷).
