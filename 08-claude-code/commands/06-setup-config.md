# 06. 프로젝트 설정·환경 명령어

## 첫날 세팅 순서 (공식 권장 흐름)
```
/init → /memory → /mcp → (서브에이전트 만들기) → /permissions
```

## `/init` ⭐ — CLAUDE.md 생성
- 프로젝트를 분석해서 **CLAUDE.md 초안** 생성 (빌드 명령, 구조, 규칙)
- 다른 AI 도구(Codex, Gemini CLI) 설정이 있으면 가져올지 물어봄
- `CLAUDE_CODE_NEW_INIT=1` 환경변수 → 스킬·훅·개인 메모리까지 대화형으로 설정
- 작성법 → [../04-claude-md.md](../04-claude-md.md)

## `/memory` ⭐ — 메모리 편집
- CLAUDE.md 파일들 열어서 편집, **자동 메모리 켜기/끄기**, 자동 메모리 내용 보기

## `/permissions` ⭐ — 허용·거부 규칙 (`/allowed-tools`)
- 범위별(개인/프로젝트/로컬) 규칙 보기·추가·삭제, 작업 폴더 관리, auto 모드 거부 기록
```json
"allow": ["Bash(./gradlew test*)", "Bash(npm run *)"],
"deny":  ["Bash(rm -rf*)", "Read(./.env)"]
```
- `/fewer-permission-prompts` (스킬): 내가 자주 승인한 읽기 명령을 분석해 **허용 목록 자동 추천**
- `/auto-mode-setup`: auto 모드 환경 설정 초안

## `/config [키=값]` 🔸 — 설정 화면 (`/settings`)
```
/config                 # 설정 UI
/config theme=dark
/config model=sonnet
/config --help          # 바꿀 수 있는 키 목록
```
- 자주 쓰는 항목: 테마, 에디터 모드(vim), **Remote Control 자동 연결**, 외부 에디터에 이전 답변 표시

## `/update-config [요청]` (스킬) — 말로 설정 바꾸기
```
/update-config 파일 수정할 때마다 prettier 돌리는 훅 추가해줘
/update-config ./gradlew test 명령은 항상 허용
```

## 모델·사고
| 명령 | 설명 |
|---|---|
| `/model [모델]` ⭐ | 모델 변경 + 기본값 저장. 목록에서 `s` 누르면 **이번 세션만** |
| `/effort low~max\|auto` ⭐ | 생각 깊이. `max`는 세션 한정. 어려운 디버깅은 높게 |
| `/fast [on\|off]` | 빠른 모드 |
| `/advisor [모델]` | 중요한 순간에 다른 모델에게 조언받는 도구 켜기 |

## 작업 폴더
| 명령 | 설명 |
|---|---|
| `/add-dir <경로>` 🔸 | 다른 폴더도 접근 (예: 백엔드 레포에서 프론트 레포도) |
| `/cd <경로>` | 대화 유지하고 작업 폴더 이동 |

## 화면·입력
| 명령 | 설명 |
|---|---|
| `/terminal-setup` 🔸 | VS Code 등에서 `Shift+Enter` 줄바꿈 |
| `/statusline` | 하단 상태줄 (브랜치, 모델, 사용량 등) 말로 설정 |
| `/theme`, `/color` | 테마, 프롬프트 바 색 (세션 구분용) |
| `/tui fullscreen` | 깜빡임 없는 전체화면 렌더러 |
| `/focus` | 마지막 프롬프트·요약·최종 답만 보는 집중 보기 |
| `/keybindings` | 단축키 파일 편집 |
| `/output-style [스타일]` 🔸 | 답변 스타일 (공부할 땐 Explanatory·Learning) |
| `/voice` | 음성 받아쓰기 |

## 진단
| 명령 | 설명 |
|---|---|
| `/doctor` 🔸 | 설치·설정·확장·CLAUDE.md 문제 진단 후 수정 제안 (`/checkup`) |
| `/doctor prompt-audit` | CLAUDE.md 등 지시문 감사 |
| `/debug [설명]` | 디버그 로그 켜고 문제 분석 |
| `/status` | 버전·모델·계정·연결 |
| `/login`, `/logout` | 로그인 |
