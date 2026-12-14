# PWA·오프라인 사용·업데이트

[English](PWA-and-Updates) · **한국어**

프로덕션 정적 빌드에서는 Service Worker가 공개 HTML, 스크립트, 스타일 등 앱을 여는 데 필요한 파일을 캐시합니다. 이 파일 묶음을 앱 셸이라고 합니다. 기록은 별도의 암호화 금고에 저장합니다. 로그인, 금고 해제, 동기화는 각각 별도 과정입니다. [아키텍처](Architecture.ko), [자체 호스팅](Self-Hosting.ko), [백업과 복구](Backup-and-Restore.ko)를 참고하세요.

## 설치와 캐시 경계

`web/`에서 `npm run build`를 실행하세요. Next.js와 CSP 처리가 끝나면 `scripts/finalize-sw.mjs`가 `out/sw.js`에 버전과 빌드 해시로 만든 캐시 이름 및 정렬한 `BUILD_ASSETS` 목록을 기록합니다. 목록에는 `/_next/static/`에서 출력한 모든 JS·CSS가 들어갑니다. 계정 화면, 백업, 진단, Worker가 뒤늦게 불러오는 파일도 포함합니다. `npm run check:sw`는 캐시 이름과 사전 캐시 목록을 정적 빌드 결과와 대조합니다.

설치할 때 한 번의 `cache.addAll`로 `/`, `/manifest.webmanifest`, `/theme-init.js`와 실행 파일 전체를 저장합니다. 파일 이름에 해시가 없는 셸에는 `cache: "reload"`, 콘텐츠에 따라 이름이 정해지는 파일에는 `cache: "force-cache"`를 사용합니다. 모두 인증 정보를 제외하고 요청합니다. 필수 파일 하나라도 받지 못하면 설치가 실패합니다. 전체 캐시가 완성된 뒤에만 `skipWaiting()`을 실행합니다. 오프라인 기능은 설치가 완료되고 Service Worker가 현재 페이지를 제어한 뒤 사용할 수 있습니다.

| 요청 | 처리 |
| --- | --- |
| 같은 origin의 `/` GET 탐색 | HTTP 캐시를 재검증하는 Network First(`cache: "no-cache"`). 네트워크 실패·성공이 아닌 HTTP 상태면 설치된 빌드의 `/`로 대체 |
| `/manifest.webmanifest`, `/theme-init.js` | 같은 Network First와 설치된 빌드 대체 |
| 같은 origin의 `/_next/static/` JS/CSS | 현재 앱 캐시→보존한 앱 캐시→네트워크. 캐시에 없던 응답은 추가 저장하지 않음 |
| 쿼리·다른 응답 표현 헤더를 포함한 `/` 비탐색 GET | 브라우저·네트워크에 맡기며 캐시된 셸 HTML로 대체하지 않음 |
| API·세션·블롭·다른 origin·GET 이외 요청·나머지 경로/자산 | 브라우저·네트워크에 맡기며 Service Worker에 캐시하지 않음 |

온라인 HTML은 설치된 빌드의 캐시 HTML을 덮어쓰지 않습니다. 새 온라인 화면이 열리더라도 새 설치가 성공하기 전까지는 이전의 완전한 빌드를 오프라인 대체로 유지합니다. 이는 호스팅에서 완전한 산출물을 일관되게 제공한다는 전제가 필요합니다.

실행 자산 목록은 소스맵·미디어·별도 WASM 파일을 제외합니다. 모든 자산과 경로를 오프라인으로 제공하는 캐시가 아닙니다. `/` 탐색은 가능해도 비탐색 fetch는 오프라인에서 실패할 수 있습니다. 앱은 `localhost`·`127.0.0.1`에서 Service Worker를 등록하지 않으므로 테스트는 별도 루프백 origin으로 프로덕션 등록 동작을 검증합니다.

## 기존 탭과 캐시 정리

새 Service Worker가 활성화되어도 열린 탭을 강제로 새로고침하지 않습니다. 기존 문서의 작성창과 초안은 그대로 두고, 그 문서가 필요로 하는 이전 빌드 파일은 보존된 앱 캐시에서 제공합니다. 조회하고 정리하는 대상은 `miroven-shell-` 또는 이전 접두사인 `private-journal-shell-`로 시작하는 캐시입니다.

워커는 활성화 시점의 이전 앱 캐시 이름을 기록합니다. 이를 사용할 창이 없을 때 정리합니다. 활성화 당시 창이 없거나, 온라인 `/` 탐색 성공 후 탐색 중이거나 교체되는 클라이언트 외에 다른 창이 없어야 합니다. 모든 창이 최신 빌드여도 여러 창이 열려 있으면 정리가 지연될 수 있습니다. 실패·오프라인 탐색은 이 정리를 실행하지 않습니다. 기록 시점 이후 새 워커가 설치 중인 캐시는 보존합니다. 워커 프로세스 재시작으로 메모리 목록이 사라지면 다음 활성화까지 정리가 미뤄질 수 있습니다.

이 동작은 PIN 키 수명을 바꾸지 않습니다. 제어 중인 기존 문서는 여전히 이전 JavaScript를 실행합니다. 보안 업데이트에서 이전 탭의 종료·새로고침이 필요한 경우 [보안 경계](Security-Model.ko)를 따릅니다.

## 사진 Worker 캐시

캐시된 `worker`·`sharedworker` 스크립트 요청은 본문·상태·헤더를 유지하되 원래 응답 URL이 없는 새 `Response`로 제공합니다. Safari에서 사용하는 Turbopack의 `#params` 초기화 정보 등 요청 URL의 fragment를 보존하기 위한 처리입니다. CSP·MIME 헤더는 유지하며 일반 JS/CSS는 기존 캐시 응답을 그대로 사용합니다. [사진 처리](Image-Processing.ko)를 참고하세요.

## 검증

의존성·OpenSSL·Playwright Chromium/WebKit을 준비하고 `web/`에서 실행합니다. HTTPS 테스트 서버용 3101/3102 포트를 비워 둡니다.

```sh
npx playwright install chromium webkit
npm run build
npm run test:offline
npm run test:updates
```

`test:offline`은 `playwright.offline.config.ts`로 새 서버와 기존 `out/`을 사용합니다. 앱 시나리오는 `https://127.0.0.2:3101`, `tests/offline/updates.spec.ts`는 별도 루프백 포트에서 실제 Service Worker 소스와 작은 합성 A/B 셸을 제공합니다. Chromium에서 최초·재방문 오프라인 작성, 기록·초안 보존, 열지 않은 계정 화면, 백업 가져오기·내보내기, 진단, 실행 자산 사전 캐시, 온라인 캐시 재사용, B 설치 미완료 시 A 복귀, B 활성화, 기존 탭 지연 import와 캐시 정리를 검증합니다. 사진 Worker 검사는 iPhone 모의 WebKit에서도 실행하며, Service Worker 활성화·새로고침 후 Canvas 대체 경로를 강제해 실제 WebP WASM 변환을 확인합니다. 이 검사는 온라인이며 오프라인 WASM 가용성이나 실기기 호환성을 입증하지 않습니다.

`test:updates`는 `playwright.updates.config.ts`와 `tests/updates/build-fixtures.mjs`를 사용합니다. 격리한 소스 복사본을 일반 Next.js 빌드·CSP/SW 후처리로 두 번 컴파일합니다. 테스트 복사본의 계정 지연 컴포넌트에만 A/B 속성을 넣고 청크 URL·빌드 캐시가 달라지는지 확인합니다. 테스트 빌드는 로컬 전용이며 설치된 의존성을 공유하고 `.env`를 복사하지 않습니다. 원본 소스·`.next/`·`out/`은 유지하며 산출물은 Git에서 제외된 `web/.local/update-builds/`에 보관합니다. ESLint도 `.local/` 산출물을 제외합니다.

Chromium 검사는 같은 임시 HTTPS 주소에서 A→B로 전환하고 controllerchange와 `activated` 상태를 모두 기다립니다. 이후 서버는 B만 제공하므로 A 계정 청크의 온라인 요청은 404입니다. HTTP 캐시를 비우고 오프라인으로 전환한 뒤 아직 열지 않은 A 계정 화면을 열어 실제 A 청크가 Service Worker에서 왔는지 확인하고 암호화 백업을 내보냅니다. 원래 문서 표식·초안, 완전한 B 사전 캐시, B 오프라인 새로고침 후 계정 화면도 확인합니다. 단위 검사는 요청 경계·매니페스트 무결성·설치 실패·이전 캐시·정리 경합·Worker 응답 URL을 별도로 검증합니다.

두 기능 검사 모두 `npm run verify:full`과 해당 CI 작업에 포함됩니다. 현재 앱의 통제된 컴파일과 합성 셸 전환 검사이며 과거 릴리스 간 호환성이나 CDN 혼합 배포 검사까지 포함하지 않습니다. 성능 측정은 별도이며 [클라이언트 성능](Client-Performance.ko)을 따릅니다. 테스트 HTTPS 예외는 임시 테스트 브라우저에만 적용하며 운영 TLS 정책을 바꾸지 않습니다.

소스: [`public/sw.js`](https://github.com/mksdr/Miroven/blob/main/web/public/sw.js), [`finalize-sw.mjs`](https://github.com/mksdr/Miroven/blob/main/web/scripts/finalize-sw.mjs), [`tests/offline`](https://github.com/mksdr/Miroven/tree/main/web/tests/offline), [`tests/updates`](https://github.com/mksdr/Miroven/tree/main/web/tests/updates).
