# 📂 commands — Claude Code 명령어 상세

> 한 장짜리 치트시트는 [../02-commands.md](../02-commands.md). 여기는 **명령어별로 언제·어떻게·주의점**까지.
> ⭐ 매일 · 🔸 알아두면 좋음

| # | 파일 | 담긴 명령어 |
|---|---|---|
| 1 | [01-session-context.md](01-session-context.md) | ⭐`/clear` ⭐`/compact` ⭐`/context` ⭐`/btw` `/recap` 🔸`/rename` 🔸`/export` 🔸`/copy` `/autocompact` |
| 2 | [02-rewind-resume.md](02-rewind-resume.md) | ⭐`/rewind` ⭐`/resume` 🔸`/branch` `/fork` `/teleport` `/desktop` |
| 3 | [03-plan-goal-loop.md](03-plan-goal-loop.md) | ⭐`/plan` 🔸`/goal` 🔸`/loop` 🔸`/schedule` + 1회성 알림 |
| 4 | [04-background-parallel.md](04-background-parallel.md) | 🔸`/subtask` `/background` `/fork` `/tasks` `/batch` `/list-agents` + worktree |
| 5 | [05-review-ship.md](05-review-ship.md) | ⭐`/diff` ⭐`/code-review` 🔸`/security-review` 🔸`/simplify` `/verify` 🔸`/ship` `/steward` `/autofix-pr` |
| 6 | [06-setup-config.md](06-setup-config.md) | ⭐`/init` ⭐`/memory` ⭐`/permissions` ⭐`/model` ⭐`/effort` 🔸`/config` 🔸`/add-dir` 🔸`/doctor` `/statusline` … |
| 7 | [07-extensions.md](07-extensions.md) | 🔸`/mcp` `/skills` `/agents` `/hooks` 🔸`/plugin` 🔸`/chrome` + 내 스킬 만들기 |
| 8 | [08-remote-control.md](08-remote-control.md) | ⭐`/remote-control` (`/rc`) — 폰·브라우저에서 내 PC 세션 조종 |
| 9 | [09-info-usage.md](09-info-usage.md) | ⭐`/usage` 🔸`/insights` 🔸`/powerup` `/help` `/release-notes` |

## 작업 흐름으로 보는 명령어 지도
```mermaid
flowchart TD
  S["첫날: /init → /memory → /mcp → /permissions"] --> T
  T["작업 중: /plan → /model·/effort → /context·/compact → /btw"] --> P
  P["병렬: /subtask · /background · /batch · /tasks"] --> R
  R["출시 전: /diff → /code-review → /simplify → /security-review → /ship"] --> B
  B["세션 사이: /clear · /resume · /branch · /fork · /teleport · /rc"]
  X["문제 생기면: /rewind · /doctor · /debug"]
```

## 몰라도 되는 것 (참고)
`/stickers` `/radio` `/passes` `/heapdump` `/setup-bedrock` `/setup-vertex` 디자인·슬라이드 관련 스킬(`/design` `/slides` `/whiteboard` `/motion`) 등은 필요할 때 `/help`로 확인.

> 명령어는 버전마다 추가·삭제된다. 출처: [Commands 공식 문서](https://code.claude.com/docs/en/commands)
