# 클라이언트 자체 호스팅

[English](Self-Hosting) · **한국어**

클라이언트는 정적 파일로 빌드합니다. API와 홈페이지는 독립적으로 릴리스합니다.

클라이언트·API 호환성을 확인한 태그 또는 전체 커밋 SHA를 선택해 빌드하고 소스 ref를 기록합니다. 고정하지 않은 `main`을 릴리스 소스로 간주하지 않습니다. 지원 런타임은 `web/package.json`, 실제 CI·Docker 런타임은 `.github/workflows/ci.yml`·`Dockerfile`에서 확인합니다. 소스·도구 준비는 [개발 안내](Client-Development.ko)를 참고하세요.

## 자체 호스팅 설정

[`web/.env.example`](https://github.com/mksdr/Miroven/blob/HEAD/web/.env.example)을 참고해 빌드 환경을 설정한다. 소스 수정 없이 아래 값으로 바꿀 수 있다.

| 공개 빌드 변수 | 의미 |
| --- | --- |
| `NEXT_PUBLIC_APP_URL` | 앱 origin. canonical·OG·sitemap·robots에 사용 |
| `NEXT_PUBLIC_MIROVEN_API_URL` | 빈 값: 로컬 전용, `/api/v1`: 동일 origin, HTTPS 절대 URL: 분리 API |
| `NEXT_PUBLIC_WEBSITE_URL` | 소개·약관·개인정보 링크를 제공하는 홈페이지 기본 주소 |

설정 생략 시 앱·홈페이지 주소에는 공식 서비스 기본값을 사용한다. 자체 호스팅에서는 명시적으로 지정한다.
API URL은 HTTPS 또는 loopback 개발 HTTP만 허용한다. 변경하면 재빌드한다.
Docker 빌드에는 같은 이름의 `--build-arg`를 전달한다. 실행 중인 정적 컨테이너의 env만 바꾸지 않는다.
서버 비밀키·DB·SMTP 자격증명은 이 변수에 넣지 않는다. 정책 문구·연락처도 실제 운영에 맞춰 검토한다.

서버의 `MIROVEN_PUBLIC_ORIGIN`은 앱 origin, `MIROVEN_API_ORIGIN`은 API origin이다.
동일 origin 또는 같은 site의 HTTPS 서브도메인을 지원한다. 서로 다른 site의 쿠키 인증은 지원하지 않는다.
API 쿠키는 host-only·HttpOnly·Secure·SameSite=Lax다. 홈페이지·미리보기에는 운영 API를 연결하지 않는다.
호스팅은 `out/_headers`의 CSP/보안 헤더를 적용해야 한다. SW는 API를 캐시하지 않는다.
주소 변경 시 [백업·복구](Backup-and-Restore.ko)로 IndexedDB를 옮긴다.


## 빌드와 배포

Miroven의 `web/`에서 `npm ci`, `npm run build`를 실행하고 `out/`을 배포합니다. Pages의 root는 `web`, build는 `npm run build`, output은 `out`입니다. `next build`만 실행하면 CSP·SW 후처리가 빠집니다.

Docker는 Miroven 루트에서 빌드합니다. 아래 태그는 직접 만드는 로컬 이미지의 예시이며 공개 레지스트리 이미지를 의미하지 않습니다.

```sh
docker build -t miroven-client:local --build-arg NEXT_PUBLIC_APP_URL=https://journal.example.com --build-arg NEXT_PUBLIC_MIROVEN_API_URL= --build-arg NEXT_PUBLIC_WEBSITE_URL=https://www.example.com .
```

서버 설치·DB/worker·운영 백업은 Miroven-API의 [API 배포](API-Deployment.ko), [API 운영](API-Operations.ko)를 따릅니다. 다중 사진에는 서버 migration `0004_attachments`가 필요하며 현재 API 배포에는 계정·한도 조회용 `0005_subscriptions`를 포함한 Alembic `head` 전체를 적용합니다. 로컬 통합 개발은 [개발 안내](Client-Development.ko)를 참고하세요.
