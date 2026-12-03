# 05. 검토·검증·배포(Git) 명령어

> 코드 짜는 것보다 **"제대로 됐는지 확인"** 이 AI 시대 개발자의 핵심 역할. 이 명령어들이 그 도구.

## `/diff` ⭐ — 변경사항 보기
- 작업 트리의 변경사항 (Claude가 고친 것 포함)을 diff로.
- **커밋 전 무조건.**

## `/code-review` ⭐ (스킬, 별칭 `/review`) — 버그 리뷰
```
/code-review                 # 현재 diff 리뷰
/code-review high            # 더 깊게 (low ~ max, ultra)
/code-review --fix           # 찾은 문제 직접 고치기까지
/code-review 1234            # PR 번호로
/code-review high feature/x  # 브랜치 지정
/code-review --comment       # 결과를 GitHub PR / GitLab MR 코멘트로
/code-review ultra           # 클라우드에서 여러 에이전트로 심층 리뷰
```
- 기본은 **정확성 버그** 중심. 레벨이 높으면 정리 포인트도.
- `--max-findings n` 으로 지적 개수 조절

## `/security-review` 🔸 — 보안 리뷰
- 현재 브랜치 vs 원격 기본 브랜치의 차이를 보안 관점으로: **SQL 인젝션, 인증·권한, 데이터 노출** 등
- `origin` 리모트 필요
- 로그인·권한·파일 업로드·쿼리 만지는 작업 후엔 꼭

## `/simplify [대상]` 🔸 (스킬) — 코드 정리
- 리뷰 에이전트 4개가 병렬로: **기존 헬퍼 재사용, 단순화, 효율, 추상화 수준**
- 고치기까지 적용. **버그는 안 찾음** → 버그는 `/code-review`

| | `/code-review` | `/simplify` | `/security-review` |
|---|---|---|---|
| 찾는 것 | 버그 | 중복·복잡함 | 보안 취약점 |
| 고치기 | `--fix` 시 | 기본 적용 | X (보고) |

## `/verify` · `/run` (스킬) — 실제로 띄워서 확인
- 테스트·타입체크만 믿지 말고 **앱을 빌드·실행해서 동작을 관찰**
- `/run-skill-generator`: 내 프로젝트 실행 방법을 스킬로 학습시켜 두기
- 프론트는 `/chrome`(Claude in Chrome) 켜고 "화면 열어서 확인해줘"

## `/ship [레벨] [pr]` 🔸 (스킬) — PR까지 한 번에
1. 커밋·푸시
2. PR 없으면 생성
3. 리뷰 실행
4. **PR을 지켜보면서** 리뷰 피드백·CI 실패에 수정 푸시
- `/ship stop` 으로 감시 종료

## `/steward [pr]` (스킬) — PR 지키기만
- 리뷰 없이 **열린 PR 감시 + 피드백·CI 대응**만. `/steward stop`

## `/autofix-pr [프롬프트]` — 클라우드에서 PR 감시
- 클라우드 세션이 현재 브랜치 PR을 지켜보다 CI 실패·리뷰 코멘트에 수정 푸시 (내 PC 꺼져도)

## `/install-github-app` — GitHub 연동
- Claude GitHub 앱 설치 + (선택) GitHub Actions 설정
- 이후 PR·이슈에서 `@claude` 멘션으로 요청

## 💡 PR 전 추천 순서
```
/diff → /code-review --fix → /simplify → (보안 관련이면) /security-review → 테스트 → 커밋
```
- 회사 GitLab이면 `--comment`로 MR에 리뷰 코멘트 가능 (정책 확인)
