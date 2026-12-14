# 내부 라이선스 검증

[English](Dependency-Licenses) · **한국어**

`web/`에서 `npm run check:licenses`를 실행합니다. CI의 `verify:full`에서도 실행하며,
GitHub Actions 경고와 `license-verification` 아티팩트에 결과가 남습니다.
실행 시 외부 네트워크를 사용하지 않습니다. `/notice`에 검증 경고를 노출하지 않습니다.

## 결과 읽기

- `pass`: 등록된 AGPL-3.0-only 호환 규칙 또는 버전별 수동 검토에 해당합니다.
- `incompatible`: AGPLv3 코드에 결합하는 경우 비호환으로 등록된 라이선스입니다.
- `review`: 정보 누락, 조건부 라이선스, 예외 조항, 검토 버전 변경, 플랫폼별 원문 미확인 등의 검토가 필요합니다.

경고는 빌드·CI를 차단하지 않으며 종료 코드 0을 반환합니다. 검사 자체의 실패(필수 패키지 누락,
설치 버전 불일치, 잠금 파일 불일치, 잘못된 검토 설정, 읽기·보고서 기록 오류)는 실패로 처리합니다.
`license-reports/report.json`의 `completed`를 확인해야 합니다. 브라우저 테스트가 정리하는
`test-results/`와 별도로 보관합니다. 이전 보고서를 정상 결과로
오인하지 않도록 검사 실패 시 `completed: false`로 덮어씁니다.

보고서에는 패키지명, 버전, 설치 경로, 대표 의존 경로, 설치 여부, 범위, 원문 파일 경로,
선택한 라이선스 분기, 판단 이유, 조치 및 근거 링크가 포함됩니다.
의존 경로는 여러 경로 중 하나이며 모든 유입 경로를 나열하지 않습니다.

## 범위와 판단

기준은 `web/package.json`의 `AGPL-3.0-only`입니다. 기준 라이선스가 바뀌면 규칙을 먼저
갱신해야 합니다. `package-lock.json`의 모든 패키지를 검사하며, 설치본의 버전·라이선스를 대조합니다.
설치되지 않은 선택적 의존성도 잠금 파일의 라이선스로 검사합니다. 패키지명·설치 경로·버전·
라이선스·배포 URL·무결성 값이 `web/scripts/optional-license-evidence.json`과 모두 일치하면
보관한 원문 또는 명시적으로 검토한 upstream 라이선스 선언을 사용할 수 있습니다.
일치하는 근거가 없으면 원문 미확인 경고를 유지하며,
참조한 원문은 SHA-256을 검증하고 파일 누락·손상은 검사 실패로 처리합니다.
개발 전용 여부는 잠금 파일의 `dev` 분류를 사용합니다. 개발 도구의 비호환 규칙은
실제 배포 코드 포함 여부를 확인하도록 `review`로 낮춥니다. `runtime`은 배포 포함 가능성을
보수적으로 분류한 것이며 실제 번들 분석 결과가 아닙니다.

근거를 갱신하려면 `web/`에서 `node scripts/archive-optional-licenses.mjs`를 실행한 뒤 변경 내용을 검토하세요. 이 명령은 네트워크와 시스템 `tar`를 사용합니다. 잠금 파일에 있는 SHA-512와 배포본 메타데이터를 확인하고, 다른 플랫폼의 바이너리를 설치하거나 패키지 스크립트를 실행하지 않고 고지 파일을 보관합니다. 조건이 맞는 기존 근거는 재사용합니다.

- SWC 기록에 `verifyShippedNotice`가 있으면 npm 아카이브에 동봉한 고지와 검토한 업스트림 커밋의 고지가 SHA-256으로 일치하는지 확인합니다.
- Rolldown과 UnRS는 아카이브에 원문을 동봉하지 않은 경우 별도로 검토한 업스트림 커밋을 사용합니다. Rolldown이 별도로 참조하는 타사 고지도 보존합니다.
- 설치한 sharp-libvips에 별도의 라이선스 파일이 없다면 `Licensing` 절이 있는 README를 근거로 수집할 수 있습니다.

이 근거는 라이선스 고지의 출처를 확인하는 데 사용합니다. 호환성 예외나 모든 네이티브 의존성에 대한 감사 결과를 뜻하지 않습니다. 출처는 `web/scripts/optional-license-sources/README.md`에서 확인하세요.

`@tybys/wasm-util@0.10.3`은 npm gitHead의 upstream `package.json`에 있는 MIT 선언을
근거로 pass 처리합니다. 배포본과 일치하고 관리자도 MIT임을 확인했습니다.
`license-declaration`으로 구분하고 선언의 패키지명·버전·라이선스를 검증하며 독립 라이선스
전문이나 임의 메타데이터의 자동 대체로 취급하지 않습니다. HEIC·런타임 review는 변경하지
않습니다. 공개 고지에는 계속 설치된 패키지만 포함합니다.

`OR`는 호환되는 분기를 우선 선택하고, `AND`는 모든 조건을 검사합니다. 괄호와 연산자
우선순위를 처리합니다. `WITH`, 알 수 없는 식별자와 잘못된 표현식은 검토 대상으로 남깁니다.
LGPL, MPL, GPL의 결합·재라이선스 조건과 CC-BY 등의 추가 의무는 개별 검토 대상입니다.
`pass`도 고지·소스 제공 등 라이선스 의무를 모두 충족했다는 인증은 아닙니다.

규칙은 `web/scripts/license-policy.mjs`에 있습니다. 주요 근거:

- [GNU 호환성 설명](https://www.gnu.org/licenses/license-compatibility.en.html)
- [GNU 라이선스별 설명](https://www.gnu.org/licenses/license-list.html)
- [Blue Oak GPL 호환성 설명](https://blueoakcouncil.org/license-faq)

## 내장 라이브러리

Next.js `dist/compiled`의 라이선스 파일을 각각 독립 항목으로 검사합니다. 같은 디렉터리의
`package.json`에 식별자가 없으면 원문을 자동 추정하지 않고 `review`로 처리합니다.
상위 Next.js 버전을 항목 버전에 포함하므로 업데이트 시 수동 검토를 다시 해야 합니다.
복수 라이선스가 합쳐진 원문은 메타데이터만으로 모든 조건을 확정할 수 없습니다.

HEIC/WebP 코덱은 `web/scripts/bundled-licenses.json`에 상위 패키지의 검토 버전과 함께
등록합니다. libheif·libde265의 소스 헤더도 확인하며, 상위 버전 또는 헤더가 달라지면 경고합니다.
알려진 내장 경로와 명시적 코덱 목록을 검사하므로, 새로운 패키지를 도입할 때 내장 코드·WASM·자산의
별도 라이선스가 있는지 확인해 목록을 확장해야 합니다. 모든 바이너리의 출처를 자동 탐지하지는 않습니다.

공개 고지는 같은 수집기를 사용합니다. 의존성 및 내장 코덱 변경 후 `npm run notices:generate`로
갱신합니다. 원문 파일을 배포하지 않는 패키지는 메타데이터를 검사하며 저작권 원문을 만들어내지 않습니다.

## HEIC 소스와 배포

앱은 고정된 heic-to 1.5.2·libheif 1.22.2·libde265 1.0.16 소스로 만든 Miroven CSP 모듈을 사용합니다. `web/vendor/heic/manifest.json`은 upstream 커밋·아카이브·레시피·출력 해시와 컴파일러 런타임 고지를 기록합니다. 자체 수정 빌드에서도 heic-to의 LGPLv3와 libheif·libde265의 LGPLv3-or-later를 유지합니다. 기존 고지 체계는 저작권과 전체 GPL·LGPL 원문을 보존하며 Emscripten·musl·LLVM·dlmalloc 런타임 고지도 포함합니다.

소스 아카이브는 실제 앱 입력, 라이브러리 소스·패치와 재빌드·교체 안내를 제공합니다. 네이티브 probe는 두 C/C++ 버전 함수를 수정하고 최종 브라우저 Worker에서 반환값을 읽은 뒤 실제 HEIC·HEIF를 디코딩합니다. 래퍼 재빌드만으로 네이티브 소스 재현을 입증하지는 않습니다. [네이티브 검증](Client-Development.ko#heic-네이티브-검증)과 소스에 동봉된 독립적인 레시피를 따릅니다.

세 라이브러리의 검토 상태는 `review`입니다. 재빌드·재결합은 LGPLv3 제4조(d)(0)에 관한 기술적 근거를 제공하지만 코덱을 Worker 문자열에 내장하므로 제4조(d)(1)의 공유 라이브러리 교체를 입증하지는 않습니다. 호환성, 컴파일러·런타임 및 앱 의존성을 포함한 소스 범위, 고지·배포 조건, 해당하는 설치 정보, 실제 호스팅의 접근·보존은 각각 검토해야 합니다. 범용 SDK·도구 소스는 전체 동봉 대신 식별·고정하여 안내합니다. 로컬 검사 성공이나 만료되는 CI 아티팩트만으로 운영 소스 제공 방식을 입증하지는 않습니다. [소스 제공](Self-Hosting.ko#대응-소스-제공)을 참고하세요.

## 수동 검토 기록

`web/scripts/license-reviews.json`에 버전별 검토를 기록합니다. 실제 원문과 사용 방식을 검토한 뒤
아래 형태로 기록합니다. 단순히 경고 수를 줄이기 위한 포괄적 예외는 추가하지 않습니다.

```json
{
  "name": "example",
  "location": "node_modules/example",
  "version": "1.0.0",
  "license": "LicenseRef-Custom",
  "status": "pass",
  "reason": "이 버전의 원문과 프로젝트에서의 사용 방식을 검토한 구체적 이유",
  "source": "https://example.org/tag/1.0.0/LICENSE",
  "reviewedBy": "검토자",
  "reviewedAt": "2026-10-18"
}
```

라이선스 식별자가 없는 항목은 `license`를 빈 문자열로 기록하고 원문 근거를 제시합니다.
패키지명과 설치 경로가 일치하는 기록만 적용하며 버전·라이선스가 바뀌면 다시 경고합니다.
메타데이터 충돌, 내장 코덱 버전 변경, 미설치 원문 미확인 경고는 수동 통과 기록으로 숨기지 않습니다.
패키지가 제거되면 해당 검토 기록도 정리합니다.

규칙을 바꾼 뒤 `npx vitest run tests/license-check.test.ts`, `npm run check:licenses`와
`npm run verify:fast`를 실행하고 실제 보고서를 확인합니다.
