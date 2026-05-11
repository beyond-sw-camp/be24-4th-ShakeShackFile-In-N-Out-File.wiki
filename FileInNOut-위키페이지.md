Welcome to the be24-4th-ShakeShackFile-In-N-Out-File wiki!

## 목차

1. [위키 개요](#1-위키-개요)
2. [보안 및 인증](#2-보안-및-인증)
3. [파이프 라인](#3-파이프-라인)
4. [관리자 계정 및 유저간의 권한](#4-관리자-계정-및-유저간의-권한)
5. [파일 드라이브](#5-파일-드라이브)
6. [실시간 채팅](#6-실시간-채팅)
7. [실시간 협업 워크 스페이스](#7-실시간-협업-워크-스페이스)
8. [구독 결제](#8-구독-결제)
9. [모니터링 및 Exception 설정](#9-모니터링-및-exception-설정)
10. [기타](#10-기타)

## 1. 위키 개요

WaffleBear는 파일 드라이브, 실시간 채팅, 협업 워크스페이스, 권한 관리, 구독 결제, 관리자 대시보드까지 포함한 협업형 백엔드 서비스입니다.  
이 위키는 기능별로 구조를 나누고, 각 기능이 어떤 요청 흐름으로 동작하는지 한눈에 확인할 수 있도록 정리하는 것을 목표로 합니다.

### 이 문서에서 다루는 범위

- 로그인과 토큰 기반 인증
- 관리자 전용 기능과 일반 사용자 기능의 분리
- 파일 업로드, 폴더 관리, 공유, 휴지통, 잠금
- 실시간 채팅과 SSE/WebSocket 기반 알림
- 워크스페이스 생성, 초대, 역할 관리, 자산 첨부
- 구독 결제와 저장소 용량 플랜
- 예외 처리와 모니터링

![Image](https://github.com/user-attachments/assets/3cfe1135-3daf-4edd-9969-cde84ccad908)

## 2. 보안 및 인증

로그인과 인증은 JWT 기반으로 동작하고, 리프레시 토큰은 쿠키로 관리합니다.  
`LoginFilter`가 로그인 요청을 처리하고, `JwtFilter`가 이후 요청에서 `Authorization: Bearer <token>`을 검증합니다.

### 핵심 흐름

1. 사용자가 `POST /login`으로 이메일과 비밀번호를 전송합니다.
2. `LoginFilter`가 인증을 수행하고 access token / refresh token을 발급합니다.
3. access token은 응답 헤더와 바디에 전달되고, refresh token은 `refresh` 쿠키로 내려갑니다.
4. 이후 요청은 `JwtFilter`가 토큰을 검증한 뒤 사용자 정보를 `AuthUserDetails`로 주입합니다.
5. 토큰 만료 시 `POST /auth/reissue`로 재발급할 수 있습니다.
6. 로그아웃은 `POST /auth/logout`으로 refresh 토큰을 제거합니다.

### 관련 컴포넌트

- `src/main/java/com/example/WaffleBear/config/Filter/LoginFilter.java`
- `src/main/java/com/example/WaffleBear/config/Filter/JwtFilter.java`
- `src/main/java/com/example/WaffleBear/user/controller/AuthController.java`
- `src/main/java/com/example/WaffleBear/user/controller/UserController.java`
- `src/main/java/com/example/WaffleBear/config/SecurityConfig.java`
- `src/main/java/com/example/WaffleBear/utils/JwtUtil.java`

## 3. 파이프 라인

이 섹션은 코드 배포와 검증 흐름을 설명하는 곳입니다.  
현재 프로젝트는 Spring Boot 기반이므로, 일반적으로 아래 순서로 설명하면 읽기 좋습니다.

### 권장 서술 구조

1. 개발 브랜치에 코드가 반영됩니다.
2. CI에서 빌드와 테스트가 실행됩니다.
3. 아티팩트 또는 Docker 이미지를 생성합니다.
4. 배포 서버에 반영합니다.
5. 운영 환경에서 헬스체크와 검증 요청을 수행합니다.
6. 장애 시 로그와 모니터링 대시보드로 원인을 확인합니다.



## 6. 실시간 채팅

채팅은 채팅방 생성, 초대, 입장, 퇴장, 메시지 조회, 읽음 처리, 파일 첨부를 중심으로 동작합니다.  
WebSocket과 SSE가 함께 사용되어 실시간 상태 갱신이 이뤄집니다.

### 핵심 흐름

1. 사용자가 채팅방을 생성합니다.
2. 다른 사용자를 이메일로 초대합니다.
3. 채팅방 목록을 조회하고 입장/퇴장을 수행합니다.
4. 메시지를 보내고 히스토리를 조회합니다.
5. 읽음 상태와 미리보기 업데이트가 실시간으로 반영됩니다.

### 관련 컴포넌트

- `src/main/java/com/example/WaffleBear/chat/ChatRoomController.java`
- `src/main/java/com/example/WaffleBear/chat/ChatMessageController.java`
- `src/main/java/com/example/WaffleBear/config/WebSocketConfig.java`
- `src/main/java/com/example/WaffleBear/config/sse/SseController.java`
- `src/main/java/com/example/WaffleBear/config/sse/SseService.java`


## 7. 실시간 협업 워크 스페이스

워크스페이스는 협업 문서/보드의 중심 기능입니다.  
워크스페이스 생성 후 UUID로 조회하고, 공개 여부와 역할을 관리하며, 워크스페이스 자산도 함께 다룰 수 있습니다.

### 핵심 흐름

1. 사용자가 워크스페이스를 생성합니다.
2. `idx` 또는 `uuid`로 워크스페이스를 조회합니다.
3. 공개 상태를 바꾸고, 역할 정보를 불러오거나 저장합니다.
4. 사용자 초대와 권한 부여를 통해 협업 멤버를 관리합니다.
5. 워크스페이스에 첨부된 자산을 업로드하거나 드라이브로 저장합니다.

### 관련 컴포넌트

- `src/main/java/com/example/WaffleBear/workspace/controller/PostController.java`
- `src/main/java/com/example/WaffleBear/workspace/asset/WorkspaceAssetController.java`
- `src/main/java/com/example/WaffleBear/workspace/service/PostService.java`
- `src/main/java/com/example/WaffleBear/workspace/asset/WorkspaceAssetService.java`
- `src/main/java/com/example/WaffleBear/config/sse/SseService.java`


## 8. 구독 결제

구독 결제는 저장소 용량 플랜과 연결되어 있습니다.  
결제 생성 후 검증을 완료해야 저장 용량이 실제로 반영되고, 만료일과 상품 정보도 함께 관리됩니다.

### 핵심 흐름

1. 사용자가 상품 또는 플랜을 선택합니다.
2. 주문 생성 API가 결제 주문 정보를 만듭니다.
3. 결제 완료 후 검증 API가 외부 결제 정보를 확인합니다.
4. 검증 성공 시 저장소 플랜과 만료일이 반영됩니다.
5. 파일 업로드 용량 제한이 구독 상태에 따라 달라집니다.

### 관련 컴포넌트

- `src/main/java/com/example/WaffleBear/order/controller/OrderController.java`
- `src/main/java/com/example/WaffleBear/order/service/OrderService.java`
- `src/main/java/com/example/WaffleBear/config/PortoneConfig.java`
- `src/main/java/com/example/WaffleBear/file/service/StoragePlanService.java`



## 9. 모니터링 및 Exception 설정

예외 처리와 모니터링은 서비스 안정성 설명에 꼭 들어가면 좋습니다.  
현재 프로젝트는 전역 예외 처리기와 Actuator/Micrometer 기반 추적 구성을 함께 사용할 수 있습니다.

### 핵심 흐름

1. 요청 처리 중 검증 실패나 비즈니스 오류가 발생하면 전역 예외 처리기가 응답을 표준화합니다.
2. 잘못된 입력은 400 계열, 서버 내부 오류는 500 계열로 반환됩니다.
3. Actuator와 tracing 설정을 통해 운영 상태를 확인할 수 있습니다.
4. 저장소 사용량, 워크스페이스 사용량, 채팅 사용량은 관리자 분석 화면에서 확인할 수 있습니다.

### 관련 컴포넌트

- `src/main/java/com/example/WaffleBear/common/exception/GlobalExceptionHandler.java`
- `src/main/resources/application.yml`
- `src/main/java/com/example/WaffleBear/administrator/StorageAnalyticsService.java`
- `src/main/java/com/example/WaffleBear/administrator/AdministratorController.java`


## 10. 기타

이 섹션에는 위 목차에 직접 들어가지 않지만 프로젝트 이해에 도움이 되는 기능을 정리하면 좋습니다.

### 포함하면 좋은 항목

- 이메일 인증과 초대 메일
- OAuth2 로그인
- 프로필 및 설정 기능
- 미니 게임 또는 부가 기능
- Swagger/OpenAPI 문서
- WebSocket/SSE 연결 설정

### 현재 프로젝트 기준 예시

- `src/main/java/com/example/WaffleBear/email/EmailVerifyService.java`
- `src/main/java/com/example/WaffleBear/feater/FeaterController.java`
- `src/main/java/com/example/WaffleBear/config/SwaggerConfig.java`
- `src/main/java/com/example/WaffleBear/legup/*`

