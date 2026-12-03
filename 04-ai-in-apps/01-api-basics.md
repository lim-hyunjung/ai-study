# 01. AI API 호출 기초

> 채팅 화면 대신 **내 프로그램이 AI에게 HTTP 요청**을 보내고 답을 받는 것.
> **비유:** 식당(AI 회사)에 **전화 주문**. 메뉴(모델), 주문 내용(메시지), 최대 양(max_tokens)을 말하면 음식(응답)이 온다. 주문할 때 **회원번호(API 키)** 필요.

## 1. 요청 구조 (Claude Messages API 예시)
```http
POST https://api.anthropic.com/v1/messages
x-api-key: $ANTHROPIC_API_KEY
anthropic-version: 2023-06-01
content-type: application/json

{
  "model": "claude-sonnet-5-5",
  "max_tokens": 1024,
  "system": "너는 반도체 검사 결과를 쉽게 설명하는 도우미야.",
  "messages": [
    { "role": "user", "content": "결함 분류가 뭐야?" }
  ]
}
```
| 필드 | 의미 |
|---|---|
| `model` | 어떤 모델 쓸지 |
| `max_tokens` | 응답 최대 길이 (비용 상한) |
| `system` | 역할·규칙 (시스템 프롬프트) |
| `messages` | 대화 기록. `user` / `assistant` 번갈아 |

## 2. 응답 구조 (요약)
```json
{
  "content": [{ "type": "text", "text": "결함 분류란..." }],
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 35, "output_tokens": 210 }
}
```
- `usage`로 **토큰 = 비용** 확인. 로그로 남겨두면 비용 추적 가능.

## 3. AI는 기억이 없다 (Stateless)
- 대화를 이어가려면 **이전 메시지를 매번 다시** `messages`에 넣어 보내야 한다.
- 대화가 길어질수록 토큰(비용)이 늘어난다 → 오래된 건 요약해서 넣기.

## 4. API 키 관리 ⚠️⚠️
| ❌ | ✅ |
|---|---|
| 코드에 직접 `"sk-..."` | 환경변수 `ANTHROPIC_API_KEY` |
| `application.yml`에 키 쓰고 커밋 | `${ANTHROPIC_API_KEY}`로 참조 |
| 프론트(Vue)에서 직접 호출 | **반드시 백엔드 경유** (브라우저에선 키가 다 보인다) |
| `.env` 커밋 | `.gitignore`에 `.env` 추가 |
- 실수로 올렸으면: **즉시 키 폐기(재발급)** → 커밋 기록에서도 지워야 함 (삭제 커밋만으론 기록에 남음)

## 5. 실패 처리
| 상황 | 처리 |
|---|---|
| 429 (요청 너무 많음) | 잠시 기다렸다 재시도 (지수 백오프) |
| 5xx / 과부하 | 재시도 + 사용자에게 "잠시 후 다시" |
| 타임아웃 | 긴 응답은 **스트리밍**으로 (→ 03) |
| 이상한 답 | 응답 검증 로직 (형식 체크) |

## 6. 비용 감각
- 비용 = (입력 토큰 × 단가) + (출력 토큰 × 단가). 출력이 보통 더 비싸다.
- 줄이는 법: 작은 모델, 짧은 시스템 프롬프트, `max_tokens` 제한, 반복되는 긴 지시문은 프롬프트 캐싱.

> 정확한 모델명·가격·옵션은 [공식 문서](https://docs.claude.com)에서 확인 (자주 바뀜)
