# 04. CLAUDE.md 쓰는 법

> **CLAUDE.md = 새로 온 동료에게 주는 "우리 팀 온보딩 문서".**
> Claude는 매 세션 기억이 0에서 시작한다. CLAUDE.md는 **매 세션 시작할 때 자동으로 읽히는** 규칙·맥락 메모.

## 1. 어디에 두나 (범위별)
| 범위 | 위치 | 용도 | 공유 |
|---|---|---|---|
| **개인 (모든 프로젝트)** | `~/.claude/CLAUDE.md` | 내 말투·습관 ("한국어로 답해", "커밋 메시지 영어로") | 나만 |
| **프로젝트** ⭐ | `./CLAUDE.md` 또는 `./.claude/CLAUDE.md` | 빌드 명령, 구조, 코딩 규칙 | 팀 (git에 커밋) |
| **로컬 (이 프로젝트, 나만)** | `./CLAUDE.local.md` | 내 테스트 DB 주소, 개인 메모 → **`.gitignore` 필수** | 나만 |
| **조직** | 관리자가 배포 | 회사 보안 정책 | 전사 |

- 넓은 범위 → 좁은 범위 순으로 읽힌다 (프로젝트 규칙이 개인 규칙보다 나중에 = 더 구체적).
- 하위 폴더에 CLAUDE.md를 두면 그 폴더 파일을 다룰 때 같이 읽힌다. (예: `frontend/CLAUDE.md`)
- 다른 AI 도구용 `AGENTS.md`만 있으면 그걸 대신 읽는다.

## 2. 만드는 법
```bash
/init      # 프로젝트를 분석해서 CLAUDE.md 초안 생성 ⭐
/memory    # CLAUDE.md 열어서 편집, 자동 메모리 켜기/끄기
```
- 대화 중 Claude가 실수하면 → "**이거 CLAUDE.md에 규칙으로 추가해줘**" 가 제일 쉬운 방법.

## 3. 무엇을 쓰나 / 쓰지 말아야 하나
| ✅ 쓸 것 | ❌ 쓰지 말 것 |
|---|---|
| 빌드·테스트·실행 **명령어** | 코드 보면 아는 것 (파일 목록 전체 등) |
| 폴더 구조 **핵심만** | 길고 일반적인 설명 ("깨끗한 코드를 작성하세요") |
| 팀 코딩 규칙 (네이밍, 레이어 규칙) | 비밀번호, API 키, 서버 주소 ⚠️ |
| "하지 말 것" (예: 특정 폴더 수정 금지) | 자주 바뀌는 정보 |
| 자주 틀리는 것과 올바른 방법 | 한 번만 쓸 작업 지시 |

## 4. 잘 쓰는 원칙
1. **짧게: 200줄 이하 목표.** 길수록 컨텍스트를 먹고 규칙을 덜 지킨다.
2. **구체적으로:** "테스트 잘 해" ❌ → "`./gradlew test` 통과 후 커밋" ✅
3. **명령형 + 이유:** "Service에서 Repository 직접 호출 금지 (트랜잭션 관리 때문)"
4. **강조는 아껴서:** 정말 중요한 것만 `IMPORTANT`, `반드시`
5. **실수할 때마다 1줄 추가** → 점점 팀에 맞는 문서가 된다.
6. 강제가 필요하면 CLAUDE.md가 아니라 **훅·권한 설정**으로 (CLAUDE.md는 "부탁", 설정은 "규칙").

## 5. 파일 나누기
### `@` 로 다른 파일 불러오기
```markdown
# 프로젝트 개요는 @README.md 참고
# API 규칙: @docs/api-conventions.md
```
- 상대경로는 **CLAUDE.md 위치 기준**. 최대 4단계까지 연쇄 import.
- 불러온 파일도 같이 로딩되니 **용량 절약은 안 된다** (정리용).
- 경로를 글자로만 쓰고 싶으면 백틱으로: `` `@README` ``

### `.claude/rules/` 로 주제별 분리
```
.claude/
├── CLAUDE.md
└── rules/
    ├── code-style.md
    ├── testing.md
    └── vue-components.md   ← 특정 파일에만 적용 가능
```
```markdown
---
paths:
  - "frontend/src/**/*.vue"
---
# Vue 컴포넌트 규칙
- <script setup> + Composition API 사용
- props는 defineProps 타입 선언
```
→ `paths`를 걸면 **그 파일 작업할 때만** 읽혀서 컨텍스트 절약.

### 자동 메모리 (Auto memory)
- Claude가 내 수정·선호를 **스스로** 메모 (`MEMORY.md`, 앞부분 200줄/25KB까지 로딩)
- `/memory`에서 켜고 끄고 내용 확인

## 6. 템플릿 (Spring Boot + Vue 3 프로젝트 예시)
```markdown
# 프로젝트 개요
반도체 제조 도메인 웹 시스템. 백엔드 Spring Boot, 프론트 Vue 3.

## 명령어
- 백엔드 빌드: `./gradlew build`
- 백엔드 테스트: `./gradlew test`
- 프론트 개발 서버: `cd frontend && npm run dev`
- 프론트 린트: `cd frontend && npm run lint`

## 구조
- `backend/src/main/java/.../controller` — REST API (요청 검증만)
- `backend/.../service` — 비즈니스 로직, 트랜잭션은 여기서
- `backend/.../mapper` — MyBatis 매퍼 (SQL은 resources/mapper/*.xml)
- `frontend/src/views` — 화면, `frontend/src/components` — 공통 컴포넌트

## 코딩 규칙
- Controller에서 Mapper 직접 호출 금지 → 반드시 Service 경유
- 새 API는 기존 공통 응답 형식 따르기
- Vue는 Composition API + `<script setup>`
- 날짜는 서버 UTC 저장, 화면에서 KST 변환

## 하지 말 것
- IMPORTANT: DB 스키마 변경 SQL은 작성만 하고 실행하지 말 것
- `application-prod.yml` 수정 금지
- 테스트 실패 상태로 커밋 금지

## 작업 방식
- 큰 변경은 먼저 계획을 보여주고 확인받기
- 커밋 메시지: `feat: ...`, `fix: ...` 형식
```

## 7. 개인용 `~/.claude/CLAUDE.md` 예시
```markdown
- 답변은 한국어로, 코드 주석은 한국어
- 설명은 비유 먼저, 그다음 기술 용어
- 커밋 전에 항상 diff 요약 보여주기
```

## 8. 안 지켜질 때 체크
- [ ] 200줄 넘지 않나? → rules로 쪼개기
- [ ] 서로 모순되는 규칙 없나?
- [ ] 너무 추상적이지 않나?
- [ ] `/memory`로 실제 로딩된 파일 확인했나?
- [ ] `/doctor`로 CLAUDE.md 진단해봤나?

> 출처: [How Claude remembers your project (공식 문서)](https://code.claude.com/docs/en/memory)
