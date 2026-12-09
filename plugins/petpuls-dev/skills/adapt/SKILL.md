---
name: adapt
description: 적응 - 외부 변화(OS, SDK, 외부 API, 보안, 법규)에 맞추는 팀 표준 절차
argument-hint: "<바뀐 외부 조건>"
disable-model-invocation: true
---

# 외부 변화 적응

대상: $ARGUMENTS

먼저 `${CLAUDE_SKILL_DIR}/../../rules.md`를 읽고 따른다.

1. **근거 확인**: `oh-my-claudecode:external-context`로 공식 문서를 찾는다. 적용 버전, 날짜, 기한, 링크를 기록한다. 기억에 의존하지 않는다. 검색어에 회사 내부 정보를 넣지 않는다.
2. **영향 범위**: `oh-my-claudecode:blast-radius`로 영향받는 코드를 찾는다.
3. **계획**: `oh-my-claudecode:plan`. 의존성은 한 번에 하나씩 올린다. 승인을 기다린다.
4. **구현**: `oh-my-claudecode:execute`.
5. **마무리**: 공통 규칙의 "마무리"를 따른다.

PR 추가 항목: 근거 문서 링크, 적용 기한, 영향 범위.
