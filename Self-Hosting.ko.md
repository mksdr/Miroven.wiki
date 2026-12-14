# 클라이언트 자체 호스팅

[English](Self-Hosting) · **한국어**

클라이언트는 정적 파일로 빌드합니다. API와 홈페이지는 독립적으로 릴리스합니다.

클라이언트·API 호환성을 확인한 태그 또는 전체 커밋 SHA를 선택해 빌드하고 소스 ref를 기록합니다. 고정하지 않은 `main`을 릴리스 소스로 간주하지 않습니다. 지원 런타임은 `web/package.json`, 실제 CI·Docker 런타임은 `.github/workflows/ci.yml`·`Dockerfile`에서 확인합니다. 소스·도구 준비는 [개발 안내](Client-Development.ko)를 참고하세요.

## 자체 호스팅 설정

[`web/.env.example`](https://github.com/mksdr/Miroven/blob/HEAD/web/.env.example)을 참고해 빌드 환경을 설정합니다. 소스 수정 없이 아래 값으로 바꿀 수 있습니다.

| 공개 빌드 변수 | 의미 |
| --- | --- |
| `NEXT_PUBLIC_APP_URL` | 앱 origin. canonical·OG·sitemap·robots에 사용 |
| `NEXT_PUBLIC_MIROVEN_API_URL` | 빈 값: 로컬 전용, `/api/v1`: 동일 origin, HTTPS 절대 URL: 분리 API |
| `NEXT_PUBLIC_WEBSITE_URL` | 소개·약관·개인정보 링크를 제공하는 홈페이지 기본 주소 |

설정 생략 시 앱·홈페이지 주소에는 공식 서비스 기본값을 사용합니다. 자체 호스팅에서는 명시적으로 지정합니다.
API URL은 HTTPS 또는 loopback 개발 HTTP만 허용합니다. 변경하면 재빌드합니다.
Docker 빌드에는 같은 이름의 `--build-arg`를 전달합니다. 실행 중인 정적 컨테이너의 env만 바꾸지 않습니다.
서버 비밀키·DB·SMTP 자격증명은 이 변수에 넣지 않습니다. 정책 문구·연락처도 실제 운영에 맞춰 검토합니다.

서버의 `MIROVEN_PUBLIC_ORIGIN`은 앱 origin, `MIROVEN_API_ORIGIN`은 API origin입니다.
동일 origin 또는 같은 site의 HTTPS 서브도메인을 지원합니다. 서로 다른 site의 쿠키 인증은 지원하지 않습니다.
API 쿠키는 host-only·HttpOnly·Secure·SameSite=Lax다. 홈페이지·미리보기에는 운영 API를 연결하지 않습니다.
호스팅은 `out/_headers`의 CSP/보안 헤더를 적용해야 합니다. SW는 API를 캐시하지 않습니다.
주소 변경 시 [백업·복구](Backup-and-Restore.ko)로 IndexedDB를 옮깁니다.

## 대응 소스 제공

동일한 완료 빌드의 JavaScript와 `out/source/`를 함께 배포하며 Docker 이미지에도 포함합니다. `/notice`에서 `miroven-source.tar.gz`·`SHA256SUMS`·파일별 명세에 접근합니다. 아카이브에는 실제 소스 입력과 공개 빌드 설정을 포함합니다. GitHub 자동 저장소 ZIP·tar만으로 빌드별 설정을 제공하지는 않습니다. 배포물 옆에서 소스 다운로드에 접근할 수 있게 하고 CDN·릴리스 호스트에 이전 JavaScript가 남아 있는 동안 해당 소스도 보존합니다. 만료되는 CI 아티팩트는 배포 경로가 아닙니다.

수신자는 Git 메타데이터나 비공개 서명 도구 없이 아카이브를 풀고 `BUILD-SETTINGS.json`을 빌드 환경에 설정한 뒤 동봉된 재빌드 안내를 따릅니다. [개발 안내](Client-Development.ko#대응-소스)를 참고하세요. 실제 호스팅의 접근·보존·배포 조건은 별도로 확인하며 저장소 자동화가 이를 설정하거나 검증하지는 않습니다.

## PWA 배포와 업데이트

완료된 한 번의 `npm run build`에서 나온 `out/` 전체를 배포합니다. 후처리한 `sw.js`·생성된 `_headers`·셸·모든 JS/CSS 청크를 포함해야 합니다. 워커는 전체 셸·실행 자산 사전 캐시가 끝나야 활성화하며 필수 청크 누락은 설치를 실패시킵니다. 이전 빌드를 실행 중인 온라인 문서를 위해 콘텐츠 주소 기반 자산도 유지하고, 각 응답에 맞는 CSP·MIME 헤더를 적용합니다. CDN이 서로 다른 배포의 HTML·Service Worker·자산을 섞지 않도록 합니다.

온라인 `/` 탐색·해시 없는 셸은 HTTP 캐시를 재검증하는 Network First입니다. 실패·성공이 아닌 HTTP 응답에는 캐시 HTML을 덮어쓰지 않고 설치된 완전한 빌드로 대체합니다. 제어권 전환은 기존 탭을 새로고침하지 않으며 안전하게 정리할 수 있을 때까지 이전 앱 캐시에서 지연 로딩에 필요한 파일을 제공할 수 있도록 보존합니다. 브라우저 캐시 정리로 오프라인 자원이 없어질 수 있으며 일기 백업을 대신하지 않습니다. 경계·준비 조건·Safari Worker 처리·검증은 [PWA·업데이트](PWA-and-Updates.ko)를 따릅니다.

`npm run test:offline`·`npm run test:updates`는 로컬 프로덕션 출력과 통제한 A/B 전환을 검증합니다. 과거 릴리스 호환성이나 CDN 배포 일관성까지 입증하지 않으므로 실제 호스트의 업데이트·실패 동작은 별도로 확인합니다. [성능 측정](Client-Performance.ko)도 의도한 빌드·설정으로 실행해야 합니다.

## 빌드와 배포

Miroven의 `web/`에서 `npm ci`, `npm run build`를 실행하고 `out/`을 배포합니다. Pages의 root는 `web`, build는 `npm run build`, output은 `out`입니다. `next build`만 실행하면 CSP·SW 후처리가 빠집니다.

Docker는 Miroven 루트에서 빌드합니다. 아래 태그는 직접 만드는 로컬 이미지의 예시이며 공개 레지스트리 이미지를 의미하지 않습니다.

```sh
docker build -t miroven-client:local --build-arg NEXT_PUBLIC_APP_URL=https://journal.example.com --build-arg NEXT_PUBLIC_MIROVEN_API_URL= --build-arg NEXT_PUBLIC_WEBSITE_URL=https://www.example.com .
```

서버 설치·DB/worker·운영 백업은 Miroven-API의 [API 배포](API-Deployment.ko), [API 운영](API-Operations.ko)를 따릅니다. 다중 사진에는 서버 migration `0004_attachments`가 필요하며 현재 API 배포에는 계정 한도 조회용 `0005_subscriptions`와 동기화 DB 사용량 집계용 `0006_sync_budgets`를 포함해 Alembic `head` 전체를 적용하세요. 로컬 통합 개발은 [개발 안내](Client-Development.ko)를 참고하세요.
