# 08-claude-code

> **Claude Code = 터미널(또는 IDE·데스크톱·모바일)에서 쓰는 코딩 에이전트.**
> 채팅 AI가 "코드를 알려주는 선배"라면, Claude Code는 **내 컴퓨터에 앉아서 파일을 직접 읽고 고치고 명령을 실행하는 페어 프로그래머**.

| # | 파일 | 내용 |
|---|---|---|
| 1 | [01-getting-started.md](01-getting-started.md) | 설치, 실행 방법, 기본 사용 흐름, 권한 모드 |
| 2 | [02-commands.md](02-commands.md) | **슬래시 명령어 전체 정리** (⭐ 자주 쓰는 것 표시) |
| 3 | [03-shortcuts.md](03-shortcuts.md) | 키보드 단축키, `!` `@` 같은 입력 기호 |
| 4 | [04-claude-md.md](04-claude-md.md) | **CLAUDE.md 쓰는 법** + 템플릿 |
| 5 | [📂 commands/](commands/README.md) | **명령어 상세 9편**: 컨텍스트, 되감기, plan·goal·loop, 병렬, 리뷰·PR, 설정, 확장, remote-control, 사용량 |
| 6 | [06-extend.md](06-extend.md) | 확장 기능: MCP, 스킬, 서브에이전트, 훅, 플러그인 |
| 7 | [07-tools.md](07-tools.md) | 같이 쓰면 좋은 툴 종류·추천 |
| 8 | [08-orca.md](08-orca.md) | **Orca**로 여러 에이전트 병렬로 굴리기 |
| 9 | [09-workflow-tips.md](09-workflow-tips.md) | 실전 워크플로·팁 모음 |

## 30초 요약
```
1. 프로젝트 폴더에서 claude 실행
2. /init 으로 CLAUDE.md 생성 → 프로젝트 규칙 적어두기
3. Shift+Tab 으로 Plan 모드 → 계획 먼저 받기
4. 계획 OK면 실행 → /diff 로 바뀐 것 확인
5. 컨텍스트 차면 /compact, 주제 바뀌면 /clear
6. 자리 비울 땐 /remote-control → 폰으로 이어서
```

## ⚠️ 원칙
- 회사 코드·데이터를 넣기 전 **회사 보안 정책 확인**
- AI가 바꾼 코드는 **diff 보고, 돌려보고** 커밋
- `rm`, DB 변경, 배포 명령 같은 **되돌리기 어려운 작업은 직접 확인 후 허용**

> 출처: [Claude Code 공식 문서](https://code.claude.com/docs) (명령어·기능은 버전마다 바뀌니 `/help`, `/release-notes`로 최신 확인)
