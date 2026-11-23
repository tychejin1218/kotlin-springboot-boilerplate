# 코드 투어

이 프로젝트 코드를 **요청 하나가 지나가는 순서**대로 읽는다. 단계마다 볼 파일, 핵심 코드, 그 코드에서 처음 나오는 Kotlin 문법을 정리한다.
Kotlin 문법 자체의 설명은 [Java 개발자를 위한 Kotlin 가이드](kotlin-for-java-developers.md)를 함께 본다.

> 코드는 요약해서 옮겼다. 줄 번호 대신 함수 이름으로 찾는다. 소스가 바뀌면 이 문서도 함께 고친다.

목차

1. [전체 흐름](#1-전체-흐름)
2. [nullable 타입과 null 처리](#2-nullable-타입과-null-처리)
3. [예외 처리: ApiStatus · ApiException · ExceptionAdvice](#3-예외-처리-apistatus--apiexception--exceptionadvice)
4. [보안: SecurityConfig · JwtAuthenticationFilter](#4-보안-securityconfig--jwtauthenticationfilter)
5. [토큰: 로그인 · 재발급 · 로그아웃](#5-토큰-로그인--재발급--로그아웃)
6. [다음에 볼 것](#6-다음에-볼-것)

---

## 1. 전체 흐름

```
요청: GET /api/todos   (헤더: Authorization: Bearer eyJ...)
  ↓
JwtAuthenticationFilter   토큰 검사 → 맞으면 SecurityContext 에 LoginMember(id=7, ...) 기록
  ↓
authorizeHttpRequests     로그인이 필요한 경로인데 기록이 없으면 → 401 AUTH_UNAUTHORIZED (컨트롤러에 가지 않음)
  ↓
TodoController            @AuthenticationPrincipal loginMember 로 회원 번호를 받아 서비스에 넘김
  ↓
TodoService               조회는 @Transactional(readOnly = true) → Reader DB, 변경은 @Transactional → Writer DB
  ↓
TodoRepository            Spring Data JPA + Kotlin JDSL
  ↓ (어디서든 예외가 나면)
ExceptionAdvice           예외 → ErrorResponse JSON
```

응답은 성공이든 실패든 항상 `statusCode` 를 가진다. 프론트엔드는 이 값 하나로 분기한다.

```json
// 성공: BaseResponse
{ "statusCode": "OK", "message": "성공", "data": { ... } }

// 실패: ErrorResponse
{ "statusCode": "TODO_NOT_FOUND", "message": "존재하지 않는 할 일입니다.",
  "method": "GET", "path": "/api/todos/99", "timestamp": "20261116093000" }
```

---

## 2. nullable 타입과 null 처리

이 프로젝트 코드에서 가장 많이 나오는 문법이다. 다른 장의 코드를 읽기 전에 먼저 본다.

### 2-1. nullable 타입은 "타입", `?.`·`?:` 는 "연산자"

**nullable**(널러블) 타입은 null 이 들어갈 수 있는 타입이다. 타입 이름 뒤에 `?` 를 붙인다.

| 타입 | 의미 | 쓸 때 |
|---|---|---|
| `String` (non-null) | null 이 절대 아니다 (기본) | 바로 쓴다 |
| `String?` (nullable) | null 일 수 있다 | **null 처리를 해야 컴파일된다** |

```kotlin
val todo: Todo? = todoRepository.findByIdAndMemberId(id, memberId)
todo.complete()   // ❌ 컴파일 에러: null 일 수 있음
```

nullable 은 "null 이 아니라고 믿고 써도 된다"가 아니라 **"처리하고 나서 써야 한다"** 는 표시다. Java 에서 실행 중에 나던 NPE 를 컴파일 단계에서 막는다.

자주 보는 한 줄은 사실 **두 가지가 합쳐진 것**이다.

```kotlin
val todo = todoRepository.findByIdAndMemberId(id, memberId)   // ① 결과 타입: Todo?
    ?: throw ApiException(ApiStatus.TODO_NOT_FOUND)           // ② ?: 가 null 을 처리 → Todo
todo.complete()                                               // ✅ 이제 non-null
```

| | 무엇 | 역할 |
|---|---|---|
| ① | 함수 호출 | nullable 을 **돌려준다**. `?` 는 이 줄이 아니라 함수 선언에 있다: `fun findByIdAndMemberId(id: Long, memberId: Long): Todo?` ([TodoRepository.kt](../src/main/kotlin/com/example/api/domain/repository/TodoRepository.kt)) |
| ② | `?:` 연산자 | nullable 을 **처리한다**. 지나고 나면 컴파일러가 non-null 로 취급한다 |

같은 `Todo?` 를 상황에 따라 다르게 처리할 수 있다. `?: throw` 는 그중 하나다.

```kotlin
val result = todoRepository.findByIdAndMemberId(id, memberId)   // Todo?

val todo = result ?: throw ApiException(ApiStatus.TODO_NOT_FOUND) // 없으면 예외
val todo = result ?: return                                        // 없으면 함수 종료
val title = result?.title ?: "제목 없음"                           // 없으면 기본값
if (result != null) result.complete()                              // if 안에서는 Todo (스마트 캐스트)
```

### 2-2. 어디에 `?` 를 붙이나

기본은 non-null 이고, "없을 수 있다"가 의미 있을 때만 붙인다. 지역 변수는 타입 추론에 맡기므로 `?` 를 직접 쓰는 곳은 주로 선언부다.

| 위치 | 예 |
|---|---|
| 함수 반환 타입 | `fun findByEmail(email: String): Member?` |
| 함수 파라미터 | `fun revoke(refreshToken: String, accessToken: String?)` |
| 엔티티 프로퍼티 (NULL 허용 컬럼, 저장 전 id) | `var imageUrl: String?`, `override var id: Long? = null` |
| 필수가 아닌 요청 헤더 | `@RequestHeader(..., required = false) authorization: String?` |

| 값이 들어오는 곳 | nullable? |
|---|---|
| DB 조회 결과 (없을 수 있음) | 예 |
| DB `NOT NULL` 컬럼 | 아니오 (`var title: String`) |
| DB `NULL` 허용 컬럼 | 예 |
| 요청 DTO 필수 값 | 아니오. `val email: String` + `@NotBlank`. 값이 없으면 Jackson 이 실패해 400 이 된다 |
| Java 라이브러리 반환값 | 확실하지 않으면 받을 때 `String?` 로 명시 (플랫폼 타입) |

원칙: **경계(DB·외부·요청)에서 받자마자 non-null 로 바꾸고, 안쪽 로직은 non-null 로 짠다.** null 처리를 미루면 아래 코드 전부에 `?.` 가 퍼진다.

### 2-3. `?.` · `takeIf` · `?:` 를 이어 쓰기

[AuthService.login](../src/main/kotlin/com/example/api/auth/service/AuthService.kt)

```kotlin
val member =
    memberRepository
        .findByEmail(request.email)                                          // ① Member?
        ?.takeIf { passwordEncoder.matches(request.password, it.password) }  // ② 조건이 거짓이면 null
        ?: throw ApiException(ApiStatus.AUTH_LOGIN_FAILED)                   // ③ null 이면 예외 → Member
```

| 연산자 | 읽는 법 | 하는 일 |
|---|---|---|
| `?.` (safe call) | "있으면 호출" | 앞이 null 이면 호출하지 않고 null 을 넘긴다 |
| `takeIf { }` | "조건 맞으면 그대로" | 조건이 참이면 자신, 거짓이면 null (`takeUnless` 는 반대) |
| `?:` (엘비스) | "없으면 이거" | 앞이 null 이면 오른쪽(값·`throw`·`return`) |
| `?.let { }` | "있으면 변환" | null 이 아닐 때만 블록을 실행하고 그 결과를 돌려준다 |
| `!!` | "무조건 있다" | null 이면 NPE. **이 프로젝트에서 금지** |

```
이메일 없음    → ① null → ② 건너뜀 → ③ throw
비밀번호 틀림  → ① 회원 → ② 거짓 → null → ③ throw
정상          → ① 회원 → ② 참 → 회원 → ③ 통과
```

모든 실패가 null 하나로 모이고 마지막 `?:` 가 한 번에 처리한다. 위에서 아래로 읽다가 null 이 되면 끝까지 null 이다.

| Kotlin | Java `Optional` |
|---|---|
| `Member?` | `Optional<Member>` |
| `takeIf { }` | `.filter()` |
| `?.let { }` | `.map()` |
| `?: throw` | `.orElseThrow()` |
| `?: 값` | `.orElse()` |

같은 패턴: `JwtAuthenticationFilter.resolveToken`(헤더 → 형식 확인 → 접두어 제거), `TokenService.refresh`(회원 번호 → Redis 값 확인 → 회원 조회).

---

## 3. 예외 처리: ApiStatus · ApiException · ExceptionAdvice

컨트롤러·서비스에는 `try-catch` 가 없다. **던지기만 하면** `ExceptionAdvice` 가 받아 JSON 으로 바꾼다.

### 3-1. ApiStatus: 응답 코드 목록

[ApiStatus.kt](../src/main/kotlin/com/example/api/common/type/ApiStatus.kt)

```kotlin
enum class ApiStatus(val httpStatus: HttpStatus, val message: String) {
    OK(HttpStatus.OK, "성공"),
    TODO_NOT_FOUND(HttpStatus.NOT_FOUND, "존재하지 않는 할 일입니다."),
    ...;

    val code: String
        get() = name          // statusCode 는 enum 이름 그대로
}
```

- enum 이름이 FE 와의 규약이다. Java 보일러플레이트와 이름을 같게 둔다
- 코드 하나는 항상 같은 HTTP 상태로 나간다. 그래서 던지는 곳에서는 HTTP 상태를 정하지 않는다

### 3-2. ApiException: 직접 던지는 예외

[ApiException.kt](../src/main/kotlin/com/example/api/common/exception/ApiException.kt)

```kotlin
class ApiException(
    val apiStatus: ApiStatus,
    message: String = apiStatus.message,   // 기본값. 생략하면 ApiStatus 메시지
    cause: Throwable? = null,
) : RuntimeException(message, cause)

// 사용
val todo = todoRepository.findByIdAndMemberId(id, memberId) ?: throw ApiException(ApiStatus.TODO_NOT_FOUND)
```

#### checked / unchecked 예외

```
Throwable
├── Error                 JVM 문제 (OutOfMemoryError). 잡지 않는다
└── Exception
    ├── IOException ...   checked: Java 는 try-catch 나 throws 를 강제
    └── RuntimeException  unchecked: 강제하지 않음
        └── ApiException
```

| | Java | Kotlin |
|---|---|---|
| checked 예외 | 컴파일러가 처리 강제 | **구분 없음.** 아무것도 강제하지 않는다 |
| `throws` 선언 | 필요 | 필요 없음 (Java 에서 호출할 때만 `@Throws`) |

직접 만드는 비즈니스 예외는 `RuntimeException` 을 상속하는 것이 표준이다. `@Transactional` 은 기본 설정에서 RuntimeException 이 나면 롤백한다(checked 예외는 롤백하지 않는다).

### 3-3. ExceptionAdvice: 예외 → JSON

[ExceptionAdvice.kt](../src/main/kotlin/com/example/api/common/advice/ExceptionAdvice.kt)

| 어노테이션 | 의미 |
|---|---|
| `@RestControllerAdvice` | 모든 컨트롤러에 적용되는 예외 처리 클래스. 반환값은 JSON |
| `@ExceptionHandler(X::class)` | X 예외가 나면 이 메서드가 처리. 가장 구체적인 타입의 핸들러가 선택된다 |

| 핸들러 | 받는 예외 | 응답 |
|---|---|---|
| `handleApiException` | `ApiException` | `apiStatus` 그대로. 5xx 면 error 로그(스택 트레이스), 4xx 면 warn 한 줄 |
| `handleClientError` | Spring 이 던지는 요청 오류 10종 | `when` 으로 ApiStatus 를 고른다 |
| `handleAccessDenied` | `@PreAuthorize` 거부 | 403 `PERMISSION_FORBIDDEN`. 없으면 500 이 된다 |
| `handleException` | 그 밖의 모든 예외 | 500 `SYSTEM_INTERNAL_ERROR`. 내부 메시지는 노출하지 않는다 |

`handleClientError` 가 고르는 코드:

| 예외 | 언제 | 응답 코드 |
|---|---|---|
| `MethodArgumentNotValidException` | `@Valid` DTO 검증 실패 | `VALIDATION_METHOD_ARGUMENT_INVALID` |
| `MissingServletRequestParameterException` | 필수 쿼리 파라미터 누락 | `VALIDATION_PARAMETER_MISSING` |
| `MethodArgumentTypeMismatchException` | `/todos/abc` 처럼 타입 불일치 | `VALIDATION_PARAMETER_TYPE_MISMATCH` |
| `HttpMessageNotReadableException` | JSON 본문이 깨짐·비어 있음 | `VALIDATION_MESSAGE_NOT_READABLE` |
| `NoResourceFoundException` | 없는 URL | `SYSTEM_NO_HANDLER_FOUND` |
| `HttpRequestMethodNotSupportedException` | 지원하지 않는 HTTP 메서드 | `SYSTEM_METHOD_NOT_SUPPORTED` |

```kotlin
@ExceptionHandler(MethodArgumentNotValidException::class, MissingServletRequestParameterException::class, ...)
fun handleClientError(ex: Exception, request: HttpServletRequest): ResponseEntity<ErrorResponse> {
    val apiStatus =
        when (ex) {
            is MethodArgumentNotValidException -> ApiStatus.VALIDATION_METHOD_ARGUMENT_INVALID
            ...
            else -> ApiStatus.VALIDATION_MESSAGE_NOT_READABLE
        }
    return respond(apiStatus, request, validationMessage(ex))
}
```

- 예외 여러 개를 한 메서드로 받는 것은 **Spring 기능**이라 Java 에서도 된다(`@ExceptionHandler({A.class, B.class})`). Kotlin 에서 다른 것은 `::class` 문법과 `when`/`is` 분기뿐이다
- DTO 의 `@NotBlank(message = "...")` 메시지는 `validationMessage` 가 꺼내 응답에 그대로 노출한다

```kotlin
private fun respond(apiStatus: ApiStatus, request: HttpServletRequest, message: String? = null) =
    ResponseEntity
        .status(apiStatus.httpStatus)
        .body(ErrorResponse.of(apiStatus, request.method, request.requestURI, message ?: apiStatus.message))
```

401(로그인 안 함)과 URL 단위 403 은 컨트롤러 전에 Spring Security 가 막으므로 여기로 오지 않는다(4장).

#### 이 장의 Kotlin 문법

| 문법 | 예 | Java |
|---|---|---|
| `when` + `is` (스마트 캐스트) | `is MethodArgumentNotValidException -> ...` | `instanceof` + 캐스트, Java 21 패턴 매칭 `switch` |
| 식 본문 함수 | `private fun validationMessage(ex: Exception): String? = when (ex) { ... }` | `{ return ...; }` |
| 기본값 파라미터 | `message: String? = null` | 오버로딩 메서드 |
| `?.` 체인 + `takeUnless` | `fieldErrors.firstOrNull()?.takeUnless { it.isBindingFailure }?.defaultMessage` | null 검사 `if` 여러 개 |
| `?:` | `message ?: apiStatus.message` | 삼항 연산자 |
| 어노테이션에 여러 값 | `@ExceptionHandler(A::class, B::class)` | `@ExceptionHandler({A.class, B.class})` |

---

## 4. 보안: SecurityConfig · JwtAuthenticationFilter

### 4-1. SecurityConfig: 보안 규칙

[SecurityConfig.kt](../src/main/kotlin/com/example/api/config/security/SecurityConfig.kt)

```kotlin
http {                                   // Spring Security Kotlin DSL (import ...web.invoke 필요)
    csrf { disable() }                   // 쿠키 세션이 아니라 헤더 토큰이라 불필요
    formLogin { disable() }
    httpBasic { disable() }
    cors { }                             // WebConfig 의 CORS 설정 사용
    sessionManagement { sessionCreationPolicy = SessionCreationPolicy.STATELESS }   // 세션 없음
    exceptionHandling {
        authenticationEntryPoint = { request, response, _ -> writeError(request, response, ApiStatus.AUTH_UNAUTHORIZED) }
        accessDeniedHandler = { request, response, _ -> writeError(request, response, ApiStatus.PERMISSION_FORBIDDEN) }
    }
    authorizeHttpRequests {
        PERMIT_ALL_PATTERNS.forEach { authorize(it, permitAll) }   // 공개 경로
        authorize(anyRequest, authenticated)                        // 나머지는 로그인 필수 (항상 마지막)
    }
    addFilterBefore<UsernamePasswordAuthenticationFilter>(JwtAuthenticationFilter(jwtTokenProvider, redisComponent))
}
```

- 새 공개 API 는 `companion object` 의 `PERMIT_ALL_PATTERNS` 에 경로를 추가한다
- 필터 단계는 컨트롤러 밖이라 `ExceptionAdvice` 를 쓸 수 없다. `writeError` 가 같은 `ErrorResponse` 모양을 직접 쓴다
- `@EnableMethodSecurity` 가 `@PreAuthorize("hasRole('ADMIN')")` 를 작동시킨다

### 4-2. JwtAuthenticationFilter: 토큰 → 로그인 회원

[JwtAuthenticationFilter.kt](../src/main/kotlin/com/example/api/config/security/JwtAuthenticationFilter.kt)

```kotlin
override fun doFilterInternal(request: HttpServletRequest, response: HttpServletResponse, filterChain: FilterChain) {
    val claims = jwtTokenProvider.getValidClaims(resolveToken(request))   // ① 토큰 꺼내서 검증 (무효면 null)
    val loginMember = claims?.takeUnless { isDenied(it) }?.toLoginMember() // ② 로그아웃 차단 확인 → LoginMember
    if (loginMember != null) {
        val authorities = listOfNotNull(claims?.role).map(::SimpleGrantedAuthority)   // ③ 권한
        SecurityContextHolder.getContext().authentication =
            UsernamePasswordAuthenticationToken(loginMember, null, authorities)       // ④ 로그인 처리
        MDC.put(MDC_KEY, loginMember.id.toString())                                   // ⑤ 로그에 회원 번호
    }
    filterChain.doFilter(request, response)   // ⑥ 막지 않고 항상 다음으로. 막는 건 authorizeHttpRequests
}
```

- ② 는 토큰이 없음·만료·로그아웃됨·회원 정보 없음 중 하나면 null 이 된다
- ④ 의 첫 인자 `loginMember` 가 principal 이다. 컨트롤러의 `@AuthenticationPrincipal loginMember: LoginMember` 가 이 객체를 받는다
- ⑤ MDC 에 넣은 값은 이 요청의 모든 로그 줄에 붙는다. 이메일은 개인정보라 넣지 않는다
- 필터를 `@Component` 로 만들면 서블릿 필터로 한 번 더 등록되어 두 번 실행된다. 그래서 `SecurityConfig` 에서 직접 생성한다

```kotlin
private fun resolveToken(request: HttpServletRequest): String? =
    request
        .getHeader(HttpHeaders.AUTHORIZATION)       // "Bearer eyJ..." 또는 null
        ?.takeIf { it.startsWith(BEARER_PREFIX) }   // 형식이 맞으면 그대로, 아니면 null
        ?.removePrefix(BEARER_PREFIX)               // "eyJ..."

private fun Claims.toLoginMember(): LoginMember? {  // 클래스 안의 private 확장 함수
    val id = memberId                               // Claims 확장 프로퍼티 (JwtTokenProvider.kt)
    val email = subject
    return if (id != null && email != null) LoginMember(id, email) else null
}
```

[JwtTokenProvider.kt](../src/main/kotlin/com/example/api/config/jwt/JwtTokenProvider.kt) 맨 아래의 확장 프로퍼티:

```kotlin
val Claims.memberId: Long?
    get() = get("mid", Number::class.java)?.toLong()
```

#### 이 장의 Kotlin 문법

| 문법 | 예 | Java |
|---|---|---|
| DSL 블록 | `http { csrf { disable() } }` | `http.csrf(c -> c.disable())` |
| SAM 변환 람다 | `{ request, response, _ -> ... }` | `(req, res, ex) -> ...` |
| `_` | 쓰지 않는 람다 파라미터 | 없음 |
| `takeIf` / `takeUnless` | 조건이 참이면 자신 / 거짓이면 자신, 아니면 null | `Optional.filter` |
| 확장 프로퍼티 | `val Claims.memberId: Long?` | 유틸 static 메서드 |
| 생성자 참조 | `::SimpleGrantedAuthority` | `SimpleGrantedAuthority::new` |
| `listOfNotNull` | null 이면 빈 리스트 | 직접 분기 |
| reified 제네릭 | `addFilterBefore<X>(filter)` | `addFilterBefore(filter, X.class)` |
| `const val` | `const val BEARER_PREFIX = "Bearer "` | `static final String` |

---

## 5. 토큰: 로그인 · 재발급 · 로그아웃

| | Access 토큰 | Refresh 토큰 |
|---|---|---|
| 용도 | 매 요청 헤더 `Authorization: Bearer ...` | Access 토큰이 만료되면 새로 받을 때만 |
| 유효 기간 | 짧음 | 미활동 만료 + 절대 만료 |
| 서버 저장 | 안 함 (서명만 검증) | Redis `APP:AUTH:REFRESH_TOKEN:{회원 번호}` |

```
POST /auth/login          AuthService.login → TokenService.issue   토큰 2개 발급, Refresh 를 Redis 에 저장
POST /auth/token/refresh  TokenService.refresh                     토큰 2개 새로 발급, Redis 값 교체 (Rotation)
POST /auth/logout         TokenService.revoke                      Redis 삭제 + Access 토큰 차단 목록 등록
```

| 파일 | 역할 |
|---|---|
| [JwtTokenProvider.kt](../src/main/kotlin/com/example/api/config/jwt/JwtTokenProvider.kt) | JWT 문자열을 만들고 검증만 한다. Redis 를 모른다 |
| [TokenService.kt](../src/main/kotlin/com/example/api/auth/service/TokenService.kt) | Redis 와 함께 세션 규칙(발급·교체·폐기)을 맡는다 |
| [JwtProperties.kt](../src/main/kotlin/com/example/api/config/jwt/JwtProperties.kt) | `jwt.*` 설정. yml 의 `access-token-validity-ms` 가 `accessTokenValidityMs` 로 들어온다 |

### 5-1. 로그인: AuthService.login

[AuthService.kt](../src/main/kotlin/com/example/api/auth/service/AuthService.kt)

```kotlin
fun login(request: LoginRequest): TokenResponse {
    val member =
        memberRepository
            .findByEmail(request.email)                                          // Member?
            ?.takeIf { passwordEncoder.matches(request.password, it.password) }  // 비밀번호 틀리면 null
            ?: throw ApiException(ApiStatus.AUTH_LOGIN_FAILED)
    if (!member.emailVerified) throw ApiException(ApiStatus.AUTH_EMAIL_NOT_VERIFIED)
    return tokenService.issue(member)
}
```

- 이메일이 없을 때와 비밀번호가 틀렸을 때 같은 코드를 써서 가입 여부를 드러내지 않는다
- 비밀번호는 BCrypt 해시로 저장되어 있어 `==` 가 아니라 `passwordEncoder.matches` 로 비교한다

### 5-2. 발급: TokenService.issue / JwtTokenProvider

```kotlin
fun issue(member: Member): TokenResponse {
    val tokens = createTokenPair(member, Instant.now())    // 지금 = 최초 로그인 시각(authTime)
    redisComponent.setValue(
        RedisKeys.REFRESH_TOKEN.key(member.requireId()),   // 회원당 하나. 다시 로그인하면 덮어쓴다
        tokens.refreshToken,
        jwtTokenProvider.sessionIdleTimeout,               // TTL = 미활동 만료
    )
    return tokens
}
```

토큰에 들어가는 값 (`JwtTokenProvider.baseBuilder`):

```json
{ "jti": "토큰 고유 ID", "sub": "이메일", "mid": 7, "iat": ..., "exp": ...,
  "role": "ROLE_USER (Access 토큰만)", "authTime": "최초 로그인 시각 (Refresh 토큰만)" }
```

```kotlin
fun getValidClaims(token: String?): Claims? {
    if (token.isNullOrBlank()) return null
    return try {
        Jwts.parser().verifyWith(secretKey).build().parseSignedClaims(token).payload
    } catch (e: JwtException) {
        null                                   // 서명 오류·만료 → 예외 대신 null
    }
}
```

### 5-3. 재발급: TokenService.refresh (Refresh Token Rotation)

```kotlin
val claims = jwtTokenProvider.getValidClaims(refreshToken)        // ① 서명·만료 확인
val authTime = claims?.authTime
val member =
    claims
        ?.memberId
        ?.takeIf { isCurrentRefreshToken(it, refreshToken) }       // ② Redis 저장값과 같은가
        ?.let { memberRepository.findByIdOrNull(it) }              // ③ 회원 조회
if (member == null || authTime == null) throw ApiException(ApiStatus.AUTH_REFRESH_TOKEN_INVALID)

val tokens = createTokenPair(member, authTime)                    // ④ authTime 을 이어받아 발급
if (!redisComponent.compareAndSet(key, refreshToken, tokens.refreshToken, ttl)) {   // ⑤ 원자적 교체
    throw ApiException(ApiStatus.AUTH_REFRESH_TOKEN_INVALID)
}
```

- 재발급할 때마다 Refresh 토큰도 새것으로 바꾼다. 예전 토큰이 다시 오면 ② 에서 걸리고, 탈취 의심으로 Redis 값을 지워 세션을 끊는다
- ⑤ `compareAndSet` 은 "아직 예전 토큰일 때만 교체" 하는 연산이다. 같은 토큰으로 동시에 들어온 요청 중 하나만 성공한다

| 세션 만료 | 구현 |
|---|---|
| 미활동 만료 (오래 안 쓰면 끝) | Redis TTL. 재발급마다 다시 늘어난다 |
| 절대 만료 (계속 써도 끝) | Refresh 토큰 `exp` = authTime + 절대 만료. authTime 을 이어받으므로 늘어나지 않는다 |

### 5-4. 로그아웃: TokenService.revoke

```kotlin
fun revoke(refreshToken: String, accessToken: String?) {
    jwtTokenProvider.getValidClaims(refreshToken)?.memberId?.let {
        redisComponent.delete(RedisKeys.REFRESH_TOKEN.key(it))           // 재발급 불가
    }
    denyAccessToken(accessToken)
}

private fun denyAccessToken(accessToken: String?) {
    val claims = jwtTokenProvider.getValidClaims(accessToken) ?: return   // early return
    val jti = claims.id ?: return
    val remaining = Duration.between(Instant.now(), claims.expiration.toInstant())
    if (remaining > Duration.ZERO) {                                      // Comparable 은 > 로 비교
        redisComponent.setValue(RedisKeys.ACCESS_TOKEN_DENY.key(jti), "1", remaining)
    }
}
```

- Access 토큰은 서버에 저장하지 않아 그냥 두면 만료까지 쓸 수 있다. 그래서 `jti` 를 남은 유효 시간 동안 차단 목록에 올린다. 4장 필터의 `isDenied` 가 이 키를 확인한다
- 토큰이 이미 만료됐거나 잘못돼도 실패로 응답하지 않는다. 로그아웃은 항상 성공해야 한다

#### 이 장의 Kotlin 문법

| 문법 | 예 | Java |
|---|---|---|
| 프로퍼티 선언과 초기화 | `private val secretKey = Keys.hmacShaKeyFor(...)` | 생성자 안에서 `this.x = ...` |
| `init { }` | `JwtTokenProvider` 의 설정값 경고 | 생성자 본문 |
| `try` 가 값 | `return try { ... } catch (e: JwtException) { null }` | 블록마다 `return` |
| `?: return` | `val jti = claims.id ?: return` | `if (x == null) return;` |
| `?.let { }` | `?.let { memberRepository.findByIdOrNull(it) }` | `Optional.map` |
| `findByIdOrNull` | `Member?` 반환 | `findById(id).orElse(null)` |
| 비교 연산자 | `remaining > Duration.ZERO` | `remaining.compareTo(Duration.ZERO) > 0` |
| `isNullOrBlank()` | `token.isNullOrBlank()` | `token == null \|\| token.isBlank()` |
| nullable 헤더 | `@RequestHeader(..., required = false) authorization: String?` | `@Nullable String` |

---

## 6. 다음에 볼 것

1. 예제 기능 todo: [TodoController](../src/main/kotlin/com/example/api/todo/controller/TodoController.kt) → [TodoService](../src/main/kotlin/com/example/api/todo/service/TodoService.kt) → [TodoRepository](../src/main/kotlin/com/example/api/domain/repository/TodoRepository.kt)(Kotlin JDSL) → [Todo](../src/main/kotlin/com/example/api/domain/entity/Todo.kt) 엔티티 · [TodoDto](../src/main/kotlin/com/example/api/todo/dto/TodoDto.kt)
2. 캐시와 Redis: [CacheConfig](../src/main/kotlin/com/example/api/config/CacheConfig.kt), [RedisComponent](../src/main/kotlin/com/example/api/common/component/RedisComponent.kt)
3. 테스트: [TodoServiceTest](../src/test/kotlin/com/example/api/todo/service/TodoServiceTest.kt)(MockK), [TodoControllerTest](../src/test/kotlin/com/example/api/todo/controller/TodoControllerTest.kt)(MockMvc DSL)
