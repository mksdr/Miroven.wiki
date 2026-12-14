# 클라이언트 성능 측정

[English](Client-Performance) · **한국어**

이 성능 검사는 프로덕션 정적 빌드에서 첫 실행과 입력 성능을 측정합니다. 제품에 측정 전용 경로를 추가하지 않습니다. `verify:full`, API 통합 검사, [오프라인·업데이트 기능 검사](PWA-and-Updates.ko)와 별도로 실행하세요.

## 실행

API를 연결하지 않은 빌드와 임시 브라우저 환경을 사용하세요. 빌드할 때 `NEXT_PUBLIC_MIROVEN_API_URL`을 설정하지 않거나 비워 두세요. 운영 API, 외부 배포 주소, 기존 브라우저 프로필은 측정에 사용하지 않습니다. 잠금 파일에 지정된 의존성, Playwright Chromium, OpenSSL을 준비하고 3101·3102 포트를 비운 뒤 `web/`에서 실행하세요.

```sh
npm ci
npx playwright install chromium
npm run perf
# 소스와 일치하는 새 로컬 전용 빌드를 재사용할 때:
npm run perf:built
```

`perf`는 일반 빌드 후 `perf:built`를 실행합니다. `perf:built`는 `playwright.performance.config.ts`와 `tests/performance/report.mjs`를 차례로 실행합니다. 도구가 동작하는지만 확인할 때 표본 수를 줄일 수 있지만 공개 성능 기준으로 사용하지 않습니다.

```powershell
$env:MIROVEN_PERF_RUNS='1'
npm run perf:built
Remove-Item Env:MIROVEN_PERF_RUNS
```

시나리오별로 기본 10회 측정하고 별도로 진단을 한 번 실행합니다. 워커는 하나이며 실패하더라도 재시도하지 않습니다. `tests/performance/server.mjs`가 3102 포트의 비압축 정적 테스트 서버를 `https://127.0.0.2:3101`에 연결합니다. 하루짜리 인증서를 Git에서 제외하는 `.local/performance-tls/`에 만들고, 인증서 예외는 임시 테스트 브라우저에만 적용합니다. 이 주소에서는 앱이 Service Worker를 등록하므로 프로덕션과 같은 등록 경로를 측정할 수 있습니다.

## 방법과 지표

같은 호스트의 부하를 안정적으로 유지하고 비교 버전을 순차 실행합니다. 다른 빌드·브라우저 검사를 동시에 돌리지 않습니다. 조건은 Pixel 5 모의, 한국어, Chromium, CPU 4배 감속, 다운로드 1.6Mbps·업로드 0.75Mbps·지연 150ms입니다. 실험실 비교이며 실제 모바일 기기나 운영 호스팅 성능을 뜻하지 않습니다.

| 시나리오 | 준비 |
| --- | --- |
| `first-visit` | 저장소가 비어 있는 최초 방문 |
| `return-100` | 암호화 기록 100개와 암호화 초안이 있는 재방문 |
| `return-1000-photos` | 암호화 기록 1,000개·작은 PNG 50개·암호화 초안이 있는 재방문 |

표본마다 새 컨텍스트를 사용합니다. 재방문은 앱을 열고 Service Worker 설치를 완료한 뒤 다른 페이지로 이동해 앱 효과를 멈추고 제품의 v3 암호화 함수로 합성 데이터를 준비합니다. 준비는 탐색 측정 시간에서 제외합니다. HTTP/SW 캐시·IndexedDB는 유지하되 메모리 평문 캐시가 없는 새 문서에서 탐색합니다. 기록당 본문은 약 900자이며 1×1 PNG는 사진의 존재만 모의하므로 실제 사진 메모리·디코딩 비용을 대표하지 않습니다.

- **작성 가능 시간:** 탐색 시작부터 활성 작성창을 확인한 첫 animation frame까지입니다. 입력 후 저장 버튼 활성화도 확인합니다. 사용자가 입력하는 시간과 이후 디스크 쓰기는 포함하지 않습니다. 초안 복원은 별도로 측정하고 재방문 입력은 복원을 기다립니다.
- **입력 지연:** 신뢰된 문자 keydown 시각부터 textarea input 이후 두 번의 `requestAnimationFrame`까지입니다. paint 기회와 스케줄링 오버헤드를 포함하며 현장 INP나 픽셀 단위 표시 측정이 아닙니다. 35ms 간격의 두 입력 구간 사이에 510ms를 두어 500ms 자동 저장 debounce 경계를 지납니다. 모든 키가 디스크 쓰기와 겹쳤다는 의미는 아닙니다.
- **긴 작업과 크기:** 입력이 마무리될 때까지 long task와 JS/CSS resource timing을 수집합니다. 압축하지 않으므로 gzip/Brotli 운영 전송량을 뜻하지 않습니다. `npm run check:bundle`은 초기 HTML에 연결된 비압축 JS/CSS를 별도로 측정합니다. Service Worker 사전 캐시는 초기 자산 외 지연 자산도 가져올 수 있습니다.
- **진단 실행:** 열한 번째 실행의 Chromium CPU 프로파일은 통계에서 제외합니다. 재방문에서는 오프라인 새로고침·기록 표시·초안 복원도 시간 표본과 별도로 확인합니다.
- **집계:** p50/p95는 nearest rank이며 입력 표본은 여러 실행의 키 표본을 합칩니다. 탐색 표본 10개의 p95는 사실상 최댓값입니다. 원시 값을 보관하고 작은 차이는 반복 측정한 뒤 해석합니다.

## 결과와 실패 보고

Git에서 제외된 `test-results/performance/`에 시나리오별 `measurements.json`, 별도 `cpu-profile.json`, 전체 `summary.json`을 저장합니다. 프로파일은 Chrome DevTools로 엽니다. 측정 파일에는 시간·자산 경로·소스/환경 메타데이터를 넣고 금고 키·일기 본문은 넣지 않습니다. trace·스크린샷·비디오는 끄지만 실패 메시지에는 합성 본문이 나타날 수 있습니다.

비교를 공개할 때 전체 커밋 SHA·미커밋 변경·lockfile 해시·Node/브라우저 버전·공개 빌드 설정·호스트 제약·실패/생략 검사를 기록합니다. 다른 소스와 오래된 `out/`을 비교하지 않습니다. 보고 도구는 세 시나리오가 모두 완료되어야 하며, 별도 오프라인 검사가 실패하면 측정이 끝났어도 summary를 저장하고 0이 아닌 종료 코드를 반환합니다. 시간 측정 테스트 개수만 성공했다고 전체 통과로 보지 않습니다. 도구에 임의의 성능 회귀 기준은 없으며 합격 판정에 쓰기 전에 기준선과 목표를 정해야 합니다.

## PR #28의 과거 측정

아래는 [PR #28](https://github.com/mksdr/Miroven/pull/28)에서 계정 코드를 분리한 뒤 보고한 수치입니다. 후속 Network First·전체 실행 자산 사전 캐시·Worker/업데이트 보완 **이전** 결과이며 최종 병합 코드의 측정이나 이번 Wiki 작업에서 새로 실행한 결과가 아닙니다.

| 지표 | 원본 | 계정 코드 분리 |
| --- | ---: | ---: |
| 초기 JS/CSS | 686.1KiB | 675.0KiB |
| 첫 방문 작성 가능 p50 | 4,564.7ms | 4,480.7ms |
| 기록 100개 재방문 p50 | 787.2ms | 746.3ms |
| 기록 1,000개 재방문 p50 | 953.6ms | 898.7ms |

PR은 버전·시나리오별 10회 순차 측정에서 첫 방문 p50 1.84%, 재방문 p50 5.20~5.76% 개선과 입력 p95 최대 33.8ms를 보고합니다. 기록 1,000개 p95는 1.83% 증가했으며 당시 비교의 10% 회귀 제한 이내입니다. 20% 개선은 필수 기준이 아니었습니다. 두 버전 모두 별도 오프라인 새로고침 2건이 실패해 보고 명령은 측정값을 보관한 뒤 종료 코드 1을 반환했습니다. 후속 기능 회귀는 별도로 검증했지만 최종 코드의 전체 성능 보고 명령은 재실행하지 않았습니다. 현재 PWA 동작의 성능 수치로 사용하려면 다시 측정해야 합니다.

소스: [`playwright.performance.config.ts`](https://github.com/mksdr/Miroven/blob/main/web/playwright.performance.config.ts), [`tests/performance`](https://github.com/mksdr/Miroven/tree/main/web/tests/performance), [`check-bundle-budget.mjs`](https://github.com/mksdr/Miroven/blob/main/web/scripts/check-bundle-budget.mjs).
