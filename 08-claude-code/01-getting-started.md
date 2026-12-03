# 01. 시작하기

## 1. 어디서 쓸 수 있나
| 환경 | 특징 | 이럴 때 |
|---|---|---|
| **터미널 (CLI)** | 기본형. 모든 기능 다 됨 | 메인 |
| **VS Code / JetBrains(IntelliJ) 확장** | 에디터 안에서 diff 보면서 작업 | Spring Boot는 IntelliJ, Vue는 VS Code |
| **Desktop 앱** | GUI, 웹서버 띄우고 테스트, worktree 체크박스 | 터미널 부담될 때 |
| **웹 (claude.ai/code)·모바일 앱** | 클라우드 세션 or Remote Control로 내 PC 세션 조종 | 외출 중 |

## 2. 실행 방법
```bash
claude                       # 대화형 세션 시작 (현재 폴더가 작업 폴더)
claude "이 프로젝트 구조 설명해줘"   # 첫 질문과 함께 시작
claude -c                    # 이 폴더의 마지막 대화 이어서 (--continue)
claude -r                    # 예전 대화 골라서 이어서 (--resume)
claude -p "README 요약해줘"   # 한 번 답하고 끝 (스크립트·자동화용)
claude --worktree feature-x  # 별도 git worktree에서 시작 (병렬 작업)
claude --remote-control      # 시작부터 원격 조종 켜기 (--rc)
claude --name "버그수정"       # 세션 이름 붙이기
```

## 3. 기본 작업 흐름
```mermaid
flowchart LR
  A[질문/지시] --> B[Claude가 파일 읽기·검색]
  B --> C[계획 제시]
  C --> D{내가 확인}
  D -- OK --> E[파일 수정·명령 실행]
  D -- 수정 --> C
  E --> F["diff 확인·테스트"]
  F --> G[커밋]
```

## 4. 권한 모드 (`Shift+Tab`으로 순환) ⭐
| 모드 | 하는 일 | 언제 |
|---|---|---|
| **default (Manual)** | 파일 수정·명령 실행할 때마다 물어봄 | 처음, 중요한 코드 |
| **acceptEdits** | 파일 수정은 자동 허용, 명령은 물어봄 | 계획 확인 후 구현 단계 |
| **plan** | 읽기만 하고 **계획만** 세움. 수정 안 함 | 큰 작업 시작 전 ⭐ |
| **auto** | 분류기가 안전한 건 자동 허용 | 익숙해진 뒤 |

> 꿀팁: **Plan 모드로 계획 → 계획 다듬기 → acceptEdits로 구현** 이 가장 안전하고 빠르다.

## 5. 권한 허용 목록 만들기
매번 "허용?" 누르기 귀찮으면 `/permissions` 또는 `.claude/settings.json`에 허용 규칙:
```json
{
  "permissions": {
    "allow": ["Bash(./gradlew test*)", "Bash(npm run lint*)", "Bash(git status)"],
    "deny":  ["Bash(rm -rf*)", "Read(./.env)"]
  }
}
```
- `/fewer-permission-prompts`: 내가 자주 허용한 읽기 명령을 분석해서 허용 목록을 추천해준다.

## 6. 모델·생각 깊이
| 명령 | 설명 |
|---|---|
| `/model` | 모델 변경 (복잡한 작업은 상위 모델, 단순 작업은 빠른 모델) |
| `/effort low~max` | 생각 깊이. 복잡한 디버깅은 높게 |
| `/fast` | 빠른 모드 토글 |
| `/usage` | 사용량·한도 확인 |
