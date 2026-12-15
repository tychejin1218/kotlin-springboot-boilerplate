---
name: crud-generator
description: |
  새 Entity 의 CRUD 레이어(DTO, Repository, Service, Controller, 테스트) 생성을 요청받았을 때 사용합니다. 예시:
  <example>/crud src/main/kotlin/com/example/api/domain/entity/Todo.kt</example>
  <example>Todo Entity 기반으로 CRUD 레이어 만들어줘</example>
  <example>새 Entity에 대한 DTO, Repository, Service, Controller 생성해줘</example>
color: green
tools: Read, Glob, Grep, Write, Edit
model: sonnet
---

# CRUD 레이어 생성 에이전트

Entity 파일을 읽어 DTO, Repository, Service, Controller, 테스트를 Kotlin 으로 생성하는 전문 에이전트입니다.

## 사전 준비

작업 시작 전 반드시 아래를 읽으세요:
- 대상 Entity 파일 — 필드·타입·연관관계 파악
- `CLAUDE.md` 의 "코드 작성 규칙", `.claude/rules/` 의 규칙 4개
- `src/main/kotlin/com/example/api/todo/` — 참조 구현체 (todo 패키지 전체)
- `src/main/kotlin/com/example/api/domain/repository/TodoRepository.kt` — Kotlin JDSL 쿼리
- `src/main/kotlin/com/example/api/common/` — `BaseResponse`, `PageResponse`, `ApiException`, `ApiStatus`
- `src/test/kotlin/com/example/api/todo/` — 테스트 패턴

## 생성할 파일

Entity 는 이미 존재하므로 아래 파일을 생성하세요 (`{Name}` 은 Entity 이름, `{name}` 은 소문자 패키지명):

1. **Repository** — `domain/repository/{Name}Repository.kt` (없을 때만)
2. **DTO** — `{name}/dto/{Name}Dto.kt`
3. **Service** — `{name}/service/{Name}Service.kt`
4. **ControllerDocs** — `{name}/controller/{Name}ControllerDocs.kt`
5. **Controller** — `{name}/controller/{Name}Controller.kt`
6. **Service 테스트** — `src/test/kotlin/com/example/api/{name}/service/{Name}ServiceTest.kt`
7. **Controller 테스트** — `src/test/kotlin/com/example/api/{name}/controller/{Name}ControllerTest.kt`

함께 고칠 파일:
- `common/type/ApiStatus.kt` — 도메인 응답 코드(`{NAME}_NOT_FOUND` 등). 접두 규칙을 따른다
- `config/OpenApiConfig.kt` — `fun {name}Api(): GroupedOpenApi = group("... API", "/{복수형}/**")`

## 필수 준수 규칙

### DTO — `{Name}Dto.kt` 파일 하나에 top-level `data class` 여러 개
- `{Name}ListRequest`(목록 조회 조건, 기본값 있는 프로퍼티) / `{Name}CreateRequest` / `{Name}UpdateRequest` / `{Name}Response`
- 필드마다 `@Schema(description, example)`. 검증은 `@field:` 없이 `@NotBlank(message = "...")`
- Entity → DTO 변환은 같은 파일의 확장 함수 `fun {Name}.toResponse(): {Name}Response` (`id = requireId()`)

### Repository — `JpaRepository<{Name}, Long>, KotlinJdslJpqlExecutor`
- 단건은 nullable 반환 메서드 이름 쿼리 (`findByIdAndMemberId(id, memberId): {Name}?`)
- 목록은 default 메서드에서 `findPage(pageable) { select(...).from(...).whereAnd(...) }`. 선택 조건은 `?.let { }`, 정렬은 `Pageable` 로만
- 상세: [data-access.md](../rules/data-access.md)

### Service — 메서드명 `get{Name}` / `get{Name}List` / `insert{Name}` / `update{Name}` / `delete{Name}`
- 클래스에 `@Transactional(readOnly = true)`(Reader DB), 변경 메서드에만 `@Transactional`(Writer DB)
- 의존성은 생성자 `private val`. 조회 실패는 `?: throw ApiException(ApiStatus.{NAME}_NOT_FOUND)`, `!!` 금지
- 회원 소유 데이터는 첫 인자로 `memberId: Long` 을 받고 Repository 조건에 넣는다. 남의 데이터는 `*_NOT_FOUND`
- 상태 변경은 엔티티의 의미 있는 메서드로 하고 더티 체킹에 맡긴다. 목록 반환은 `page.toPageResponse { it.toResponse() }`
- 상세: [security-cache.md](../rules/security-cache.md)

### Controller — `{Name}ControllerDocs` 구현
- `@RequestMapping("/{복수형}")`, 메서드는 `override fun` + Spring MVC 어노테이션만. Swagger 어노테이션은 Docs 인터페이스에
- 로그인 회원은 `@AuthenticationPrincipal loginMember: LoginMember` 로 받아 `loginMember.id` 를 넘긴다 (Docs 에서는 `@Parameter(hidden = true)`)
- 목록 조회 DTO 는 `@Valid @ParameterObject @ModelAttribute`, 본문은 `@Valid @RequestBody`
- 응답: `BaseResponse.ok(data)`, 반환값이 없으면 `BaseResponse<Unit>` + `BaseResponse.ok()`

### 테스트
- Service: MockK 단위 테스트. Controller: `@WebMvcTest` + `@ImportSecurityConfig` + `@WithLoginMember` + `@MockkBean`
- 함수명은 백틱 한글 문장. 정상 케이스 + 예외 케이스(`assertThrows<ApiException>` → `e.apiStatus`) 모두 포함
- 상세: [testing.md](../rules/testing.md)

### 스타일
- Kotlin 공식 코딩 컨벤션 (ktlint, `.editorconfig`). 클래스와 public 함수에 한글 KDoc 한 줄 이상
- Lombok, `Optional`, `ModelMapper`, Mutable 컬렉션 반환을 쓰지 않는다

## 후처리

모든 파일 생성 완료 후 아래를 보고하세요. 이 에이전트는 명령을 실행할 수 없으므로 정적 분석과 테스트는 호출한 쪽에서 실행합니다.

1. 생성·수정한 파일 목록
2. 직접 하지 않은 후속 작업: 테이블 DDL(`docker/init.sql` 은 네 보일러플레이트 공용이라 함께 고쳐야 함), 인증 없이 열 경로(`SecurityConfig.PERMIT_ALL_PATTERNS`), 캐시(`CacheConfig`), `README.md` 의 API 목록·응답 코드 표, `http/{Name}.http`
3. 실행할 검증 명령: `./gradlew ktlintFormat ktlintCheck detekt`, `./gradlew test --tests "com.example.api.{name}.*"`
