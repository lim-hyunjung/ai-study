# 03. 단축키와 입력 기호

## ⭐ 꼭 외울 것
| 키 | 하는 일 |
|---|---|
| `Esc` | Claude **중단**. 하던 작업은 유지되니까 방향 바꿔서 다시 지시하면 됨 |
| `Esc` `Esc` | 입력 지우기 / 비어 있으면 **되감기(rewind)** |
| `Shift+Tab` | **권한 모드 순환** (Manual → 수정 자동 허용 → Plan …) |
| `Ctrl+C` | 중단 / 입력 지우기 / 두 번 누르면 종료 |
| `Ctrl+R` | 예전에 친 프롬프트 검색 |
| `Ctrl+V` (윈도우 `Alt+V`) | **스크린샷 붙여넣기** (에러 화면 그대로 보여주기) |
| `Ctrl+B` | 오래 걸리는 명령을 **백그라운드로** (예: 서버 실행) |
| `Ctrl+O` | 상세 보기 (어떤 도구를 썼는지 다 보임) |
| `Ctrl+G` | 긴 프롬프트를 **에디터에서** 쓰기 |

## 입력 기호
| 기호 | 하는 일 | 예 |
|---|---|---|
| `/` | 명령·스킬 | `/clear` |
| `!` | **셸 명령 바로 실행**, 결과를 Claude도 봄 | `! git status`, `! ./gradlew test` |
| `@` | **파일 경로 지정** (자동완성) | `@src/main/.../UserService.java 리팩터링해줘` |
| `?` | (빈 입력에서) 단축키 도움말 | |

## 그 밖에
| 키 | 하는 일 |
|---|---|
| `Ctrl+T` | Claude의 할 일 체크리스트 보기/숨기기 |
| `Ctrl+L` | 화면 다시 그리기 (깨졌을 때) |
| `Ctrl+S` | 쓰던 프롬프트 잠깐 숨기기/복원 |
| `Alt+P` (Mac `Option+P`) | 모델 전환 |
| `Alt+T` (Mac `Option+T`) | 확장 사고(thinking) 켜기/끄기 |
| `Alt+O` (Mac `Option+O`) | 빠른 모드 |
| `Ctrl+A` / `Ctrl+E` | 줄 처음 / 끝 |
| `Ctrl+U` / `Ctrl+K` | 줄 앞 / 뒤 지우기 |
| `Ctrl+W` | 단어 하나 지우기 |
| `Ctrl+_` | 입력 실행 취소 |

## 줄바꿈 (여러 줄 프롬프트)
- `\` + `Enter`
- `/terminal-setup` 실행하면 VS Code 등에서 `Shift+Enter` 사용 가능

> Mac에서 `Option` 단축키가 안 되면 터미널 설정에서 Option을 Meta로 바꿔야 한다.
> 출처: [대화형 모드 공식 문서(한국어)](https://code.claude.com/docs/ko/interactive-mode)
