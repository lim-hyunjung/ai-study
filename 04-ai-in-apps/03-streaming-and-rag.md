# 03. 스트리밍 응답 & RAG 기초

## 1. 스트리밍 — 글자가 타자 치듯 나오게
> 긴 답을 다 만들 때까지 기다리면 10초+ 빈 화면. **스트리밍**은 만들어지는 대로 조금씩 보낸다.

- API에 `"stream": true` → **SSE(Server-Sent Events)** 로 조각(`content_block_delta`)이 온다.
- 구조: AI API ─SSE→ Spring Boot ─SSE→ Vue

### Spring Boot (개념 코드)
```java
@GetMapping(value = "/api/ai/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public SseEmitter stream(@RequestParam String q) {
    SseEmitter emitter = new SseEmitter(60_000L);
    // 별도 스레드에서 AI API 스트림을 읽으며
    // 텍스트 조각마다 emitter.send(조각) → 끝나면 emitter.complete()
    return emitter;
}
```

### Vue 3
```vue
<script setup>
import { ref } from 'vue'
const answer = ref('')

function ask(q) {
  answer.value = ''
  const es = new EventSource(`/api/ai/stream?q=${encodeURIComponent(q)}`)
  es.onmessage = (e) => { answer.value += e.data }
  es.onerror = () => es.close()
}
</script>

<template>
  <pre class="whitespace-pre-wrap">{{ answer }}</pre>
</template>
```
- `EventSource`는 GET만 됨 → 긴 입력은 POST + `fetch` 스트림 읽기로.

## 2. RAG (Retrieval-Augmented Generation)
> **비유:** 시험 볼 때 **오픈북**. AI가 우리 회사 문서를 학습하지 않았으니, **질문할 때 관련 페이지를 찾아서 같이 준다.**

```mermaid
flowchart LR
  Q[질문] --> R[내 문서에서 관련 부분 검색]
  R --> P["프롬프트 = 질문 + 찾은 문서 조각"]
  P --> L[LLM]
  L --> A["답변 + 출처"]
```

### 단계
| 단계 | 하는 일 | 도구 예 |
|---|---|---|
| 1. 쪼개기 (Chunking) | 문서를 몇 문단씩 자르기 | |
| 2. 임베딩 | 조각을 **의미 숫자 벡터**로 변환 | 임베딩 API |
| 3. 저장 | 벡터 DB에 저장 | pgvector, 벡터 DB |
| 4. 검색 | 질문도 벡터로 → 비슷한 조각 상위 N개 | |
| 5. 생성 | "아래 문서만 근거로 답해. 없으면 모른다고" + 조각 | LLM |

### 품질 포인트
- **"문서에 없으면 모른다고 답해"** 를 꼭 넣기 (할루시네이션 방지)
- 답변에 **출처(문서명·섹션)** 같이 보여주기
- 조각 크기·개수 조절이 품질을 크게 좌우

## 3. 사이드 프로젝트 아이디어 (포트폴리오용)
| 아이디어 | 배우는 것 |
|---|---|
| 내 공부 레포(ops-cs-study)에 질문하는 챗봇 | RAG 전체 흐름 |
| 에러 로그 붙여넣으면 원인 후보 정리 | 프롬프트 설계, 구조화 출력 |
| 회의 메모 → 할 일 추출 → 캘린더 등록 | 도구 호출(Tool use) |
