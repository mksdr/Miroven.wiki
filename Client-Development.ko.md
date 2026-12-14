# 설치와 검증

[English](Client-Development) · **한국어**

작업 폴더는 `Miroven/`, 웹은 `web/`, API는 형제 `Miroven-API/`에 둡니다.
클라이언트가 `web/package.json`에 선언한 최소 요구 사항은 Node.js 22.13.0입니다. 의존성은 npm으로 설치하세요. 통합 개발 스택을 실행하려면 Linux 엔진을 쓰는 Docker Compose도 필요합니다.

CI와 Docker 빌드는 현재 Node.js 24.24.0을 사용합니다. 정확한 설정값은 저장소의 `Dockerfile`과 `.github/workflows/ci.yml`에서 확인합니다. 최종 이미지는 Nginx로 정적 파일을 제공합니다. 두 앱 CI 작업은 setup-node 자동 캐시를 끄고 아래의 명시적 공유 캐시 정책을 사용합니다. Action을 갱신할 때는 해당 Action의 런타임·러너 요구사항을 확인합니다.

`web/package.json`의 Node 타입 선언은 CI·Docker 런타임의 주 버전에 맞춥니다. 타입 선언은 Node를 설치·업그레이드하지 않으며, 최신 타입 검사 통과만으로 `engines.node`의 최소 지원 런타임 호환성이 검증되지는 않습니다.

## 소스와 도구 구성

개발 시 클라이언트는 `Miroven/`, API는 형제 `Miroven-API/`에 둡니다. 재현 가능한 배포에는 각 저장소에서 호환성을 확인한 태그 또는 전체 커밋 SHA를 선택하고 해당 ref를 checkout한 뒤 빌드합니다. API를 옆에 두거나 스크립트의 형제 경로를 조정하고, 검증 기록에 두 ref와 관련 미커밋 변경을 남깁니다.

지원 런타임·의존성 선언은 `web/package.json`, 실제 의존성 버전은 `web/package-lock.json`을 확인하고 `npm ci`로 재현합니다. 설치된 `node_modules`는 오래됐을 수 있으며 패키지 버전만으로 소스 시점을 식별하지 않습니다.

### 대응 소스

`npm run build`는 실제 애플리케이션 입력, 고정된 HEIC 소스 아카이브·패치·빌드 스크립트·잠금 파일·공개 빌드 설정을 `out/source/`에 묶습니다. 일반 빌드 경로에서는 패키징 단계에서 HEIC 소스·레시피·vendor 해시를 한 번 검사합니다. `/notice`에서 아카이브·체크섬·파일 명세에 접근합니다. Git checkout·Docker context·다운로드 소스 모두 `.git` 없이 같은 방식으로 동작합니다.

선언된 소스 디렉터리와 필수 루트 파일을 자동 수집하므로 파일별 승인 목록이나 갱신 명령 없이 추가·수정·삭제를 반영합니다. 포함 대상 디렉터리의 미추적 파일도 동봉합니다. 개인 자료는 해당 디렉터리 밖에 보관하세요. 의존성·빌드 출력·비공개 및 생성물 디렉터리는 제외하고, 포함 경로의 비밀정보용 파일명과 심볼릭 링크는 거부합니다. 경로 검사만으로 파일 내용의 비밀정보 부재를 인증하지는 않습니다.

아카이브를 풀고 `BUILD-SETTINGS.json`의 값을 빌드 환경에 설정한 뒤 `web/`에서 `npm ci`, `npm run build`를 실행합니다. 동봉된 `REBUILD.md`와 `tools/heic/README.md`에서 앱·네이티브 재빌드와 수정 라이브러리 교체 방법을 확인합니다. 저장소와 `web/`의 상대 구조를 유지하세요.

### HEIC 네이티브 검증

일반 빌드는 Docker 없이 저장된 vendor 모듈을 사용합니다. 네이티브 명령은 Linux amd64 컨테이너를 지원하는 Docker가 필요하며, 수정 라이브러리 브라우저 검증에는 Chromium도 필요합니다(`npx playwright install --with-deps chromium`). `web/`에서 실행합니다.

| 명령 | 용도 |
| --- | --- |
| `npm run heic:rebuild` | 네이티브 라이브러리·래퍼를 재빌드하고 vendor 출력과 해시 갱신 |
| `npm run heic:verify` | 새 네이티브·래퍼 빌드와 저장된 출력 비교 |
| `npm run heic:verify:source` | 다운로드 소스의 의존성 설치·앱 빌드·재패키징 해시 비교와 네이티브 출력 재현 |
| `npm run heic:verify:relink` | 임시 트리에서 두 네이티브 버전 함수를 수정·재빌드·재결합하고 Chromium에서 실제 HEIC·HEIF 디코딩 |

Actions의 **HEIC source and relinking verification** workflow는 수동 실행합니다. 일반 CI는 기존 앱 검사를 수행하며 네이티브 실험은 별도로 실행합니다. probe 출력은 일반 배포물에 포함하지 않습니다. 네이티브 컴파일·링크는 네트워크 없이 수행하지만 고정 도구 이미지 생성과 잠금 의존성 설치에는 다운로드가 필요합니다.

빌더는 Node 이미지 digest, Emscripten 릴리스·커밋, Debian 저장소 스냅샷을 고정합니다. `EMCC_CORES=1`, `BINARYEN_CORES=1`로 호스트 CPU 수에 따른 최적화 출력 차이를 방지합니다. 날짜를 표시한 libheif 패치가 고정 SDK에 맞게 Embind 포인터 호출을 조정하며, 레시피는 생성된 CommonJS·AMD 어댑터를 ES-module export로 바꿉니다. 컴파일 전 upstream의 미리 컴파일된 코덱 입력을 제거합니다. HTTPS 설치 초기화에는 Node 공개 루트와 선택적 프록시 CA의 임시 번들을 사용하고 TLS 검증을 유지하며 이미지에서 임시 번들을 제거합니다.

저장 공간이 작은 `vfs` 환경에서는 같은 빌더 Dockerfile의 rootfs를 Docker local exporter로 내보낸 뒤 신뢰하는 디렉터리를 `HEIC_BUILDER_ROOTFS`로 명시합니다. 대체 backend는 도구 디렉터리를 읽기 전용으로 마운트하며 같은 SDK·버전·해시 검사를 사용합니다. 기본 backend는 고정 빌더 이미지입니다. 배포 경계는 [의존성 라이선스](Dependency-Licenses.ko)와 [소스 제공](Self-Hosting.ko#대응-소스-제공)을 참고하세요.

## 로컬 전용

```sh
cd web
npm ci
npm run dev
```

`NEXT_PUBLIC_MIROVEN_API_URL`이 비어 있으면 로컬 전용입니다. 정적 빌드는 `npm run build`, 결과는 `out/`.

[정적 앱 자체 호스팅](Self-Hosting.ko)에서 공개 빌드 변수와 보안 헤더 설정을 확인합니다.

## PR #28 검증 기록

[PR #28](https://github.com/mksdr/Miroven/pull/28)의 최종 head `af0bcc9a1ae555f88a90a6a9001153d27b7fd78c`와 base `990651a22269f7fb367cdf124ca7cab40efed733`를 GitHub 테스트 병합 `c759cfb744abf0be758cb2a60d497ca15f989665`로 검증한 CI 기록입니다. API checkout은 `cbf098e0f47c1eea589620773380b5999d5bd907`입니다. CI에는 로컬 소스 수정 없이 checkout한 코드를 사용했으며 다른 작업 트리·배포를 검증한 결과가 아닙니다.

- [웹 검증](https://github.com/mksdr/Miroven/actions/runs/41657238637/job/125990699021): `verify:full` 통과. 단위 344개·정적 출력 9개·브라우저 148개·오프라인/Worker 11개·실제 프로덕션 A/B 업데이트 1개가 통과했습니다. 일반 브라우저 실행에서 API 설정이 필요한 16개는 별도 생략했습니다. 기존 라이선스 검토 알림은 비차단입니다.
- [API/동기화 CI](https://github.com/mksdr/Miroven/actions/runs/41657238637/job/125990700018): Chromium 7개 통과, 별도 관리자/요금제 설정이 필요한 1개 생략입니다. 작업 성공이 생략 검사의 실행을 뜻하지 않습니다. PR 본문의 이전 별도 설정 API/계정 16개 결과와 최종 head CI는 구분합니다.
- 커밋/릴리스 정책·의존성 검토·CodeQL 분석·미리보기 배포 검사도 성공했습니다. 최종 head의 성능 벤치마크는 재실행하지 않았으며 과거 결과와 오프라인 보고 실패는 [성능 안내](Client-Performance.ko)에 기록합니다. 실기기·CDN 혼합 배포 동작은 검증 범위 밖입니다.

## 동일 origin 개발 스택

API 폴더에서:

```sh
uv run python scripts/bootstrap_local.py
docker compose -f compose.yaml -f compose.web.yaml up -d --build --wait
```

앱 `http://localhost:8080`, 개발 메일함 `http://localhost:8025`. 기존 env는 덮어쓰지 않습니다.
종료는 같은 파일 조합의 `down`이며 `--volumes`는 사용하지 않습니다.
운영용 파일·이미지·백업·공식 도메인은 Miroven-API의 [API 배포](API-Deployment.ko)를 따릅니다.

## 검증

`web/`에서 `npm run verify:fast`는 lint·단위·비밀정보 검사,
`npm run verify:full`은 라이선스 검사·빠른 검증·빌드·HTML·CSP·SW·번들·브라우저·오프라인·실제 A/B 프로덕션 업데이트 검사를 포함합니다.
브라우저는 `npx playwright install chromium firefox webkit`으로 준비합니다.
API 타입 변경 후 `npm run api:generate`, 일치 확인은 `npm run api:check`.

| 명령 | 범위 |
| --- | --- |
| `npm run test:offline` | 기존 프로덕션 출력의 HTTPS Chromium 시나리오·업데이트 검사와 Chromium/WebKit 사진 Worker 회귀 |
| `npm run test:updates` | 격리된 A/B 프로덕션 빌드를 만들고 Chromium에서 제어권 전환 후 이전 탭 지연 로딩 확인 |
| `npm run perf` / `npm run perf:built` | 선택 실행 성능 측정. 먼저 빌드 / 소스와 일치하는 기존 출력 재사용 |

계정 UI·백업·진단은 계정 열기 시 각각 로딩합니다. 기능은 해당 모듈 준비 전 비활성화하며 독립적으로 재시도할 수 있습니다. `lazy-features.spec.ts`는 Chromium·Firefox·iPhone 모의 WebKit에서 시작 로딩 경계·실패·로딩 중 닫기·잠금 취소·홈 프로필/복구 코드·준비 후 최초 오프라인 백업/진단을 확인합니다. Playwright WebKit이 오프라인에서 메모리 `File.text()`까지 막으므로 해당 파일 검사만 합성 텍스트를 미리 버퍼화합니다. 암호화·IndexedDB·다운로드는 실제 경로이며 iPhone 실기기의 파일 선택 동작까지 입증하지 않습니다. Chromium의 `composer-input.spec.ts`는 한글 IME 조합과 저장을 확인합니다.

전체 설치·열지 않은 기능의 오프라인 사용·셸 업데이트·이전 청크 보존·캐시 정리·Safari Worker 회귀는 [PWA·업데이트](PWA-and-Updates.ko)를 따릅니다. OpenSSL과 해당 브라우저가 필요합니다. `test:offline`은 최신 `out/`을 사용하고, `test:updates`는 원본 소스·`.env`·`.next/`·`out/`을 바꾸지 않고 `.local/update-builds/`에 로컬 전용 A/B 빌드를 만듭니다. 두 검사는 `verify:full`과 해당 CI에 포함됩니다. 기능 검증은 API 통합이나 성능 비교를 대신하지 않습니다. 선택 실행 [성능 안내](Client-Performance.ko)에 조건·산출물·실패 해석을 정리하며 벤치마크는 `verify:full`에 포함하지 않습니다.

작성창은 hydration과 초기 로컬 기록 읽기가 끝난 뒤 사용할 수 있습니다. 초기 사용 안내와
iOS 저장소 안내는 조작 가능한 화면을 그리기 전에 결정하며, 로컬 작성은 계정 인증이나
지연된 초안 복원을 기다리지 않습니다. 정적 HTML의 저장 버튼은 비활성 상태로 시작합니다.
`composer-startup.spec.ts`는 Chromium·Firefox·iPhone 에뮬레이션 WebKit에서 안내 시점과
설정 읽기 실패를 검증합니다. 인용 테스트는 사용 안내 완료 상태에서 시작하고 인용 부착·해제를
확인한 뒤 다음 단계로 진행합니다. 최초 방문 동작은 별도 테스트로 계속 검증합니다.

실제 API 통합은 Mailpit 개발 스택에서만 실행합니다. 아래는 분리 origin 재현용 PowerShell입니다.
동일 origin 스택은 먼저 같은 파일 조합으로 종료합니다.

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

Playwright가 정적 서버를 시작합니다. 종료는 API 폴더의 동일 Compose 조합으로 `down`.
통합 테스트는 개발 DB에 가짜 계정·암호문을 남길 수 있으며 외부 이메일은 발송하지 않습니다.
Free/Pro 통합 항목을 실행하려면 전용 개발 API의 `MIROVEN_ADMIN_EMAILS`에 합성 이메일을 추가하고, `test:integration` 실행 시 같은 주소를 `MIROVEN_INTEGRATION_ADMIN_EMAIL`로 지정합니다. 이 항목은 Mailpit으로 회원·관리자에 로그인해 서버 기준 체험·해지·만료와 한도 표시를 검증합니다. 관리자 설정이 없으면 이 항목만 별도로 스킵되며 기존 동기화·삭제 항목은 계속 실행합니다.
Windows 샌드박스의 연결·파일 생성 제약은 테스트 실패와 구분합니다. Vitest 임시 캐시는
필요하면 무시되는 `web/.local/tmp`에 `TEMP`·`TMP`를 지정합니다.

## GitHub Actions 검증

`.github/workflows/ci.yml`은 로컬 브라우저 검사에 Chromium·Firefox·WebKit을, API/동기화 통합 검사에 Chromium을 설치합니다. 두 작업은 Playwright의 Linux 의존성 설치 전에 일회용 러너의 `/etc/apt/sources.list.d/`에서 `packages.microsoft.com`을 참조하는 APT 소스 파일을 비활성화합니다. 해당 저장소는 검사 대상 브라우저에 필요하지 않으므로 Microsoft 저장소 장애가 Ubuntu 의존성 설치를 막지 않게 합니다. APT 서명 검증과 Playwright 설치 실패는 계속 작업 실패로 처리합니다.

두 작업은 먼저 러너의 `/etc/apt/apt-mirrors.txt` 우선순위를 변경해 `https://archive.ubuntu.com/ubuntu/`, `https://security.ubuntu.com/ubuntu/`, Azure 미러 순으로 시도합니다. 느린 Azure 미러를 기다리기 전에 Ubuntu 저장소를 사용하면서 대체 미러도 유지합니다. 예상한 미러 목록 파일이 없으면 러너 설정 변경을 확인할 수 있도록 준비 단계가 실패합니다.

통합 작업은 API 부트스트랩이 성공하고 Compose 시작을 시도한 경우에만 실패 시 Docker 로그를 수집하고 스택을 종료합니다. 일부 서비스만 시작된 실패도 정리하며, 그 이전 실패에서는 환경 파일이 없는 상태로 Compose를 실행하지 않습니다. Playwright 통합 보고서는 테스트 단계가 실패했을 때만 업로드합니다.

CI는 일시적인 CDN·다운로드 장애에 대비해 Playwright 설치를 30초 간격으로 최대 세 번 시도합니다. TLS 인증서 검증은 유지하며 모든 시도가 실패하면 작업도 실패합니다.

### Actions 캐시 용량

GitHub Free는 아티팩트와 별도로 **저장소당 Actions 캐시 10GiB**를 제공합니다. 무료 제공량 내에서 사용하려면 저장소의 **Settings → Actions → General → Cache size eviction limit**을 **10 GB**로 유지합니다. 더 높은 한도를 설정하면 요금이 발생할 수 있습니다. GitHub는 기본적으로 7일간 사용하지 않은 캐시를 만료시키고, 저장소 한도에 도달하면 가장 오래 접근하지 않은 캐시부터 삭제합니다. 워크플로는 저장소의 용량·과금 설정을 변경하지 않습니다. [GitHub 캐시 한도](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching#usage-limits-and-eviction-policy)를 참고하세요.

CI는 다음 정책으로 캐시 증가를 제한합니다.

- 기본 브랜치에서 성공한 `verify` 작업만 캐시를 저장합니다. PR·다른 브랜치·통합 작업은 복원만 하므로 추가 항목을 만들지 않습니다.
- 두 작업이 npm의 `~/.npm/_cacache`를 공유하며 OS·아키텍처·Node 주 버전·lockfile을 키에 반영합니다. `npm ci --prefer-offline`은 실행할 때마다 고정된 의존성을 설치·검증합니다.
- `verify`는 `web/.next/cache`도 저장하며 lockfile과 빌드 입력을 키에 반영합니다. 소스가 바뀌면 동일 의존성의 이전 캐시를 재사용하고, 정확히 일치하는 캐시는 다시 업로드하지 않습니다. 통합 빌드는 공유 npm 다운로드 외에는 새로 수행합니다.
- 압축 전 디렉터리가 **512MiB**를 초과하면 해당 업로드를 건너뜁니다. 저장소 전체 한도는 이 항목별 검사와 별개로 GitHub의 10GiB 자동 삭제 설정이 담당합니다. 캐시 서비스 오류는 검증 작업을 실패시키지 않습니다.
- Playwright 브라우저·Docker 레이어·Python 환경·`node_modules`·정적 출력·환경 파일은 Actions 캐시에 추가하지 않습니다.

## GitHub 보안 자동화

클라이언트의 `.github/workflows/codeql.yml`은 `security-extended` 쿼리로 JavaScript/TypeScript와 GitHub Actions를 검사합니다. PR, `main` push, 매주 월요일 03:23(Asia/Seoul), 수동 실행 시 동작하며 앱 의존성 설치나 빌드는 실행하지 않습니다.

`.github/dependabot.yml`은 `/web`의 npm, GitHub Actions, 루트 Dockerfile 이미지를 매주 월요일 09:00(Asia/Seoul)에 확인합니다. npm·Actions의 minor/patch 버전 업데이트는 묶고 major 업데이트는 분리합니다. 보안 업데이트는 저장소 설정에서 별도로 제어합니다. 업데이트 PR은 검토·검증 후 병합합니다.

Dependabot은 `@types/node`·Docker `node`·GitHub Actions의 major 업데이트를 무시합니다. 런타임·러너 호환성을 검토해 수동 갱신하고 테스트 실행기 버전은 현재 lockfile에서 확인합니다.

`.github/workflows/dependency-review.yml`은 모든 PR에서 의존성 변경으로 추가되는 moderate 이상 알려진 취약점을 검사하고 발견 시 실패합니다. runtime·development·unknown 범위를 모두 포함합니다. 기존 라이선스 검사는 기본 CI에서 계속 수행합니다.

활성화하려면 설정 파일을 기본 브랜치에 병합합니다. **Settings → Advanced Security**(또는 **Code security**)에서 dependency graph, Dependabot alerts, Dependabot security updates를 활성화합니다. 커밋된 CodeQL 워크플로는 advanced setup으로 사용하며 기존 default setup이 있다면 비활성화해 중복·충돌을 피합니다. 첫 실행 성공 후 병합을 차단하려면 `main` ruleset의 필수 검사에 `Dependency Review`와 CodeQL 분석 검사를 추가합니다. CodeQL 분석 작업 성공이 취약점 부재를 뜻하지는 않습니다. 발견 심각도에 따른 병합 차단은 code scanning merge protection으로 설정합니다.

워크플로 파일만으로 저장소 설정이나 브랜치 보호가 활성화되지는 않습니다. 병합 후 실제 Actions 실행과 Security 경고를 확인합니다. 기능 전제와 검사 동작은 [Dependency Review 공식 안내](https://github.com/actions/dependency-review-action)를 참고합니다.

## 커밋 규칙과 자동 릴리스

기여 규칙은 Conventional Commit PR 제목과 squash 병합 메시지를 사용하도록 안내합니다. type·scope·호환성 설명과 클라이언트 독립 릴리스 절차는 [기여 안내](https://github.com/mksdr/Miroven/blob/main/CONTRIBUTING.md#한국어)와 [릴리스 안내](https://github.com/mksdr/Miroven/blob/main/.github/RELEASING.md#한국어)를 따릅니다.

Release Please는 저장소 전체 변경을 수집해 버전·lockfile·CHANGELOG 갱신 PR을 만들고, 검사를 통과한 릴리스 PR 병합 시 소스 GitHub Release를 발행하도록 구성합니다. 현재 버전 상태와 최초 비교 ref는 `.release-please-manifest.json`·`release-please-config.json`에서 확인하고 초기 이력·복구 절차는 저장소의 릴리스 안내를 따릅니다.

새 **Commit and release policy** 워크플로는 `.github/scripts/`의 Python 3.12 표준 라이브러리 도구로 제목·버전 일치를 검사합니다. GitHub App 변수·secret, squash 메시지, 필수 검사는 별도로 활성화해야 하며 커밋 파일만으로 설정되지 않습니다. App에 필수 검사 우회를 허용하지 않습니다. 초기에는 관리자가 릴리스 PR을 병합합니다. 운영 배포·환경별 ZIP·npm 배포는 추가하지 않으며 정확한 태그를 의도한 공개 URL로 빌드합니다. 초기 검토·검증·복구는 릴리스 안내를 참고하세요.

## 진단 재현 검증

합성 기록·사진 파일명·계정·오류 데이터를 사용합니다. `diagnostic-activity.test.ts`, `diagnostics-collection.test.ts`, 기존 금고 진단 테스트와 HTTP 클라이언트 테스트는 이력 한도·순서·시간, 안전한 분류, 부분 수집, 세대 경계를 검증합니다. `diagnostics-session.test.ts`는 최초 세션 조회와 같은 계정의 재조회 시 이력 보존, 네트워크 실패 시 인증 미확정, 명시적 인증 작업이나 발견한 인증 주체 변경 시 초기화, 로그인 이후 도착한 오래된 응답을 검증합니다.

`diagnostics.spec.ts`는 Chromium·Firefox·iPhone 모방 WebKit에서 오프라인 JSON 내보내기, 저장·사진 실패, 새로고침/잠금 시 삭제와 수집 중 취소를 확인합니다. 기존 지연 로딩·생산 빌드 오프라인 검사도 통과해야 합니다. `npm run verify:fast`와 최종 `npm run verify:full`을 실행하며 API 계측에는 전용 개발 스택의 통합 검사도 필요합니다.

API 진단 모의 시나리오 2개(최초 세션 조회 시 시작 이력 보존, API 실패의 안전한 분류)는 `NEXT_PUBLIC_MIROVEN_API_URL=/api/v1`로 빌드한 뒤 `web/`에서 다음 명령으로 함께 실행합니다.

```sh
MIROVEN_DIAGNOSTICS_API_UI_TEST=1 npx playwright test tests/e2e/diagnostics.spec.ts --project=chromium -g "configured API diagnostics"
```

두 시나리오는 합성 API 응답만 가로채며 실제 통합 검사를 대체하지 않습니다. 플래그 미설정 시 또는 Firefox/WebKit에서는 둘 다 명시적으로 건너뜁니다. 로컬 전용 빌드를 보존할 때는 격리된 소스·빌드 복사본을 사용합니다. 통과·실패·건너뜀·환경 제한과 양쪽 소스 커밋을 분리해 기록합니다. 스키마·재현 절차는 [진단](Client-Diagnostics.ko)을 참고하세요.
