# 아키텍처

[English](Architecture) · **한국어**


[문서 안내](Home.ko) · [개발 환경](Client-Development.ko) · [암호화 형식](Cryptographic-Format.ko)

## 웹과 서버의 경계

| 영역 | 책임 |
| --- | --- |
| Miroven 웹 | 기록 작성·검색·사진 변환, 암호화·복호화, IndexedDB, PIN, 백업·복구 |
| Miroven-Web | 소개·약관·개인정보 등 공개 안내 페이지 |
| Miroven API | 이메일 코드·세션, 금고 키 봉투, 암호문 push/pull, 파일 저장·정리, 사용량 제한 |
| PostgreSQL·파일 저장소 | 인증·동기화 메타데이터, 암호문과 암호화된 키 봉투 |

서버는 평문 본문·사진·복구 코드·PIN을 받지 않습니다. 이메일·접속·변경 시각·암호문 크기 등 메타데이터는 서버에서 확인할 수 있습니다.

| 클라이언트 기능 | Miroven-API 계약 | 구현 위치 |
| --- | --- | --- |
| 이메일 코드·현재 로그인·현재/전체 로그아웃 | `/auth/code/request`, `/auth/code/verify`, `/auth/session`, `/auth/logout`, `/auth/logout-all` | `remote/auth.ts`, `remote/client.ts` |
| 공개 가입 정책 | `/auth/policy` | `remote/auth.ts` |
| 금고 등록·복구용 키 봉투 | `/vault` | `remote/vault-repository.ts` |
| 작업 제출·변경 수신·최초/만료 복구 | `/sync/push`, `/sync/changes`, `/sync/snapshot` | `remote/journal-sync-transport.ts`, `journal-sync.ts` |
| 암호화 사진 업로드·다운로드 | `/blobs`, `/blobs/{blob_id}` | `remote/journal-sync-transport.ts` |
| 사용량·계정 삭제·상태 영수증 | `/account/usage`, `/account`, `/account/deletion` | `remote/account.ts`, `useVaultAuth.ts` |

위 경로는 `/api/v1` 기준이다. 브라우저에서 DB 테이블이나 저장소 버킷을 직접 호출하지 않는다. 기존 원격 서비스의 세션·계정·데이터를 자동 이전하지 않으며 이전 주소의 로컬 금고/암호화 백업은 보존한다.

## 클라이언트 코드

| 경로 | 역할 |
| --- | --- |
| web/app/components/ | 저널·검색·계정·잠금 화면 |
| web/app/hooks/ | 인증·동기화·백업·화면 상태 연결 |
| web/app/lib/remote/ | HTTP, 세션·CSRF, 계약 타입, 키 봉투·파일 전송 |
| web/app/lib/journal-sync.ts | 작업 전송, 변경 수신, 커서 만료 복구 |
| web/app/lib/vault/ | 암호화, IndexedDB, Outbox, 충돌·snapshot 조정 |
| web/public/sw.js | 공개 앱 셸과 정적 자원의 캐시 |
| deploy/nginx.conf | 정적 웹과 같은 origin API 프록시 |
| web/tests/ | 형식 호환·금고·동기화·브라우저 검증 |

## 코드 로딩 경계

저널 시작 시 홈 프로필 편집·복구 코드 생성은 즉시 사용할 수 있게 유지합니다. `DeferredAccountSettingsModal`은 계정 화면을 열 때 계정 UI·백업 구현·진단을 각각 불러옵니다. 가벼운 대화상자는 로딩 중에도 닫을 수 있습니다. 계정 UI import 실패는 초안을 보존하며 재시도 안내와 함께 해당 열기를 닫고, 백업·진단 실패는 해당 기능만 비활성화해 대화상자 안에서 다시 시도합니다. 잠금은 진행 중인 열기를 취소하므로 늦게 로딩이 끝나도 화면이 다시 열리지 않습니다.

`local-vault.ts`는 비동기 `createEncryptedBackup`·`importEncryptedBackup` 인터페이스를 유지하며 `vault/backup.ts`를 동적 import합니다. `vault/envelope.ts`는 가벼운 메타데이터 조회, `vault/operation-errors.ts`는 기존 facade·구형 import 경로에서 같은 오류 타입 식별을 제공합니다. 복구 코드 생성은 즉시 사용 가능하게 유지합니다. 코드 로딩 경계만 변경하며 API 계약·IndexedDB 식별자·AAD·암호화/복구·백업 형식은 유지하므로 마이그레이션은 필요하지 않습니다. [계정](Account-and-Sync.ko)·[백업](Backup-and-Restore.ko)·[성능 측정](Client-Performance.ko)을 참고하세요.

## 인증과 금고 해제

이메일 6자리 코드로 인증하면 API가 HttpOnly 세션 쿠키를 설정합니다. 변경 요청에는 Origin·CSRF 검사를 적용합니다. 로컬 통합 배포는 같은 origin을 사용합니다. 분리 배포 시 앱과 API를 같은 site의 HTTPS 서브도메인으로 구성하며 API의 정확한 앱 origin 허용, credential CORS, 클라이언트의 쿠키 전송을 적용합니다.

계정 로그인과 금고 복호화는 별개입니다. 새 기기는 로그인 후 서버의 암호화 키 봉투를 받고, 사용자가 복구 코드를 입력해야 금고를 열 수 있습니다. 로그인 계정이 바뀐 이전 탭의 요청은 계정 확인 헤더와 서버 세션 검사를 통해 거절합니다.

로컬 금고는 API 주소·사용자 ID에 바인딩합니다. 다른 계정으로 바꾸려면 먼저 백업하고 로그아웃한 뒤 명시적으로 로컬 금고를 초기화합니다.

## 저장과 동기화

1. 기록을 기기에서 암호화해 로컬 금고에 저장합니다.
2. 복구 가능한 금고에는 암호화된 동기화 작업을 Outbox에 함께 저장합니다.
3. 연결되면 사진 암호문과 작업을 전송합니다. 서버는 작업 ID로 중복을 처리하고 revision을 검사합니다.
4. 다른 기기의 변경을 받아 복호 검증하고 로컬 형식으로 다시 암호화합니다.
5. 로컬 반영이 완료된 후 커서를 저장합니다.

불투명 문자열 커서를 숫자로 계산하거나 비교하지 않습니다. 변경 충돌은 자동 덮어쓰기 대신 사용자에게 해결 선택을 제공합니다.

프로필은 예약 UUID의 단일 암호화 문서로 같은 저장·동기화·백업 경로를 사용한다. 저널과 검색에서 제외하고, 충돌 시 편집창에서 로컬 또는 원격 버전을 선택한다. 프로필 필드·이미지 제한·문서 계약은 [프로필](Profile-Document.ko)를 따른다.

## 최초 연결과 커서 만료

전체 snapshot 페이지는 IndexedDB의 `remote-stage`에서 준비합니다. 모든 페이지가 성공한 뒤 기록·Outbox·커서를 한 트랜잭션으로 조정합니다. 실패하면 기존 기록과 미전송 작업을 유지합니다.

서버에 없는 로컬 기록은 다시 게시할 수 있습니다. 서버 초기화 후 오래된 revision 작업은 최신 로컬 내용으로 합칠 수 있으며, 충돌 내용은 보존합니다. 상세 호환 규칙은 [암호화 형식](Cryptographic-Format.ko)과 [백업 가이드](Backup-and-Restore.ko)를 따릅니다.

## 캐시와 운영 범위

Service Worker는 세션·API·파일 응답을 캐시하지 않습니다. 쿼리나 다른 응답 표현을 요청하는 헤더가 있는 경우를 포함하여 `/`의 비탐색 GET 요청은 브라우저에 맡기며 캐시된 셸 HTML로 대체하지 않습니다. 첫 화면 탐색은 설치된 셸로 대체할 수 있어도 이러한 비탐색 요청은 오프라인에서 실패할 수 있습니다. 복호화 캐시는 메모리에서만 유지하고 잠금·로그아웃 시 비웁니다. 사진 변환과 복호화는 기기에서 수행합니다.

계정 화면은 서버 사용량과 현재/전체 세션 폐기를 지원합니다. 삭제는 `/account`에 새 이메일 코드와 CSRF·계정 검사를 거쳐 요청하고, 별도의 bearer 영수증으로 `/account/deletion`을 조회합니다. 접수 후 현재 탭 인증을 해제하고 해당 계정에 바인딩된 로컬 금고만 정리합니다. 영수증은 같은 API의 현재 탭에서 새로고침 후 복원하며 로그인·동기화 권한으로 사용하지 않습니다.

현재 통합 Compose는 개발 구성입니다. 운영 설치·백업 복구·삭제 원장·업그레이드는 Miroven-API의 [API 운영](API-Operations.ko)와 `compose.production.yaml`을 따릅니다. API 상세 계약과 DB 마이그레이션은 Miroven-API 문서가 기준이며 클라이언트 생성 타입은 `npm run api:generate`/`api:check`로 동기화합니다.

프로덕션 Service Worker는 지연 청크를 포함한 전체 JS/CSS를 precache한 후 활성화합니다. 첫 화면 탐색·해시 없는 셸 파일은 네트워크를 재검증하며 설치가 완료된 빌드를 오프라인 대체로 보존합니다. 제어권 전환 시 기존 문서를 새로고침하지 않고 안전하게 정리할 수 있을 때까지 이전 앱 캐시에서 지연 청크를 제공합니다. 캐시된 Worker는 Safari용 요청 URL fragment를 보존합니다. 상세 동작·제외 범위·회귀 명령은 [PWA·업데이트](PWA-and-Updates.ko)를 따릅니다.
