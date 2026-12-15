---
name: test
description: 지정된 클래스의 JUnit 5 테스트 코드를 Kotlin 으로 생성합니다. Service 단위(MockK), Controller(@WebMvcTest), Repository 통합(Testcontainers), 여러 API 를 잇는 흐름 테스트 중 적합한 유형을 선택하여 작성합니다.
argument-hint: "<클래스명>"
---

# 테스트 코드 생성

지정된 클래스에 대한 테스트 코드를 작성해주세요.

## 사전 준비

시작 전 반드시 아래를 읽으세요:
- `.claude/rules/testing.md` — 테스트 규칙
- `src/test/kotlin/com/example/api/todo/` — 기존 테스트 패턴 (`TodoServiceTest`, `TodoControllerTest`, `TodoServiceCacheTest`)
- `src/test/kotlin/com/example/api/domain/repository/TodoRepositoryTest.kt` — Repository 통합 테스트
- `src/test/kotlin/com/example/api/support/` — `IntegrationTestSupport`, `ImportSecurityConfig`, `WithLoginMember`
- 대상 클래스 소스 코드 전체 + 직접 의존하는 클래스

## 테스트 유형 선택

| 대상 | 테스트 유형 | 구성 |
|------|-----------|------|
| Service | **단위 테스트** | Spring 없이 `mockk<...>()` 로 의존성을 만들고 생성자에 넘긴다 |
| Service 의 캐시·트랜잭션 동작 | **통합 테스트** | `IntegrationTestSupport` 상속 (`TodoServiceCacheTest` 참고) |
| Controller | **슬라이스 테스트** | `@WebMvcTest(XxxController::class)` + `@ImportSecurityConfig` + `@MockkBean` + MockMvc Kotlin DSL |
| Repository (JPA, Kotlin JDSL) | **통합 테스트** | `IntegrationTestSupport` 상속 + 클래스에 `@Transactional` |
| 여러 API 를 잇는 흐름 | **흐름 테스트** | `@AutoConfigureMockMvc` + `IntegrationTestSupport` (`auth/AuthFlowTest` 참고) |
| Spring 빈이 필요 없는 클래스 | **단위 테스트** | 어노테이션 없음 |

## 필수 준수 규칙

### 공통
- 함수명은 백틱 한글 문장 (`` fun `존재하지 않는 ID 면 TODO_NOT_FOUND 를 던진다`() ``), `@DisplayName` 불필요
- 정상 케이스 + 예외·엣지 케이스 모두 포함
- 단언은 AssertJ `assertThat`. 예외는 `val e = assertThrows<ApiException> { ... }` 로 받아 `e.apiStatus` 를 단정한다
- 엔티티 ID 는 `ReflectionTestUtils.setField(entity, "id", 1L)` 로 넣는다
- `X::class.java` 를 넘기는 API 에 reified 확장 함수가 있으면 그것을 쓴다

### Controller 슬라이스 테스트
- 인증된 요청은 클래스나 메서드에 `@WithLoginMember(id = 회원 번호)`. `@WithMockUser` 는 쓰지 않는다
- 요청 경로에 context-path(`/api`)를 붙이지 않는다
- 응답 검증: `jsonPath("$.statusCode") { value("OK") }`, 데이터는 `jsonPath("$.data.필드명") { value(기댓값) }`
- 쿼리 파라미터 enum 은 소문자 값(`status=completed`)으로 보낸다

### 통합 테스트
- Docker 가 없으면 `IntegrationTestSupport` 하위 테스트는 건너뛴다
- 하위 클래스에 `@MockkBean`·`@DynamicPropertySource` 를 더하지 않는다 (컨텍스트를 새로 띄워 느려진다). 목이 필요하면 베이스에 둔다
- 테스트 데이터는 테스트 안에서 만든다. 시드 회원으로 로그인만 하는 것은 허용
- 비동기 결과(SSE, Pub/Sub)는 Awaitility 로 기다린다

## 파일 위치

```
src/test/kotlin/com/example/api/{패키지}/{계층}/{클래스명}Test.kt
```

## 후처리

파일 생성 후:
1. `./gradlew ktlintFormat`
2. 생성한 테스트 실행: `./gradlew test --tests "{테스트 클래스 FQCN}"` (통합 테스트는 Docker 필요)
3. `./gradlew ktlintCheck detekt` 실행
4. 오류 발생 시 분석하여 수정 후 재실행

---

대상 클래스: $ARGUMENTS
