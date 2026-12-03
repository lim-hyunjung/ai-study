# 02. Spring Boot에서 AI API 붙이기

> 구조: **Vue → (내) Spring Boot API → AI API.** 키는 서버에만.

```mermaid
flowchart LR
  V[Vue 화면] -- "POST /api/ai/explain" --> S[Spring Boot]
  S -- "x-api-key (서버 환경변수)" --> A[AI API]
  A --> S --> V
```

## 1. 설정
```yaml
# application.yml  (키는 환경변수로만!)
ai:
  api-key: ${ANTHROPIC_API_KEY}
  model: claude-sonnet-5-5
  max-tokens: 1024
```

## 2. 클라이언트 (RestClient, Spring Boot 3.2+)
```java
@Component
@RequiredArgsConstructor
public class AiClient {

    @Value("${ai.api-key}") private String apiKey;
    @Value("${ai.model}") private String model;
    @Value("${ai.max-tokens}") private int maxTokens;

    private final RestClient restClient = RestClient.builder()
            .baseUrl("https://api.anthropic.com")
            .build();

    public String ask(String system, String userMessage) {
        Map<String, Object> body = Map.of(
                "model", model,
                "max_tokens", maxTokens,
                "system", system,
                "messages", List.of(Map.of("role", "user", "content", userMessage))
        );

        JsonNode res = restClient.post()
                .uri("/v1/messages")
                .header("x-api-key", apiKey)
                .header("anthropic-version", "2023-06-01")
                .contentType(MediaType.APPLICATION_JSON)
                .body(body)
                .retrieve()
                .body(JsonNode.class);

        // content 배열에서 text 블록만 이어 붙이기
        StringBuilder sb = new StringBuilder();
        res.path("content").forEach(block -> {
            if ("text".equals(block.path("type").asText())) sb.append(block.path("text").asText());
        });
        return sb.toString();
    }
}
```

## 3. 서비스·컨트롤러
```java
@Service
@RequiredArgsConstructor
public class DefectExplainService {
    private final AiClient aiClient;

    private static final String SYSTEM = """
        너는 검사 결과를 현업 담당자에게 쉽게 설명하는 도우미야.
        3줄 이내로, 확실하지 않으면 '확인 필요'라고 답해.
        """;

    public String explain(String defectSummary) {
        // ⚠️ 고객사명·내부 식별자는 여기서 제거하거나 마스킹 후 전송
        return aiClient.ask(SYSTEM, defectSummary);
    }
}

@RestController
@RequestMapping("/api/ai")
@RequiredArgsConstructor
public class AiController {
    private final DefectExplainService service;

    @PostMapping("/explain")
    public Map<String, String> explain(@RequestBody Map<String, String> req) {
        return Map.of("answer", service.explain(req.get("text")));
    }
}
```

## 4. 실무에서 꼭 넣을 것
| 항목 | 이유 |
|---|---|
| 타임아웃 설정 | AI 응답은 수 초~수십 초 |
| 재시도 (429·5xx) | 일시적 실패 대응 |
| 입력 길이 제한 | 비용 폭탄 방지 |
| 사용량 로그 (`usage`) | 비용 추적 |
| 민감정보 마스킹 | 외부로 데이터 나가는 것 |
| 응답 캐시 | 같은 질문 반복 시 비용 절감 |

> 공식 Java SDK도 있다. 직접 HTTP로 한 번 짜보고 → SDK로 바꾸면 구조가 이해된다.
