# 사진 변환과 검증

[English](Image-Processing) · **한국어**

코덱 패키지의 실제 버전은 `web/package-lock.json`, 의존성 선언은 `web/package.json`에서 확인합니다.

[문서 허브](Home.ko)

JPEG·PNG·WebP·HEIC·HEIF 원본을 기기에서 WebP로 변환합니다. 사진을 외부 변환 서버에 업로드하지 않습니다. 2 MiB 초과 원본도 처리하며, **최종 WebP가 `2,000,000` bytes 이하일 때만 첨부**합니다.

## 변환 규칙

- 글당 최대 4장을 선택하거나 나누어 추가할 수 있습니다. 남은 장수보다 많이 선택하면 그 선택을 거부하며 기존 첨부는 유지합니다.
- 여러 원본은 순차 변환합니다. 한 파일의 변환 실패는 파일명과 함께 안내하고, 성공한 사진과 기존 사진은 유지합니다.
- 작성·수정 화면에서 사진을 개별 제거·교체할 수 있습니다. 기존 사진을 불러오는 중이거나 실패한 상태에서는 저장을 막습니다. 수정 취소는 저장된 사진을 변경하지 않습니다.
- 2장은 좌우, 3장은 왼쪽 큰 사진과 오른쪽 2장, 4장은 2×2로 표시합니다. 확대 화면은 원본 전체와 이전·다음 이동, 방향키·Esc를 지원합니다.
- 확대 화면은 그려지기 전에 키보드 처리를 준비하고 닫기 버튼에 포커스를 둡니다. 열고 닫을 때 포커스를 이동해도 타임라인을 스크롤하지 않습니다.
- 사진 순서는 선택 순서이며 교체는 해당 위치를 유지합니다. 임시 저장은 기존처럼 텍스트만 복원하며 첨부 사진은 저장 전 이탈 경고 대상입니다.

- 원본 상한: **50 MiB**, **50,000,000 화소**, 한 변 **32,768px** 이하입니다. 입력 상한과 최종 출력 상한은 별개입니다.
- 긴 변을 최대 1,000px로 맞추고 비율을 유지합니다. 작은 사진은 확대하지 않습니다. 저사양 모드는 800px부터 시작합니다.
- 같은 해상도에서 품질 `0.82 → 0.70 → 0.55 → 0.40`을 시도합니다. 모두 용량을 넘으면 긴 변 `1,000 → 800 → 600 → 400px` 순서로 낮추고 품질 단계를 다시 시도합니다.
- 최저 단계에서도 용량을 넘으면 첨부를 거부합니다. 빈 결과는 거부하며, WebP 대신 반환된 PNG를 WebP로 저장하지 않습니다.
- Canvas로 픽셀을 다시 인코딩하며 원본 EXIF/GPS·XMP를 출력에 복사하지 않습니다. 사용한 bitmap과 canvas는 성공·실패 모두 정리합니다.
- 변환 중 중복 선택·저장을 막습니다. 수정 취소·수정 대상 변경·잠금 이후에 도착한 이전 변환 결과는 첨부하지 않습니다.

## Safari 등 WebP 저장 미지원 환경

- WebP 표시 지원과 Canvas의 WebP 인코딩 지원은 다릅니다. 브라우저 이름·버전 대신 실제 `toBlob` 결과의 MIME으로 판단합니다.
- Canvas가 PNG처럼 WebP가 아닌 MIME 타입을 반환하면 `@jsquash/webp`를 불러옵니다. 별도 Worker는 축소한 픽셀을 WebAssembly로 인코딩합니다. 사진을 외부로 전송하지 않습니다. Worker는 메시지에 출처가 있고 해당 출처가 자신의 출처와 다르면 처리하지 않습니다.
- 동일한 품질·해상도·최종 byte 제한을 적용하고, RIFF/WebP 시그니처를 확인합니다. 변환이 끝나거나 실패하면 Worker를 종료해 인코더 메모리를 해제합니다.
- CSP의 `script-src`에 WebAssembly 실행만 허용하는 `'wasm-unsafe-eval'`이 필요합니다. JavaScript `'unsafe-eval'`과 `'unsafe-inline'`은 허용하지 않습니다. 정적 빌드의 `out/_headers`가 실제 호스팅에서도 적용되어야 합니다.
- 첫 사용과 오프라인 재시작 시에는 인코더 코드·WASM 파일을 내려받을 연결이 필요할 수 있습니다. 로딩·실행 실패 시 재시도 안내를 표시합니다.
- Windows의 Playwright WebKit 검사와 iPhone 실기기 검증은 별개입니다. 보고된 iPhone 환경에서의 최종 확인은 배포 후 수행해야 합니다.

## 캐시된 Worker 전달

캐시된 Worker 스크립트는 Safari의 Turbopack `#params` 초기화 정보 등 요청 URL fragment를 보존합니다. Service Worker가 본문·상태·CSP/MIME 헤더를 유지하고 원래 응답 URL이 없는 새 응답으로 제공하기 때문입니다. `npm run build` 후 `npm run test:offline`으로 Chromium·iPhone 모의 WebKit에서 활성화·새로고침 후 캐시된 Worker의 실제 WebP WASM 변환을 검증합니다. 온라인 회귀 검사이며 별도 WASM·미디어는 실행 자산 사전 캐시에서 제외하므로 오프라인 WASM 가용성까지 입증하지 않습니다. [PWA·업데이트](PWA-and-Updates.ko)를 참고하세요.

## HEIC·HEIF 처리

- MIME, `.heic`·`.heif` 확장자 또는 `ftyp` 브랜드로 감지합니다. 확장자는 대소문자를 구분하지 않습니다.
- 먼저 브라우저의 기본 디코더를 시도합니다. 읽지 못하면 로컬 vendor의 heic-to CSP 빌드를 지연 로딩해 기기 내 Worker에서 변환합니다. 일반 JPEG·PNG·WebP 입력에는 이 디코더를 불러오지 않습니다.
- fallback은 라이브러리가 반환하는 첫 이미지를 사용합니다. 다중 이미지 컨테이너 전체, 동영상·Live Photo 재생, 모든 HEIF 코덱 지원을 의미하지 않습니다. 지원하지 않는 인코딩이나 손상된 파일은 오류로 안내합니다.
- `public/_headers`의 `worker-src 'self' blob:`가 필요합니다. `unsafe-eval`을 추가하지 않았습니다. 실제 호스팅이 이 헤더를 적용하는지는 배포 시 확인합니다.
- 첫 fallback 사용에는 디코더 파일을 내려받을 수 있어야 합니다. 오프라인 재시작 후 디코더 가용성과 실기기 지원 범위는 별도 검증 대상입니다.

고정된 libheif·libde265 C/C++ 아카이브와 공개 패치에서 vendor 모듈을 생성합니다. 앱 빌드는 이 입력과 재빌드 레시피를 `/notice`에 연결한 `out/source/`에 동봉합니다. 네이티브 재빌드와 수정 라이브러리 시험은 별도 수동 검사이며 [개발 안내](Client-Development.ko#heic-네이티브-검증)를 따릅니다. [자체 호스팅](Self-Hosting.ko#대응-소스-제공)에 따라 배포 JavaScript와 대응 소스를 함께 보존합니다.

## 메모리 제한의 범위

HEIF는 디코딩 전에 최대 2 MiB의 `meta` 박스 안 `ispe` 크기를 검사합니다. 비정상 크기·누락·잘린 메타데이터를 거부하며, 최상위 박스는 최대 256개만 탐색합니다. 모든 형식에서 디코딩된 크기도 검사합니다.

이 제한은 입력·해상도·반복 횟수를 제한하는 방어입니다. **브라우저나 디코더의 최대 메모리 사용량 보장은 아닙니다.** JPEG·PNG·WebP는 기본 디코더가 전체 픽셀을 할당한 뒤 크기를 검사할 수 있습니다. 48MP 사진, HDR·회전·다중 이미지 변형, 장시간 반복 처리와 메모리 부족 복구는 iOS·Android 실기기에서 추가 확인해야 합니다.

## 재현 가능한 검사

`web/`에서 `npm run build`, `npm run test:unit`, `npm run test:browser`를 실행합니다. 이미지 브라우저 테스트는 정적 빌드와 실제 CSP를 사용합니다.

- 단위 테스트: 입력·출력 경계, 품질→해상도 순서, 세로 사진·저사양 모드, 실패 시 메모리 정리, HEIF 감지·fallback·메타데이터 거부.
- Chromium·Firefox·WebKit: 2 MiB 초과 PNG 저장·reload, Canvas PNG 반환 강제 후 실제 WASM 인코딩, 공개 HEIC 샘플, 유효한 `free` 박스로 2 MiB를 넘긴 HEIF, 손상 파일, 처리 중 중복 동작과 수정 취소. 테스트 브라우저 설치: `npx playwright install --with-deps chromium firefox webkit`.
- 결과의 MIME뿐 아니라 RIFF/WebP 시그니처·실제 byte 수·크기·EXIF/XMP 부재를 확인합니다. HEIF 변환 테스트는 업로드 요청과 CSP 위반이 없는지도 검사합니다.

디코더 출처와 라이선스: [heic-to](https://github.com/hoppergee/heic-to) (`LGPL-3.0`, 내부 libheif 포함). 테스트 샘플의 출처와 해시는 [fixture 안내](https://github.com/mksdr/Miroven/blob/HEAD/web/tests/fixtures/README.md)에 있습니다.

WebP 인코더: [jSquash](https://github.com/jamsinclair/jSquash) (`@jsquash/webp`, Apache-2.0, 내부 libwebp 포함).
