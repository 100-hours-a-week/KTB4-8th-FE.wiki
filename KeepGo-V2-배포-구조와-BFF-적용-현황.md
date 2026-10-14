# KeepGo V2 배포 구조와 BFF 적용 현황

## 1. 정적 배포 전환 배경

V2 개발 서버를 S3 + CloudFront로 구성하는 과정에서 정적 export 빌드 실패가 공유되었습니다. 현재 지하철역 검색 BFF는 요청마다 실행되는 Next.js 서버 코드이므로 S3에서 실행할 수 없습니다. 직접적인 빌드 오류는 CI 로그로 확인해야 합니다.

페이지가 사전 렌더링되어도 BFF 등 서버 기능이 남아 있으면 앱 전체를 정적 export할 수 없습니다. BFF 이전과 함께 기존 `rewrites` 등 서버 의존 설정도 확인해야 합니다. 

## 2. 현재 지하철역 검색 BFF

카카오 REST API 키를 브라우저에 노출하지 않기 위해 Next.js 서버에서 카카오 API를 호출합니다.

| 처리 | 담당 |
| --- | --- |
| `/bff/regions/subway-stations` 요청 처리 | Next.js 서버 |
| 카카오 키 보관·API 호출 | Next.js 서버 |
| 지하철역 필터링 및 역명·호선·주소·좌표 정리 | Next.js 서버 |
| 같은 역의 호선 묶기·배지 표시 | 브라우저 FE |

## 3. 배포 구조와 검색 API 이전 선택지

| 구분 | V1 | V2 개발 서버 계획 |
| --- | --- | --- |
| 화면 제공 | Next.js Node 컨테이너 | S3 + CloudFront |
| 요청 경로 분배 | Nginx | CloudFront |
| 서비스 API·로그인 | Nginx → BE | CloudFront → ALB → BE |
| 지하철역 검색 | Next.js BFF → 카카오 | BE 이관 또는 Lambda BFF |

CloudFront 단일 도메인은 유지합니다. 컨테이너 추가는 인프라 변경 부담이 있어, 클라우드 담당자가 Lambda 활용을 제안한 상황입니다.

| 선택지 | 처리 방식 | 필요한 작업 |
| --- | --- | --- |
| BE 이관 | BE가 키를 보관하고 카카오를 호출합니다 | BE API 구현 및 FE 호출 변경 |
| Lambda BFF | Lambda가 기존 검색 서버 로직을 실행합니다 | 함수 이전·배포 및 CloudFront 경로 연결 |

두 방식 모두 검색 UI와 호선 배지는 FE에 유지할 수 있습니다. Lambda를 선택하면 코드·배포 담당과 개발·운영의 검색 로직 공유 방식을 정해야 합니다.

## 4. 현재 BE 인증 구조

| 항목 | 현재 처리 |
| --- | --- |
| 구글 로그인 | BE가 `/oauth2/authorization/google`과 `/login/oauth2/code/google` 콜백을 처리합니다 |
| 로그인 완료 | BE가 FE로 리다이렉트하며 URL에 `accessToken`, `expiresIn`, `initialLogin`을 전달합니다 |
| access token | RS256 JWT입니다. BE가 서명·만료 등과 블랙리스트를 검증합니다 |
| FE 토큰 보관 | 메모리와 localStorage에 access token을 저장합니다 |
| API 호출 | FE가 `Authorization: Bearer` 헤더로 BE를 호출합니다 |
| refresh token | BE가 난수를 발급하고 해시·회전·폐기를 관리합니다 |
| refresh 쿠키 | `refresh_token`, HttpOnly, Secure, SameSite=Lax입니다. Path는 `/api/v1/user/auth-session`입니다 |
| 갱신 | `POST /api/v1/user/auth-session/refresh`로 새 토큰을 요청합니다. 실제 동작 검증이 필요합니다 |
| 로그아웃 | `DELETE /api/v1/user/auth-session`에서 토큰 폐기를 처리합니다 |
| 보안 설정 | 로컬 코드에서 CORS·CSRF는 비활성화되어 있습니다. 쿠키 기반 갱신의 CSRF 방어를 검토해야 합니다 |

현재 노출 지점은 URL의 access token과 localStorage 보관입니다. URL은 로그 등에 남을 수 있고, localStorage는 XSS 발생 시 읽힐 수 있습니다. 구글 API용 OAuth 토큰과 KeepGo 서비스 JWT는 구분합니다.

## 5. 인증 BFF 확대 시 달라지는 점

| 구분 | 현재 | 인증 BFF 확대안 |
| --- | --- | --- |
| 브라우저 인증 정보 | JS에서 access token을 사용합니다 | HttpOnly 세션 쿠키를 사용합니다 |
| 보호된 API 호출 | FE → BE | FE → BFF → BE |
| 토큰 관리 | BE 발급, FE access token 보관 | BFF에서 토큰 보관·갱신 |
| BE 책임 | JWT 검증·API 접근 검사 | 기존 Bearer 검증을 유지할 수 있으며 계약 확인이 필요합니다 |
| 기대 효과 | refresh token은 이미 HttpOnly로 보호합니다 | access token도 브라우저 JS에 전달하지 않을 수 있습니다 |
| 추가 부담 | 기존 갱신·보안 처리 | 프록시 경로, 세션 저장, CSRF 방어, 추가 중계 비용·지연 검토 |


## 6. BFF 없이 할 수 있는 인증 개선

기존 BE의 JWT 검증과 FE의 Bearer 헤더 요청을 유지하면서 아래 개선을 검토할 수 있습니다.

| 개선 | 기대 효과 | 필요한 작업 |
| --- | --- | --- |
| access token을 localStorage 대신 메모리에만 보관합니다 | 브라우저 영구 저장소에 토큰을 남기지 않습니다 | FE 저장 로직 변경 및 새로고침·재방문 시 refresh 쿠키를 이용한 인증 복원 |
| 로그인 리다이렉트 URL에 access token을 포함하지 않습니다 | URL을 통한 방문 기록·로그 등의 토큰 노출을 줄입니다 | BE 리다이렉트 변경 및 FE가 로그인 직후 갱신 API로 access token을 받는 흐름 구현 |
| Sentry 수집 정보에서 URL·헤더 등의 토큰을 제거합니다 | 오류 수집 도구로 토큰이 전송되는 것을 줄입니다 | 마스킹 설정과 실제 수집 결과 확인. 첨부 자료에는 완료로 표시되어 있으나 최신 적용 상태 확인이 필요합니다 |

로그인 직후와 새로고침 시에는 `POST /api/v1/user/auth-session/refresh`를 호출해 access token을 JSON으로 받고 메모리에 저장하는 방식을 검토합니다. 먼저 refresh 쿠키만으로 올바른 회원의 토큰을 재발급할 수 있는지, 응답 형식과 동시 갱신 처리가 정상인지 BE와 확인해야 합니다.
