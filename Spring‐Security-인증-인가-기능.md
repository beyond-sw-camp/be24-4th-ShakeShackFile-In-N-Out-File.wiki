# Spring Security 인증/인가 아키텍처                                                                                                                                              
                                                                                                                                                                                    
  ## 개요                                                                                                                                                                           
                                                                                                                                                                                    
  FileInNOut 프로젝트는 **JWT 기반 Stateless 인증**과 **역할 기반 인가(RBAC)**를 사용합니다.                                                                                        
  세션을 사용하지 않으며, Access Token(10분)과 Refresh Token(14일)을 분리하여 보안성과 사용성을 모두 확보합니다.                                                                    

  ---

  ## 보안 필터 체인 구조

  Spring Security의 필터 체인에 커스텀 필터 2개를 추가하여 인증을 처리합니다.

  HTTP 요청
    │
    ├─ JwtFilter (UsernamePasswordAuthenticationFilter 앞)
    │    └─ Authorization 헤더에서 Access Token 추출 및 검증
    │
    ├─ LoginFilter (UsernamePasswordAuthenticationFilter 앞)
    │    └─ /login 요청 시 JSON Body에서 email/password 추출 후 인증
    │
    ├─ OAuth2 Login Filter (Spring 내장)
    │    └─ /oauth2/authorization/{provider} 소셜 로그인 처리
    │
    └─ Spring Security 기본 필터 체인

  ---

  ## JWT 토큰 구조

  ### Access Token (유효기간: 10분)

  | 클레임 | 설명 |
  |--------|------|
  | `category` | `"access"` |
  | `idx` | 사용자 DB PK (Long) |
  | `id` | 사용자 ID (없으면 email로 대체) |
  | `email` | 사용자 이메일 |
  | `role` | 권한 (예: `ROLE_USER`, `ROLE_ADMIN`) |
  | `name` | 사용자 이름 |
  | `iat` | 발급 시각 |
  | `exp` | 만료 시각 |

  ### Refresh Token (유효기간: 14일)

  - Access Token과 동일한 클레임 구조
  - `category` 값만 `"refresh"`로 다름
  - **DB에 저장**하여 탈취 감지 및 강제 만료 가능

  ### 서명 알고리즘

  - **HS256** (HMAC-SHA256)
  - 시크릿 키: 환경변수 `JWT_KEY` (BASE64 인코딩)

  ---

  ## JwtFilter 동작 흐름

  ### 필터 제외 경로 (shouldNotFilter)
  - `/login/*`, `/auth/reissue`, `/user/signup`, `/user/verify`, `/oauth2/*`, `/login/oauth2/*`

  ### 토큰 추출
  1. **기본**: `Authorization: Bearer {token}` 헤더에서 추출
  2. **SSE 연결**: `/sse/connect?token={token}` 쿼리 파라미터에서 추출

  ### 검증 단계

  1. 토큰 만료 여부 확인 → 만료 시 401 "access token expired"
  2. category가 "access"인지 확인 → 불일치 시 401 "invalid token category"
  3. DB에서 사용자 존재 여부 확인
  4. 사용자 활성화 상태(enable) 확인
  5. 계정 상태(accountStatus)가 ACTIVE인지 확인 → 차단 시 403 "user access blocked"
  6. SecurityContextHolder에 인증 정보 저장

  ---

   ## 인가 (Authorization) 규칙
                                                                                                                                                                                    
  ### 엔드포인트별 접근 권한

  | 경로 | 접근 권한 | 비고 |
  |------|-----------|------|
  | `/administrator/**` | `hasAuthority("ROLE_ADMIN")` | 관리자 전용 |
  | `/user/signup` | `permitAll()` | 회원가입 |
  | `/user/verify` | `permitAll()` | 이메일 인증 |
  | `/login`, `/api/login` | `permitAll()` | 폼 로그인 |
  | `/auth/reissue` | `permitAll()` | Refresh Token 기반 재발급 |
  | `/auth/logout` | `permitAll()` | Refresh Token 기반 로그아웃 |
  | `/ws-stomp/**` | `permitAll()` | WebSocket 핸드셰이크 허용, 이후 `JwtHandshakeInterceptor`에서 별도 인증 |
  | `/api/sse/**`, `/sse/**` | `permitAll()` | SSE 연결 시 쿼리 파라미터(`?token=`)로 별도 인증 |
  | `/swagger-ui/**`, `/v3/api-docs/**` | `permitAll()` | API 문서 |
  | `/actuator/**` | `permitAll()` | 모니터링 엔드포인트 |
  | `/error` | `permitAll()` | Spring 에러 페이지 |
  | **그 외 모든 경로** | `authenticated()` | 유효한 Access Token 필수 |

  ### 계정 상태 (UserAccountStatus)

  | 상태 | 설명 |
  |------|------|
  | `ACTIVE` | 정상 활동 가능 |
  | `SUSPENDED` | 일시 정지 (로그인 차단) |
  | `BANNED` | 영구 차단 (로그인 차단) |


  ---

  ## Refresh Token 관리

  ### 저장 방식
  - `RefreshToken` 엔티티로 DB에 저장 (email 기준 UNIQUE)
  - 비관적 쓰기 잠금(`@Lock(PESSIMISTIC_WRITE)`)으로 동시 로그인 경합 방지

  ### 토큰 탈취 감지
  토큰 재발급(`/auth/reissue`) 시 DB에 저장된 토큰과 요청된 토큰을 **문자열 비교**합니다.
  불일치 시 → `"토큰 정보가 일치하지 않습니다. 탈취가 의심됩니다."` 에러 반환

  ### 토큰 갱신 (Rotation)
  재발급 시 Access Token과 Refresh Token을 **모두 새로 발급**하고, DB의 Refresh Token도 갱신합니다.

  ---

  ## WebSocket 인증

  WebSocket(`/ws-stomp/**`) 연결 시 `JwtHandshakeInterceptor`가 동작합니다.

  1. 핸드셰이크 시점에 쿠키에서 refresh 토큰 추출
  2. 토큰에서 idx, email, role 파싱
  3. AuthUserDetails 생성 후 핸드셰이크 attributes에 저장
  4. 이후 STOMP 메시지에서 인증 정보 사용

  > WebSocket은 HTTP 헤더를 자유롭게 설정하기 어려우므로, Access Token 대신 **쿠키의 Refresh Token**을 사용합니다.

  ---

  ## CORS 설정

  | 항목 | 값 |
  |------|-----|
  | Credentials | 허용 (쿠키 전송 가능) |
  | Allowed Origins | 프론트엔드 URL, `localhost:*`, 사설 IP 대역 |
  | Allowed Methods | GET, POST, PUT, PATCH, DELETE, OPTIONS |
  | Allowed Headers | `*` (전체 허용) |
  | Exposed Headers | `Set-Cookie`, `Authorization` |

  ---

  ## 관련 파일 목록

  | 파일 | 역할 |
  |------|------|
  | `SecurityConfig.java` | 필터 체인, CORS, 인가 규칙 설정 |
  | `JwtFilter.java` | 매 요청마다 JWT 검증 |
  | `LoginFilter.java` | 폼 로그인 인증 처리 |
  | `JwtUtil.java` | JWT 생성, 파싱, 검증 유틸리티 |
  | `AuthService.java` | 토큰 발급, 재발급, 로그아웃 로직 |
  | `AuthController.java` | 토큰 재발급/로그아웃 API |
  | `AuthUserDetails.java` | UserDetails + OAuth2User 구현체 |
  | `AuthenticationManagerConfig.java` | 패스워드 인코더, AuthenticationManager 빈 |
  | `JwtHandshakeInterceptor.java` | WebSocket 핸드셰이크 인증 |