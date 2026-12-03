# 07. 확장 기능 관리 명령어

> 개념 설명은 → [../05-extend.md](../05-extend.md). 여기는 **명령어 사용법**.

## `/mcp` 🔸 — MCP 서버 관리
```
/mcp                       # 목록·상태·OAuth 로그인
/mcp reconnect all         # 실패/인증 필요한 서버 전부 재시도
/mcp disable <서버>         # 안 쓰는 서버 끄기 (컨텍스트 절약)
/mcp enable <서버>
```
터미널에서 추가:
```bash
claude mcp add <이름> -- <실행 명령>
claude mcp list
```
- MCP 서버가 제공하는 프롬프트는 `/mcp__서버__프롬프트` 형태 명령으로 뜬다.

## `/skills` — 스킬 목록
- 이름·설명으로 필터, `t` = 토큰 비용순 정렬, `Space`/`Enter` = Claude·메뉴에 보일지 토글
- `/reload-skills`: 디스크에 새로 만든 스킬 재시작 없이 불러오기
- `/skill-doctor`: 스킬별 컨텍스트 비용·사용 빈도 → 안 쓰는 것 끄기

### 내 스킬 = 내 명령어
```
.claude/skills/daily-note/SKILL.md   →   /daily-note
```
```markdown
---
name: daily-note
description: 오늘 공부한 내용을 daily 노트로 정리할 때
---
1. 오늘 대화에서 배운 개념 3개 추출
2. daily/YYYY-MM-DD.md 형식으로 작성 (오늘 한 것 / 배운 것 / 헷갈린 것 / 내일 할 것)
3. 회사 정보는 일반화
```
- 여러 스킬 연달아: `/skill-a /skill-b 작업내용` (최대 6개)

## `/agents` — 서브에이전트
- 지금은 "Claude에게 만들어달라고 하라"는 안내. 직접 만들려면 `.claude/agents/<이름>.md`
```markdown
---
name: readonly-reviewer
description: 코드 리뷰만 하는 에이전트
tools: Read, Grep, Glob
---
너는 깐깐한 시니어 리뷰어야. 파일은 절대 수정하지 않는다.
```
- `claude --agent readonly-reviewer` 로 그 에이전트로 시작

## `/hooks` — 훅 보기
- 설정된 훅 확인. 추가는 `/update-config` 로 말로 하는 게 쉽다.

## `/plugin [하위명령]` 🔸 — 플러그인
```
/plugin                  # 메뉴
/plugin list
/plugin install <이름>
/plugin enable|disable <이름>
/reload-plugins          # 재시작 없이 적용
```

## 연동
| 명령 | 설명 |
|---|---|
| `/chrome` 🔸 | Claude in Chrome 설정 → 브라우저에서 화면 테스트 |
| `/ide` | VS Code·JetBrains 연동 상태 |
| `/install-slack-app` | 슬랙 앱 설치 |
| `/import` | Codex·Gemini CLI·Cursor 설정 가져오기 |
