# 설치와 검증

[English](Client-Development) · **한국어**

Miroven 클라이언트 v1.1.0 기준입니다.


작업 폴더는 `Miroven/`, 웹은 `web/`, API는 형제 `Miroven-API/`에 둔다.
Node 22.13 이상·npm이 필요하며 통합 실행에는 Docker Compose Linux 엔진을 사용한다.

## 로컬 전용

```sh
cd web
npm ci
npm run dev
```

`NEXT_PUBLIC_MIROVEN_API_URL`이 비어 있으면 로컬 전용이다. 정적 빌드는 `npm run build`, 결과는 `out/`.

[정적 앱 자체 호스팅](Self-Hosting.ko)에서 공개 빌드 변수와 보안 헤더 설정을 확인합니다.

## 동일 origin 개발 스택

API 폴더에서:

```sh
uv run python scripts/bootstrap_local.py
docker compose -f compose.yaml -f compose.web.yaml up -d --build --wait
```

앱 `http://localhost:8080`, 개발 메일함 `http://localhost:8025`. 기존 env는 덮어쓰지 않는다.
종료는 같은 파일 조합의 `down`이며 `--volumes`는 사용하지 않는다.
운영용 파일·이미지·백업·공식 도메인은 Miroven-API의 [API 배포](API-Deployment.ko)를 따른다.

## 검증

`web/`에서 `npm run verify:fast`는 lint·단위·비밀정보 검사,
`npm run verify:full`은 빌드·HTML·CSP·SW·번들·로컬 브라우저까지 포함한다.
브라우저는 `npx playwright install chromium webkit`으로 준비한다.
API 타입 변경 후 `npm run api:generate`, 일치 확인은 `npm run api:check`.

실제 API 통합은 Mailpit 개발 스택에서만 실행한다. 아래는 분리 origin 재현용 PowerShell이다.
동일 origin 스택은 먼저 같은 파일 조합으로 종료한다.

```powershell
# Miroven-API 폴더
 docker compose -f compose.yaml -f compose.split-dev.yaml up -d --build --wait
# Miroven/web 폴더
$env:NEXT_PUBLIC_APP_URL='http://127.0.0.1:3100'
$env:NEXT_PUBLIC_MIROVEN_API_URL='http://127.0.0.1:8000/api/v1'
npm run build
$env:MIROVEN_INTEGRATION_URL='http://127.0.0.1:3100'
$env:MIROVEN_INTEGRATION_API_ORIGIN='http://127.0.0.1:8000'
npm run test:integration
```

Playwright가 정적 서버를 시작한다. 종료는 API 폴더의 동일 Compose 조합으로 `down`.
통합 테스트는 개발 DB에 가짜 계정·암호문을 남길 수 있으며 외부 이메일은 발송하지 않는다.
Free/Pro 통합 항목을 실행하려면 전용 개발 API의 `MIROVEN_ADMIN_EMAILS`에 합성 이메일을 추가하고, `test:integration` 실행 시 같은 주소를 `MIROVEN_INTEGRATION_ADMIN_EMAIL`로 지정한다. 이 항목은 Mailpit으로 회원·관리자에 로그인해 서버 기준 체험·해지·만료와 한도 표시를 검증한다. 관리자 설정이 없으면 이 항목만 별도로 스킵되며 기존 동기화·삭제 항목은 계속 실행한다.
Windows 샌드박스의 연결·파일 생성 제약은 테스트 실패와 구분한다. Vitest 임시 캐시는
필요하면 무시되는 `web/.local/tmp`에 `TEMP`·`TMP`를 지정한다.
