# 06. Claude Code와 같이 쓰는 툴 — 종류와 추천

> Claude Code는 혼자보다 **작업대(에디터·터미널)**, **눈(브라우저)**, **손(외부 서비스)**, **관제탑(멀티 에이전트 관리)** 을 붙였을 때 훨씬 강해진다.

## 1. 툴 종류 한눈에
| 분류 | 역할 | 대표 툴 | 내 추천도 |
|---|---|---|---|
| **에디터 연동** | diff를 에디터에서 보며 작업 | VS Code 확장, JetBrains(IntelliJ) 플러그인 | ⭐⭐⭐ |
| **에이전트 관리 앱 (ADE)** | 여러 에이전트·worktree를 한 화면에서 | **Orca**, Claude Desktop 앱 | ⭐⭐⭐ (→ [07-orca.md](07-orca.md)) |
| **터미널** | 세션 여러 개 띄우기 | Windows Terminal, iTerm2, tmux | ⭐⭐ |
| **브라우저 검증** | 프론트 화면을 AI가 직접 열어 테스트 | Claude in Chrome (`/chrome`) | ⭐⭐⭐ (Vue 작업에 필수) |
| **Git·GitHub** | PR·이슈·CI 연동 | `gh` CLI, GitHub 앱(`/install-github-app`) | ⭐⭐⭐ |
| **MCP 서버** | 외부 서비스 연결 | GitHub, 문서 검색, 브라우저 자동화, DB(읽기전용) | ⭐⭐ |
| **원격·모바일** | 자리 비워도 이어서 | Remote Control, Claude 모바일 앱 | ⭐⭐ |
| **노트·지식** | 공부·결정 기록 | GitHub 레포(이 레포!), 노션 | ⭐⭐ |

## 2. 내 환경 기준 추천 조합 (Spring Boot + Vue 3, Windows)
```
IntelliJ (백엔드)  ┐
VS Code (프론트)    ├─ Claude Code 확장/플러그인 → 에디터 안에서 diff 확인
Orca               ┘─ 큰 작업은 worktree 나눠서 병렬로
Claude in Chrome   ── Vue 화면 바꾼 뒤 직접 열어서 확인
gh CLI             ── PR 생성·리뷰 코멘트 반영
Remote Control     ── 퇴근 후 폰으로 이어서
```

## 3. 툴 고르는 기준
| 질문 | 답이 YES면 |
|---|---|
| 한 번에 작업 1개만 하나? | 에디터 확장 + 터미널로 충분 |
| 작업 2개 이상 동시에? | **Orca / worktree** |
| 프론트 화면 작업이 많나? | **Claude in Chrome** |
| PR 리뷰·CI 대응이 많나? | **gh CLI + GitHub 앱** |
| 외부 서비스 데이터가 필요하나? | **MCP** |

## 4. 주의
- 회사 코드라면 **외부 서비스 연동(MCP, 클라우드 세션) 전에 보안 정책 확인**
- 툴을 많이 붙일수록 컨텍스트·권한이 커진다 → **필요한 것만**
- API 키·토큰은 환경변수로, **절대 레포에 커밋 X**
