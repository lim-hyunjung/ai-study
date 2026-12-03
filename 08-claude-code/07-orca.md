# 07. Orca — 여러 코딩 에이전트를 한 화면에서

> **Orca = 코딩 에이전트용 관제탑(Agent IDE).** 오픈소스(MIT) 데스크톱 앱.
> Claude Code 같은 CLI 에이전트를 **worktree별로 여러 개 병렬로** 돌리고, diff 리뷰·PR·모바일 알림까지 한 곳에서.
> **비유:** Claude Code 하나 = 요리사 한 명. Orca = **주방 여러 칸 + 주문 현황판**. 요리사마다 조리대(worktree)가 따로라 서로 안 부딪힌다.

## 1. 핵심 기능
| 기능 | 설명 | 나한테 쓸모 |
|---|---|---|
| **Parallel Worktrees** ⭐ | 작업마다 독립된 git worktree → 에이전트끼리 파일 충돌 없음 | 버그 수정 + 기능 개발 동시에 |
| **Chat / Terminal 전환** | 같은 에이전트를 채팅 UI 또는 원래 CLI로, 맥락 유지 | 터미널 부담될 때 채팅으로 |
| **Review AI Output** ⭐ | diff 보면서 **특정 줄에 메모** → 에이전트에게 피드백 전송 | 코드 리뷰처럼 지적 |
| **Git 연동** | diff로 커밋 메시지·PR 초안, 실패한 CI·리뷰 코멘트를 에이전트에 다시 전달 | PR 마무리 빠르게 |
| **Orchestrate Agents** | 큰 작업을 맡기면 쪼개서 워커 에이전트들을 각자 workspace에서 실행 | 대규모 리팩터링 |
| **Split Panes** | 에이전트·터미널·브라우저·diff 나란히 | 화면 하나로 |
| **Design Mode** | Orca 브라우저에서 요소 클릭 → HTML·스타일·selector 복사해 에이전트에 전달 | **Vue 화면 수정할 때** ⭐ |
| **GitHub·Linear 연동** | 이슈 보고 바로 workspace 시작 | 이슈 → 작업 연결 |
| **Mobile App** | 에이전트가 입력 필요하면 알림, 폰으로 답장 | 자리 비울 때 |
| **Run Anywhere** | SSH 호스트·원격 서버·클라우드 VM에서 실행 → 노트북 잠들어도 계속 | 긴 작업 |
| **Bots / 스케줄** | 슬랙·GitHub에서 봇에게 버그 수정 요청 → 테스트된 PR / 정해진 시각 자동 실행 | 반복 작업 |
| **Orca CLI** | 에이전트가 직접 worktree 생성·워커 실행·자동화 예약 | 고급 |
| 기타 | 파일 드래그앤드롭, 이미지·PDF·Markdown 미리보기, 음성 받아쓰기, 사용량·계정 추적 | |

- Claude Code, Codex, Gemini CLI 등 **터미널에서 도는 에이전트는 다 지원**.

## 2. 설치
- [orca.dev](https://orca.dev) 에서 다운로드 (Windows `.exe`, macOS `.dmg`, Linux AppImage)
- Mac Homebrew: `brew install --cask stablyai/orca/orca` (그냥 `orca`는 다른 프로그램이니 주의)
- 모바일 앱 설치 후 데스크톱과 페어링

## 3. 기본 워크플로
```mermaid
flowchart LR
  A[이슈/할 일] --> B[작업별 worktree 생성]
  B --> C[에이전트 시작 - Chat or Terminal]
  C --> D[diff 리뷰 + 줄 단위 메모]
  D -- 피드백 --> C
  D -- OK --> E[커밋·PR 초안]
  E --> F[CI 실패·리뷰 코멘트 → 에이전트에 다시 전달]
```

## 4. Orca 더 잘 쓰는 법 ⭐
1. **작업 1개 = worktree 1개.** 한 worktree에 여러 일 시키지 않기. 이름은 `fix-login-timeout`처럼 작업명으로.
2. **각 worktree에서도 CLAUDE.md가 읽힌다** → 프로젝트 CLAUDE.md 잘 써두면 모든 에이전트가 같은 규칙으로 일함. (`CLAUDE.local.md`는 worktree마다 없을 수 있으니 개인 규칙은 `~/.claude/CLAUDE.md`나 `@~/...` import로)
3. **병렬은 2~3개부터.** 처음부터 5개 띄우면 리뷰가 병목. "AI가 빨리 짜는 것"보다 "내가 리뷰하는 속도"가 한계다.
4. **서로 같은 파일을 건드리는 작업은 병렬로 하지 않기** → 머지 충돌.
5. **줄 단위 메모로 리뷰**: "이 함수 null 체크 빠짐"처럼 위치를 찍어주면 전체 다시 짜는 일이 줄어든다.
6. **Design Mode로 프론트 수정**: 말로 "저기 버튼"이라고 설명하지 말고 요소를 찍어서 정확한 selector·스타일을 넘기기.
7. **긴 작업 → Plan 먼저**: 에이전트에게 계획만 받고, 승인 후 실행시키면 엉뚱한 방향으로 오래 달리는 걸 막는다.
8. **모바일 알림 켜두기**: 권한 확인 대기로 멈춰 있는 시간을 줄인다.
9. **작업 끝난 worktree는 정리**: 머지 후 삭제해야 디스크·브랜치가 안 쌓인다.
10. **CI 실패는 그대로 에이전트에게**: 로그 복붙 대신 Orca의 "실패한 체크 보내기" 사용.

## 5. Orca vs 다른 방법
| 방법 | 장점 | 단점 |
|---|---|---|
| 터미널 여러 개 + `claude --worktree` | 가볍다, 추가 설치 X | 현황 파악·리뷰가 불편 |
| Claude Desktop 앱 | 공식, worktree 체크박스 | 다른 에이전트(Codex 등) 같이 관리 X |
| **Orca** | 여러 에이전트·worktree·리뷰·PR·모바일 통합 | 설치·학습 필요, 비공식 3rd-party |

## 6. 주의
- 3rd-party 앱이라 **회사 PC에 설치 전 보안 정책 확인**
- Bots·원격 실행은 코드가 외부 서버/VM에서 돌 수 있으니 회사 코드엔 신중히
- 기능이 빠르게 바뀌니 GitHub 변경 내역(changelog) 확인

> 출처: [stablyai/orca (GitHub)](https://github.com/stablyai/orca)
