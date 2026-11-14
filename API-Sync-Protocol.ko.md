# 동기화 API v1

[English](API-Sync-Protocol) · **한국어**

Miroven-API의 동작과 운영 계약을 설명합니다. API와 클라이언트는 독립적으로 릴리스합니다.


현재 서버·클라이언트의 동기화 계약. 요청·응답 전체 타입은 `contracts/openapi.json` (API 소스의 기준 명세)가 기준이다.

현재 API는 실제 적용 한도 조회용 `0005_subscriptions`와 동기화 DB 집계용 `0006_sync_budgets`를 포함한 Alembic `head` 전체를 적용해 배포한다. `0004_attachments`는 다중 사진의 최소 요구이지 현재 전체 스키마가 아니다.

## 경계와 형식

모든 경로의 prefix는 `/api/v1`이다. 세션 쿠키로 소유자를 확인하고 상태 변경 요청은 Origin 및 `X-CSRF-Token`을 요구한다. body로 사용자 ID를 받지 않는다.

서버는 기록·사진·프로필의 암호문을 복호화하지 않는다. 클라이언트의 AES-256-GCM, 문서별 데이터 키, sync crypto v1 및 AAD를 사용한다.

```text
content AAD: private-journal:sync:{entry|blob}:{id}:r{revision}:v1
key AAD:     private-journal:sync:{entry|blob}:data-key:{id}:v1
```

기록 API는 canonical base64의 `ciphertext`, `content_nonce`, `wrapped_data_key`, `key_nonce`, `crypto_version=1`을 받는다. nonce는 각각 12 bytes, 감싼 데이터 키는 48 bytes이며 기록 암호문은 GCM tag를 포함해 16~65,536 bytes다. JSON 요청 전체는 128 KiB까지 허용한다.

사진은 기존 `{version, ciphertext, contentNonce, wrappedDataKey, keyNonce}` JSON 봉투를 직렬화한 바이트를 그대로 보관할 수 있다. 서버는 사진 내부 봉투를 해석하지 않고 크기·SHA-256·소유권·연결 메타데이터를 검증한다. 파일 자체는 E2EE 클라이언트가 암호화해야 한다.

## 기록 push와 멱등성

`POST /sync/push`는 한 작업을 받는다.

```json
{
  "operation_id": "<UUID>",
  "entry_id": "<UUID>",
  "base_revision": 0,
  "revision": 1,
  "change_type": "upsert",
  "payload": {
    "ciphertext": "<base64>",
    "content_nonce": "<base64>",
    "wrapped_data_key": "<base64>",
    "key_nonce": "<base64>",
    "crypto_version": 1
  },
  "blob_id": null
}
```

- `revision = base_revision + 1`. 최초 쓰기의 base는 0이다.
- 사진이 있으면 먼저 파일을 업로드하고 반환된 `blob_id`를 전달한다. 해당 파일의 entry ID와 revision이 작업과 일치해야 한다.
- 새 클라이언트는 `attachment_version: 2`, `blob_ids: [UUID, ...]`(0~4개, 중복 불가), `blob_id: null`을 보낸다. 모든 파일을 업로드한 뒤 한 번의 push로 연결하며 배열 순서는 변경 문서에 보존한다. 각 파일의 사용자·entry·revision과 ready 상태를 전부 검증한다. 하나라도 실패하면 연결을 확정하지 않는다. 기존 단일 `blob_id` 요청과 이전 작업의 멱등 재시도는 계속 지원한다.
- v2로 기록된 entry/tombstone에는 구형 attachment v1 쓰기를 409 `client_update_required`로 거절한다. 신형 클라이언트는 이전 단일 사진 payload를 다시 저장할 때도 v2 연결 형식을 사용한다. 앱을 최신으로 업데이트한 뒤 수정한다.
- `change_type=delete`는 payload와 blob ID를 받지 않으며 tombstone으로 동기화된다. revision은 삭제 뒤에도 유지돼 stale write가 기록을 부활시키지 못한다.
- 성공은 200 `{outcome: "accepted", revision, cursor}`다. 같은 operation ID와 같은 파싱된 요청의 재전송은 처음 성공 응답을 반환한다. 기본값 생략과 명시적 null은 같은 의미로 정규화된다.
- 같은 operation ID에 다른 데이터가 오면 409 `operation_mismatch`, base revision이 맞지 않으면 409 `revision_conflict`다. 실패 작업은 성공 기록으로 저장하지 않는다.
- 사용자의 row lock 안에서 revision 비교·파일 연결·현재 상태·변경 이력·멱등 응답·커서 증가를 단일 트랜잭션으로 처리한다. 커밋 실패 시 이 전체가 되돌아간다.

## 프로필 문서

`entry_id=00000000-0000-4000-8000-000000000001`은 계정별 단일 프로필 문서의 예약 ID다. 별도 프로필 API나 테이블 없이 `/sync/push`, `/sync/changes`, `/sync/snapshot`으로 전송한다. 동일 UUID를 사용해도 소유자는 세션의 사용자 ID로 분리된다. 이 ID를 일반 저널 기록에 사용하지 않는다.

- 프로필 upsert는 암호화 payload를 요구한다. 암호문 크기 16~65,536 bytes(GCM tag 포함)와 JSON 요청 전체 128 KiB 제한은 일반 기록과 같다.
- 복호화한 문서의 `text`는 `{ name, bio, handle, avatar }` JSON이다. `avatar`는 최대 100×100px로 축소한 PNG data URL 또는 null이다. 이름 1~30자, Bio 0~160자, 표시용 ID는 영문·숫자·밑줄 3~20자다. 표시용 ID는 로그인 계정과 관계없고 고유성 검사를 하지 않는다.
- 이름·Bio·표시용 ID·이미지는 암호화 전에 클라이언트가 검증하고, 수신 시에도 복호화 후 재검증한다. 서버는 이 값을 읽거나 이미지 해상도를 검증하지 않는다. 프로필 ID·revision·암호문 크기와 변경 시각은 서버에 보이는 메타데이터다.
- 프로필 이미지는 payload 내부에 포함한다. `blob_id` 또는 비어 있지 않은 `blob_ids`를 연결하면 422 `invalid_request`다. 이 예약 ID로 `/blobs`에 업로드하면 인증·CSRF·금고 검사를 거쳐 422 `profile_attachment_forbidden`으로 거절하며 파일을 예약·저장하지 않는다. 프로필에는 기록 사진·인용·고정을 붙일 수 없다.
- revision, 멱등 재시도, 동시 쓰기 충돌, cursor 만료와 snapshot 복구는 일반 기록과 동일하다. 모든 기기는 같은 문서를 수정하며, 충돌 시 클라이언트에서 로컬 또는 원격 프로필을 선택한다. 일반 저널 사본을 만들지 않는다.
- `delete`는 payload·파일 없는 tombstone으로 전달한다. 클라이언트는 기본 프로필로 표시하되 서버 revision은 유지한다. 재설정 뒤 다시 저장할 때도 최신 base revision을 사용한다.
- 프로필과 그 tombstone은 `max_entries` 및 `/account/usage.entries`에서 제외한다. 저널 한도에 도달해도 프로필 생성·수정·삭제가 가능하다. 프로필은 계정별 한 문서로 제한되고 변경 이력과 snapshot에는 포함된다.
- `/account/usage.storage_bytes`는 예약 중인 업로드를 포함한 blob 바이트 합계다. 일반 문서와 프로필 payload는 이 파일 저장량에 포함하지 않는다. 프로필 payload를 파일 저장소에 중복 보관하지 않는다.

최초 로컬 프로필은 복구 가능한 금고를 만들 때 Outbox에 포함한다. 계정 삭제·서버 DB 백업·복원은 프로필의 현재 상태·변경 이력·snapshot도 함께 처리한다. 이 계약은 현재 API 명세이며 프로필용 별도 데이터 이전이나 구 배포본을 위한 호환 분기는 추가하지 않는다.

## 커서와 pull

`GET /sync/changes?cursor=...&limit=50`은 `{items, next_cursor, has_more}`를 반환한다. limit은 1~100이다. 각 item은 작업 필드와 그 변경의 `cursor`를 포함한다.

커서는 사용자·서버 세대·위치를 포함한 HMAC 서명 문자열이다. 숫자로 변환하거나 내부 JSON을 해석하지 않는다. 사용자별 카운터는 동일한 사용자 lock에서 증가하므로 ID 발급과 커밋 순서가 뒤집혀 변경을 놓치는 전역 sequence 방식의 문제를 피한다. pull도 해당 lock을 사용하므로 진행 중인 쓰기의 커밋을 건너뛰지 않는다.

- 최초 cursor 생략은 위치 0을 뜻한다. 이력이 이미 정리됐다면 410 `cursor_expired`다.
- 변조, 다른 계정의 커서, 잘못된 종류·범위는 400 `invalid_cursor`다. 서버 세대 변경은 410 `cursor_expired`다.
- 페이지가 비어도 유효한 `next_cursor`를 반환한다. 읽지 않은 최신 head로 커서를 건너뛰지 않는다.
- push 성공 응답의 cursor는 그 작업의 위치이며 전역 pull 완료 위치가 아니다. 다른 기기의 앞선 작업을 놓칠 수 있으므로 이를 로컬 pull cursor로 바로 저장하면 안 된다.
- 이력은 기본 90일 보존한다. 작업 성공의 멱등 기록은 이력 정리와 별도로 계정 수명 동안 유지한다.

## 일관된 스냅샷

`GET /sync/snapshot?limit=50`으로 시작하고 반환된 `next_cursor`로 다음 페이지를 요청한다. `{items, next_cursor, has_more, resume_cursor}`를 반환한다.

시작 시 사용자 lock 안에서 현재 기록과 tombstone을 DB의 스냅샷 테이블에 복사하고 기준 head를 고정한다. 이후 다른 기기가 수정·삭제해도 해당 페이지들은 시작 시점의 상태를 반환한다. 모든 페이지의 `resume_cursor`는 같다.

기본 유효기간은 1시간이며 계정별 동시 보관 수는 5개다. 한도 초과는 429 `snapshot_limit`, 만료는 410 `snapshot_expired`다. 마지막 페이지 응답을 잃어도 같은 토큰으로 재조회할 수 있도록 완료 시 즉시 삭제하지 않는다. 현재 기록·삭제 상태는 이력 보존 기간이 지나도 스냅샷으로 제공한다.

클라이언트의 snapshot 복구 순서:

1. 기존 Outbox와 충돌 작업을 보존한 채 스냅샷 페이지를 임시 로컬 영역에 수집한다.
2. 마지막 페이지까지 성공한 뒤 현재 로컬 상태와 미전송 변경을 조정한다. 미전송 로컬 항목을 서버에 없다는 이유로 삭제하지 않는다.
3. 조정 결과와 `resume_cursor`를 로컬 트랜잭션으로 확정하고, 해당 cursor 이후의 변경을 pull한다.
4. stale Outbox는 revision 충돌 흐름으로 처리한다. 서버 이력이 만료됐다는 이유로 Outbox를 지우거나 전부 ACK 처리하지 않는다.

클라이언트는 위 조정과 원자적 cursor 저장을 구현한다. 예전 숫자형 커서는 재사용하지 않고 API URL·계정별로 로컬 동기화 영역을 구분한다.

## 파일 업로드와 보관

서버와 DB migration `0004_attachments`를 먼저 배포하고 앱을 배포한다. `entry_blobs`, `change_blobs`, `snapshot_blobs`가 복합 외래 키로 소유자와 파일 참조를 보존한다. 변경 이력 또는 활성 스냅샷이 참조하는 사진은 정리하지 않는다. 첨부 파일 상한은 계정의 실제 적용 `blob_max_bytes`이며 Free 기본 4 MiB, Pro 기본 16 MiB다. 계정 quota는 모든 파일의 합에 적용하고 활성 계정별 재정의도 반영한다. v2 데이터·이력·스냅샷이 있으면 마이그레이션 downgrade를 거부하므로 이전 버전 복귀에는 배포 전 백업 복원이 필요하다.

`POST /blobs?blob_id=<UUID>&entry_id=<UUID>&revision=1`에 `Content-Type: application/octet-stream`으로 암호문 바이트를 전송한다. 응답은 `{blob_id, entry_id, revision, size, sha256}`다.

- 업로드를 먼저 인증하고 DB 연결을 반환한 뒤 body를 받는다. 64 KiB 메모리 spool을 넘는 바이트는 임시 파일에 보관한다. 본문 전송은 30초이며 파일 상한은 `/account/usage`의 실제 적용 `blob_max_bytes`다(Free 기본 4 MiB, Pro 기본 16 MiB). [구독·관리자 운영](API-Operations.ko#구독과-관리자-운영)을 참고한다.
- 본문을 받은 후 다시 세션을 검증한다. 업로드 도중 로그아웃·계정 삭제가 일어나면 저장을 진행하지 않는다.
- 동일한 blob ID·바이트·entry·revision의 재시도는 같은 응답을 반환한다. 다른 내용이나 메타데이터는 409 `blob_mismatch`다. 파일 키는 서버가 생성하며 사용자 입력 경로를 사용하지 않는다.
- Free 기본 저장 한도는 계정당 100 MiB이며 Pro·활성 재정의에 따라 달라진다. 예약 중이거나 아직 연결하지 않은 파일도 포함한다. 한도 초과는 409 `storage_limit`다.
- 상태는 `pending → ready → linked`다. 외부 저장소를 쓰기 전에 pending 예약을 DB에 commit하므로 중간 실패 후에도 추적·재시도가 가능하다. 실제 기록 push와 함께 linked가 된다.
- `GET /blobs/{blob_id}`는 소유자가 확인된 linked 파일만 내려준다. pending·ready 및 다른 계정의 파일은 404다. 바이트 수와 SHA-256이 다르거나 저장소에 문제가 있으면 503을 반환한다.

로컬 파일은 영속 볼륨에 임시 쓰기·fsync·배타적 hard link로 확정한다. S3는 기존 private bucket에 `If-None-Match: *`로 쓰며 덮어쓰지 않는다. 재시도 시 이미 있는 파일은 체크섬을 확인한다. 두 저장소 모두 다운로드 시 상한을 적용한다.

## 보존·정리

메일 작업 프로세스가 매시간 제한된 배치로 정리를 실행한다. 사용 중인 user lock은 건너뛰고 다음 회차에 처리한다.

- 만료 스냅샷과 그 복사본을 삭제한다.
- 변경 이력의 만료된 연속 prefix만 제거하고 `floor`를 같은 트랜잭션에서 갱신한다. 신선한 변경을 건너뛰어 floor를 올리지 않는다.
- 기본 24시간 유예 이후, 현재 기록·변경 이력·유효 스냅샷 어느 곳에서도 참조하지 않는 파일만 정리한다.
- 외부 파일 삭제가 실패하면 DB 메타데이터를 남겨 다음 회차에 재시도한다. 중단된 로컬 임시 쓰기도 예약 키를 기준으로 정리한다.

Free 기본 한도는 프로필을 제외하고 tombstone을 포함해 계정당 10,000개 저널 entry이며 Pro·활성 재정의는 실제 적용 `entry_limit`을 사용한다. tombstone·멱등 기록의 장기 압축은 미구현이며 계정 삭제·백업은 [운영](API-Operations.ko)을 따른다. DB와 파일 볼륨을 함께 보존·백업해야 하며 한쪽만 복구하면 기록과 사진이 불일치할 수 있다.

## S3 설정과 검증 범위

`MIROVEN_STORAGE_BACKEND=s3`, `MIROVEN_S3_BUCKET`, `MIROVEN_S3_REGION`을 설정한다. 호환 서비스는 `MIROVEN_S3_ENDPOINT_URL`을 추가한다. access/secret key를 함께 제공하거나 SDK의 IAM credential chain을 사용한다. bucket 생성과 공개 정책 설정은 API가 수행하지 않는다.

필요한 객체 권한은 해당 서버 prefix의 GetObject·PutObject·DeleteObject이며 bucket은 private이어야 한다. `If-None-Match` 및 사용 중인 SDK의 요청 형식을 지원하는지 실제 제공업체에서도 확인한다. backend·bucket·prefix를 바꾸어도 기존 파일이 자동 이전되지는 않는다.

공통 저장소·API 테스트는 로컬과 Moto S3 에뮬레이터에서 수행한다. 실제 AWS·타 S3 제공업체의 권한·TLS·운영 동작을 검증한 결과로 간주하지 않는다. Docker smoke는 기본 로컬 볼륨과 두 HTTP 클라이언트 사이에서 기존 AAD 형식의 암호화 기록·사진 왕복을 확인한다. 브라우저·실기기 검증 한계는 [검증 범위](API-Validation.ko)를 따른다.

## 계정별 동기화 DB 예산

현재 서버는 Alembic head에 포함된 `0006_sync_budgets`가 필요하다. 기존 현재 문서와 변경 이력의 UTF-8 JSON 바이트 사용량을 역산하며 콘텐츠·재시도 영수증은 지우지 않는다. API/worker 쓰기를 중지하고 DB·blob 쌍 백업 후 업그레이드한다. 기존 문서를 스캔하고 `sync_states`를 잠그므로 큰 DB에는 점검 시간을 확보한다. downgrade는 새 집계 열만 제거해 기록은 보존하지만 구버전 서버에는 보호 한도가 없다. 다시 upgrade하면 사용량을 재계산하고 새 시간 구간을 시작한다.

다음 양수 설정은 blob 한도·구독별 재정의와 독립적으로 모든 플랜의 각 계정에 적용된다.

| 설정 | 기본값 | 의미 |
| --- | --- | --- |
| `MIROVEN_SYNC_STORAGE_QUOTA_BYTES` | 134217728 (128 MiB) | 현재 기록·프로필·tombstone 및 보존 변경 이력의 논리 JSON 바이트 |
| `MIROVEN_SYNC_OPERATION_LIMIT` | 1000000 | 단조 증가 sync head로 집계한 계정 수명 전체의 승인 operation/영수증 수 |
| `MIROVEN_SYNC_HOURLY_OPERATIONS` | 20000 | UTC 시계 시간당 성공한 새 operation 수 |
| `MIROVEN_SYNC_HOURLY_BYTES` | 67108864 (64 MiB) | UTC 시계 시간당 성공한 새 문서의 논리 JSON 유입 바이트 |

문서 바이트는 검증된 sync 스키마에서 PostgreSQL `JSONB::text`와 같은 구분자를 쓰는 UTF-8 JSON 크기다. base64 암호문·봉투·ID·revision·메타데이터·첨부 ID를 포함한다. 쓰기는 현재 문서를 교체하고 이력 전체 사본을 추가하므로 `2 * 새 문서 바이트 - 이전 현재 문서 바이트`를 반영한다. 압축된 DB·인덱스·WAL·실제 디스크 크기는 아니며 `/account/usage.storage_bytes`는 계속 blob만 집계한다. 요청·응답·암호화·AAD·revision·cursor 형식은 유지한다.

사용자 행 잠금 아래 예약·문서·이력·영수증 및 유지보수를 직렬화한다. commit·검증·파일 참조 실패는 예약도 rollback한다. 동일 operation-ID의 정확한 재시도는 모든 한도 검사 전에 원래 영수증을 반환하며 예산을 다시 사용하지 않는다. 다른 payload의 재시도는 계속 `operation_mismatch`다. 영수증은 계정 수명 동안 유지하며 임의로 제거하지 않는다. 수명 한도에 도달하면 삭제 operation을 포함한 새 쓰기는 운영자가 사용량을 검토하고 설정을 높여야 한다. 이력 정리는 head를 초기화하지 않으며 계정 삭제는 계속 가능하다.

바이트 한도를 초과하는 증가는 409 `sync_storage_limit`, 영수증 한도는 409 `sync_operation_limit`, 시간당 수·바이트 한도는 429 `sync_rate_limited`다. 기존 클라이언트는 이를 revision 충돌이나 승인으로 처리하지 않고 pending operation을 보존한다. 쓰기 한도에 도달해도 읽기와 snapshot 복구는 가능하다. 시간당 한도는 UTC 정시에 초기화되며 단일 문서가 시간당 바이트 예산 전체보다 크면 설정 변경이 필요하다. 큰 오프라인 큐는 여러 시간에 걸쳐 전송할 수 있다.

보존 기간이 지난 이력만 같은 잠금 아래 제거하고 해당 바이트를 반환한다. 영수증·커서·파일 참조는 보존한다. 설정을 낮추거나 기존 데이터가 새 한도보다 커도 콘텐츠를 지우지 않으며, 논리 바이트를 줄이는 쓰기는 영수증·시간당 한도 내에서 허용한다. 현재 문서가 차지하는 공간은 이력 만료만으로 반환되지 않는다. 실사용량을 검토해 용량을 조정하고 원본·백업을 유지한다.

복구를 위해 snapshot 사본은 기본 쓰기 예산에서 제외한다. 각 고정 사본은 생성 시점의 현재 문서 바이트만 복사하며 계정당 최대 `max_snapshots`개다(기본 5개, TTL 1시간). 한도를 낮추거나 현재 문서를 줄여도 기존 snapshot은 만료 전에 작아지지 않으며, 기존 초과 데이터는 더 큰 snapshot을 만들 수 있다. 이력 및 만료 snapshot 정리를 계속 실행해야 한다. 영수증 메타데이터는 수명 operation 한도와 검증된 고정 크기 결과 필드로 제한한다. 실제 전체 디스크 사용량과 여러 계정의 합계는 별도로 용량 관리·모니터링한다.
