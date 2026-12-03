# 05. 확장 기능 — MCP, 스킬, 서브에이전트, 훅, 플러그인

> **비유:** Claude Code가 신입 개발자라면
> - **CLAUDE.md** = 온보딩 문서 (항상 읽음)
> - **스킬** = 업무 매뉴얼 (필요할 때 꺼내 봄)
> - **서브에이전트** = 따로 일 맡길 수 있는 후배
> - **MCP** = 회사 시스템 계정 (GitHub, DB, 슬랙 접근권)
> - **훅** = 자동 규칙 ("코드 고치면 무조건 포맷터 돌려")
> - **플러그인** = 위 것들을 묶은 패키지

| 기능 | 언제 로딩 | 누가 실행 | 이럴 때 |
|---|---|---|---|
| CLAUDE.md | 항상 | - | 프로젝트 규칙 |
| 스킬 | 필요할 때 | Claude 또는 `/이름` | 반복 작업 절차 |
| 서브에이전트 | 맡길 때 | 별도 컨텍스트 | 탐색·리뷰를 따로 |
| MCP | 연결해두면 | 도구로 호출 | 외부 서비스 연동 |
| 훅 | 이벤트 발생 시 | **무조건** 실행 | 강제 규칙 |

## 1. MCP (Model Context Protocol) 🔸
외부 서비스를 Claude의 "도구"로 붙이는 표준.
```bash
claude mcp add <이름> -- <실행 명령>      # 로컬 MCP 서버 추가
claude mcp list                            # 목록
/mcp                                       # 세션 안에서 연결 상태·로그인
```
- 예: GitHub(이슈·PR), 브라우저 자동화, DB 조회, 문서 검색, 슬랙
- 팀 공유는 프로젝트 루트 `.mcp.json`에
- ⚠️ DB MCP는 **읽기 전용 계정**으로, 운영 DB 연결 금지

## 2. 스킬 (Skills) ⭐
반복하는 작업 절차를 문서로 만들어두면, 관련 요청 때 Claude가 알아서 꺼내 쓰거나 `/이름`으로 실행.
```
.claude/skills/deploy-checklist/SKILL.md
```
```markdown
---
name: deploy-checklist
description: 배포 전 체크리스트를 확인할 때 사용
---
1. `./gradlew test` 통과 확인
2. 프론트 `npm run build` 성공 확인
3. DB 변경 SQL이 있으면 별도 파일로 정리
4. 변경 요약과 롤백 방법을 정리해서 보여주기
```
- 개인용은 `~/.claude/skills/`, 팀용은 `.claude/skills/`
- `/skills`로 목록, `/skill-doctor`로 스킬별 컨텍스트 비용 확인

## 3. 서브에이전트 (Subagents)
메인 대화와 **별도 컨텍스트**에서 일하는 보조 AI. 메인 대화가 지저분해지지 않는다.
- "서브에이전트로 이 레포에서 날짜 처리하는 곳 다 찾아줘" 처럼 시키면 됨
- `.claude/agents/<이름>.md`로 역할 고정 (예: 읽기만 하는 코드 리뷰어)
- `/subtask` 로 현재 맥락 가진 채로 따로 시키기

## 4. 훅 (Hooks)
특정 순간에 **무조건 실행되는 스크립트**. CLAUDE.md는 "부탁", 훅은 "강제".
| 이벤트 | 예 |
|---|---|
| `PreToolUse` | 위험한 명령(`rm -rf`) 실행 전 차단 |
| `PostToolUse` | 파일 수정 후 자동 포맷터·린트 |
| `Stop` | 응답 끝나면 테스트 돌리기, 알림 |
| `SessionStart` | 세션 시작 때 환경 정보 주입 |
- `/hooks`로 확인, 설정은 `settings.json`의 `hooks` 블록. 쉽게 하려면 `/update-config`로 "파일 고치면 prettier 돌리는 훅 추가해줘".

## 5. 플러그인 (Plugins)
스킬·에이전트·훅·MCP를 묶어 한 번에 설치.
```
/plugin            # 메뉴
/plugin install …  # 설치
```
- ⚠️ 커뮤니티 플러그인은 검증 안 된 것도 있으니 출처 확인

## 6. 설정 파일 위치
| 파일 | 범위 |
|---|---|
| `~/.claude/settings.json` | 내 모든 프로젝트 |
| `.claude/settings.json` | 프로젝트 (팀 공유, 커밋) |
| `.claude/settings.local.json` | 프로젝트 + 나만 (커밋 X) |

> 출처: [Claude Code 공식 문서](https://code.claude.com/docs), [Power user tips](https://support.claude.com/en/articles/14554000-claude-code-power-user-)
