# 가이드의 목적
JWT 인증을 사용하는 서비스를 만들 수 있어요.

# 요구사항
- 약 30분 소요
- 사용하기 편한 IDE (IntelliJ IDEA 추천)
- Java 11 버전 이상

# 가이드를 시작하는 방법
이 가이드는 [GAuth 커스텀 로직 추가](https://github.com/YangSiJun528/GAuth-spring-boot-starter/wiki/%EC%BB%A4%EC%8A%A4%ED%85%80-%EB%A1%9C%EC%A7%81-%EC%B6%94%EA%B0%80) 프로젝트 이후에 진행하는 가이드입니다.   
처음부터 가이드를 따라 진행하거나, 진행이 완료된 프로젝트를 사용해 진행할 수 있어요.

처음부터 진행하려면 [GAuth 커스텀 로직 추가](https://github.com/YangSiJun528/GAuth-spring-boot-starter/wiki/%EC%BB%A4%EC%8A%A4%ED%85%80-%EB%A1%9C%EC%A7%81-%EC%B6%94%EA%B0%80) 가이드 문서로 이동하여 가이드를 따라 구현해주세요.   
구현이 완료되었다면, _가이드를 시작하기 전에..._ 부터 이 가이드를 진행해주세요.


사전작업을 건너뛰려면 다음과 같은 작업을 수행하세요.

- 소스코드를 [다운로드](https://github.com/YangSiJun528/GAuth-spring-boot-starter-sample)하고 UnZip하거나, 해당 명령어를 사용하여 clone:  
`git clone https://github.com/YangSiJun528/GAuth-spring-boot-starter-sample.git`  
- GAuth-spring-boot-starter-sample/db-save-complete 로 이동
- _가이드를 시작하기 전에..._ 부터 시작

# 가이드를 시작하기 전에...
이 가이드에서는 GAuth+JWT 인증을 사용하는 예제 프로젝트를 만듭니다.   

가이드에서 제공하는 코드를 이해하기 위해선 Spring Security와 JWT 기반 인증에 대한 사전 지식이 필요합니다.

> ❗️ 가이드에서 Spring Security, JWT 관련 설명은 제공하지 않습니다.

# JWT 관련 설정하기

## jjwt 의존성 가져오기

이 가이드에선 `io.jsonwebtoken:jjwt`를 사용해서 JWT를 구현합니다.

`jjwt` 의존성을 가져옵니다.

build.gradle
```gradle
// 생락

dependencies {
        // 생락

	implementation 'io.jsonwebtoken:jjwt-api:0.11.5'
	runtimeOnly 'io.jsonwebtoken:jjwt-impl:0.11.5'
	runtimeOnly 'io.jsonwebtoken:jjwt-jackson:0.11.5'
}

```

# JWT 관련 객체 정의하기

JWT 생성,복호화 등 인증에 필요한 객체를 정의합니다.

## JwtProperties
`JwtProperties`는 JWT 사용에 주로 사용되는 상수 값을 관리합니다.
```java
public class JwtProperties {
    public static final String HEADER = "Authorization";
    public static final String TOKEN_PREFIX = "Bearer ";
    public static final Integer ACCESS_EXP = 86400;
    public static final String ACCESS_SECRET_VALUE = "qwertyuiopasdfghjklzxcvbnm1234567890qwertyuiopasdfghjklzxcvbnm1234567890";
    public static final SecretKey ACCESS_SECRET = Keys.hmacShaKeyFor(ACCESS_SECRET_VALUE.getBytes(StandardCharsets.UTF_8));
}
```

## TokenResponse
`TokenResponse`는 Client에게 Token을 반환할 때 사용되는 DTO입니다.
```java
@Getter
@AllArgsConstructor
public class TokenResponse {

    private final String accessToken;
}
```

## TokenGenerator
`TokenGenerator`는 JWT를 생성합니다.
```java
public class TokenGenerator {

    public static TokenResponse generateToken(long userId) {
        return new TokenResponse(
                generateAccessToken(userId)
        );
    }

    private static String generateAccessToken(long userId) {
        Instant issuedAt = Instant.now().truncatedTo(ChronoUnit.SECONDS);
        Instant expiration = issuedAt.plus(ACCESS_EXP, ChronoUnit.SECONDS);
        return Jwts.builder()
                .signWith(ACCESS_SECRET, SignatureAlgorithm.HS256)
                .setSubject(Long.toString(userId))
                .setIssuedAt(Date.from(issuedAt))
                .setExpiration(Date.from(expiration))
                .compact();
    }
}
```

## TokenParser
`TokenParser`는 토큰을 복호화하고, 필요한 데이터를 추출합니다.
```java
public class TokenParser {

    public static String getTokenSubjectOrNull(String token) {
        try {
            return getTokenBody(token, JwtProperties.ACCESS_SECRET).getSubject();
        } catch (ExpiredJwtException e) {
            return null;
        }
    }

    private static Claims getTokenBody(String token, Key secret) {
        return Jwts.parserBuilder()
                .setSigningKey(secret)
                .build()
                .parseClaimsJws(token)
                .getBody();
    }
}
```

# 인증 관련 객체 정의하기
Spring Security의 기능을 사용하기 위한 객체를 정의합니다.

## CustomGAuthUser
```java
public class CustomGAuthUser implements GAuthUser {

    private final Long id;
    private final String role;

    public CustomGAuthUser(Long id, String role) {
        this.id = id;
        this.role = role;
    }

    public Long getId() {
        return getAttribute(getName());
    }

    @Override
    public Map<String, Object> getAttributes() {
        Map<String, Object> attributes = new HashMap<>();
        attributes.put(getName(), id);
        return attributes;
    }


    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        List<GrantedAuthority> authorities = new ArrayList<>();
        authorities.add(new SimpleGrantedAuthority(role));
        return authorities;
    }

    @Override
    public String getName() {
        return "id";
    }
}
```
`CustomGAuthUser`는 `GAuthUser`의 구현체로, 식별자인 id와 권한인 role을 가집니다.

인터페이스 `GAuthUser`는 `AuthenticatedPrincipal`를 상속합니다.
Authentication Token에서 사용자 정보를 저장하기 위해 사용하는 객체입니다.

## CustomAuthenticationToken
```java
public class CustomAuthenticationToken extends AbstractAuthenticationToken {
    private static final long serialVersionUID = GAuthPluginVersion.SERIAL_VERSION_UID;
    private final GAuthUser principal;

    public CustomAuthenticationToken(Collection<? extends GrantedAuthority> authorities, GAuthUser principal) {
        super(authorities);
        this.principal = principal;
        this.setAuthenticated(true);
    }

    @Override
    public Long getCredentials() {
        return principal.getAttribute(getName());
    }

    @Override
    public Object getPrincipal() {
        return principal;
    }
}
```

`CustomAuthenticationToken`는 `AbstractAuthenticationToken`의 구현체입니다.  
JWT로 인증 된 사용자에게 사용되는 Token입니다.


## JwtAuthenticationFilter


```java
@RequiredArgsConstructor
public class JwtAuthenticationFilter extends OncePerRequestFilter {

    private final GAuthUserRepository gauthUserRepository;

    @Override
    protected void doFilterInternal(
            HttpServletRequest request,
            HttpServletResponse response,
            FilterChain filterChain
    ) throws ServletException, IOException {
        String jwtTokenHeader = request.getHeader(JwtProperties.HEADER);

        if (shouldSkipAuthentication(jwtTokenHeader)) {
            super.doFilter(request, response, filterChain);
            return;
        }

        String accessToken = extractAccessToken(jwtTokenHeader);
        Long userId = getUserIdFromToken(accessToken);
        GAuthUserEntity gauthUser = getGAuthUserById(userId);

        Authentication authentication = createAuthenticationToken(gauthUser);

        SecurityContextHolder.clearContext();
        SecurityContextHolder.getContext().setAuthentication(authentication);

        super.doFilter(request, response, filterChain);
    }

    private boolean shouldSkipAuthentication(String jwtTokenHeader) {
        return jwtTokenHeader == null || !jwtTokenHeader.startsWith(JwtProperties.TOKEN_PREFIX);
    }

    private String extractAccessToken(String jwtTokenHeader) {
        return jwtTokenHeader.replace(JwtProperties.TOKEN_PREFIX, "");
    }

    private Long getUserIdFromToken(String accessToken) {
        String userId = TokenParser.getTokenSubjectOrNull(accessToken);
        if (userId == null) {
            throw new BadCredentialsException("만료되거나 유효하지 않은 JWT");
        }
        return Long.valueOf(userId);
    }

    private GAuthUserEntity getGAuthUserById(Long userId) {
        return gauthUserRepository.findById(userId)
                .orElseThrow(() -> new IllegalArgumentException("요청한 사용자 ID와 일치하는 사용자를 찾을 수 없습니다"));
    }

    private Authentication createAuthenticationToken(GAuthUserEntity gauthUser) {
        Collection<GrantedAuthority> authorities = Collections.singleton(new SimpleGrantedAuthority(gauthUser.getRole()));
        CustomGAuthUser customUser = new CustomGAuthUser(gauthUser.getId(), gauthUser.getRole());

        return new CustomAuthenticationToken(authorities, customUser);
    }
}
```
JWT 인증을 처리하는 객체입니다.   

JWT 인증이 처리되는 과정은 다음과 같습니다.
- HTTP 요청의 Header에서 JWT를 가져옵니다.
- JWT를 검증하고, 복호화하여 사용자 식별자를 가져옵니다.
- 사용자의 식별자로 사용자의 권한을 가져와서 Authentication Token을 생성합니다.
- 생성된 Token을 `SecurityContextHolder`에 넣습니다. 

> ❗️ Spring Security는 `SecurityContextHolder`에 있는 Token으로 인증/인가 처리를 진행합니다.


## CustomAuthenticationSuccessHandler

```java
public class CustomAuthenticationSuccessHandler implements AuthenticationSuccessHandler {

    @Override
    public void onAuthenticationSuccess(HttpServletRequest request,
                                        HttpServletResponse response,
                                        Authentication authentication) throws IOException {
        GAuthAuthenticationToken gauthAuthToken = (GAuthAuthenticationToken) authentication;
        GAuthUser user = gauthAuthToken.getPrincipal();
        String key = authentication.getName();
        long userId = user.getAttribute(key);

        TokenResponse token = TokenGenerator.generateToken(userId);
        sendTokenResponse(response, token);
    }

    private void sendTokenResponse(HttpServletResponse response, TokenResponse token) throws IOException {
        response.setCharacterEncoding("utf-8");
        response.setStatus(HttpServletResponse.SC_OK);
        response.setContentType(MediaType.APPLICATION_JSON_VALUE);

        ObjectMapper objectMapper = new ObjectMapper();
        objectMapper.registerModule(new JavaTimeModule());
        objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);

        response.getWriter().write(objectMapper.writeValueAsString(token));
    }
}
```

GAuth 인증 성공 시 사용될 핸들러를 정의합니다.  
json 형식으로 access token을 반환합니다.  

## FilterConfig

```java
@Configuration
@RequiredArgsConstructor
public class FilterConfig {
    
    private final GAuthUserRepository gauthUserRepository;

    @Bean
    public JwtAuthenticationFilter jwtAuthenticationFilter() {
        return new JwtAuthenticationFilter(gauthUserRepository);
    }
}
```
`JwtAuthenticationFilter`를 등록하는 Config 객체입니다.


# SecurityConfig 수정하기
변경된 인증 방식을 반영하도록 `SecurityConfig`를 수정합니다.

```java
@Configuration
@RequiredArgsConstructor
public class SecurityConfig {
    private final GAuthLoginConfigurer<HttpSecurity> gauth;
    private final JwtAuthenticationFilter jwtAuthenticationFilter;

    @Bean
    public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
        http
                // 생략
                .addFilterAfter(jwtAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
                .authorizeHttpRequests(request -> request
                        // 생략
                        .antMatchers("/role/student").hasAuthority("ROLE_STUDENT")
                        .antMatchers("/role/teacher").hasAuthority("ROLE_TEACHER")
                        .anyRequest().denyAll()
                )
                // 생략
                .apply(gauth
                        .successHandler(new CustomAuthenticationSuccessHandler()));
        return http.build();
    }
}
```

- JwtAuthenticationFilter를 등록합니다.
- CustomGAuthUser에서 반환하는 사용자 권한이 `ROLE_STUDENT` 또는 `ROLE_TEACHER` 이므로, 이에 맞게 `hasAuthority`를 설정합니다.
- GAuthLoginConfigurer의 SuccessHandler로 CustomAuthenticationSuccessHandler를 사용하도록 설정합니다.

# 기능 확인하기

## 인증 진행하기
### 인증 진행하기
1. 서버를 실행합니다. 가이드에선 기본 설정인 `localhost:8080` 를 기준으로 설명합니다.
2. http://localhost:8080/gauth/authorization 으로 접속합니다. 
3. GAuth 로그인 페이지로 리다이렉트 됩니다. 인증을 완료해주세요.
4. 인증에 성공하면 GAuth 서비스에서 설정한 리다이렉트 주소로 (가이드에선 http://localhost:3000/FE/code) 리다이렉트 됩니다.
5. 리다이렉트 주소에서 code 파라미터 값을 복사합니다.   
ex) `.../code?code=b3f7475a-6b2c-40f2-b287-3c45f2253bcf`에서 `b3f7475a-6b2c-40f2-b287-3c45f2253bcf`를 복사
6. 서버의 GAuth 로그인 주소로 code 값을 보내 로그인을 요청합니다.   
ex) http://localhost:8080/login/gauth/code?code=b3f7475a-6b2c-40f2-b287-3c45f2253bcf 
7. 인증이 완료되며, 응답으로 acess token을 반환합니다.

## 인증 확인하기 

`Authorization` Header를 포함하여 서버로 요청을 전송하면, JWT 기반 인증이 진행됩니다.

```
Authorization: Bearer <access_token>
```

인증이 완료된 이후,   
http://localhost:8080/auth/me 로 접속하여 현재 인증 된 token(JWT 기반)를 확인할 수 있고,      
http://localhost:8080/user/me 로 접속하여 현재 인증 된 사용자의 GAuthUserEntity 값을 확인할 수 있습니다.  

# 마무리
GAuth와 JWT를 사용하여 인증을 진행하는 프로젝트를 만들어 보았습니다.

# 다음

현재 이 가이드 다음 순서가 존재하지 않아요. 

- [wiki 메인 페이지로 가기](https://github.com/YangSiJun528/GAuth-spring-boot-starter/wiki)
