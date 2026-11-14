# 운영·삭제·백업 복구

[English](API-Operations) · **한국어**

Miroven-API의 동작과 운영 계약을 설명합니다. API와 클라이언트는 독립적으로 릴리스합니다.


기본 저장소는 PostgreSQL + 로컬 blob 볼륨이다. 설치·환경 변수는 [배포](API-Deployment.ko)를 따른다.
아래 명령의 `compose.production.yaml`은 API 전용 배포에서 `compose.api.yaml`로 대체한다.

## 계정 삭제 계약

1. 로그인된 상태에서 `POST /api/v1/auth/code/request`로 **새 코드**를 요청한다. 로그인에 이미 쓴 코드는 재사용할 수 없다. 재발송 간격 60초와 기존 이메일/IP 제한을 적용한다.
2. `DELETE /api/v1/account`에 JSON `{"code":"123456"}`, 정확한 Origin, 세션 쿠키, `X-CSRF-Token`을 보낸다. 여러 계정을 다루는 클라이언트는 기존 `X-Miroven-User-ID`도 보낸다. 코드 만료·시도 한도는 로그인과 같으며, 추가로 계정별 시간당 삭제 인증 시도 한도를 적용한다.
3. 202를 받은 즉시 모든 세션이 폐기된다. 사용자 삭제 상태와 작업 생성은 같은 트랜잭션이다. 진행 중인 업로드는 저장 전 세션을 다시 검사하므로 삭제 후 새 파일을 만들 수 없다.
4. 응답의 `deletion_token`을 `Authorization: Bearer …`로 보내 `GET /api/v1/account/deletion`을 조회한다. 쿠키·URL 파라미터로는 상태를 조회할 수 없다. 이 토큰에는 다른 API 권한이 없고, 원문은 DB에 저장하지 않는다. 영수증은 요청 후 30일간 유효하다.
5. worker가 파일을 삭제한 뒤 사용자·세션·금고·기록·작업 멱등 결과·변경 이력·snapshot을 cascade 삭제하고 이메일 코드와 해당 메일 작업도 제거한다. 파일이 100개 이상이면 참조를 먼저 제거하고 100개씩 진행한다. 외부 삭제 후 DB 커밋 전 중단돼도 동일 파일 삭제를 반복할 수 있다. 로컬 빈 디렉터리는 데이터가 아니며 남을 수 있다.

파일 저장 실패는 지수 지연(최대 1시간)으로 재시도하며, 연속 실패 10회면 `failed`다. 사용자 접근은 계속 차단된다. 미완료 작업은 영수증 만료 이후에도 자동 삭제하지 않는다. 완료 영수증은 만료 1일 후 정리한다. 영수증 ID는 과거 백업에서 삭제를 재적용할 수 있도록 사용자 UUID와 같고, 완료 후 사용자 FK·이메일·파일 목록은 남기지 않는다. UUID도 제한 접근할 운영 메타데이터다.

```sh
# 이하 운영 명령은 compose.production.yaml과 .env.production을 사용한다.
docker compose --env-file .env.production -f compose.production.yaml run --rm --no-deps worker python -m app.worker --retry-deletion DELETION_UUID
```

실패 원인을 해결한 뒤 위 명령으로 `failed`만 pending으로 돌린다. DB 오류·프로세스 강제 종료는 트랜잭션이 롤백되고 다음 worker가 다시 잡는다. 작업 행을 processing으로 영구 점유하지 않으며 여러 worker는 SKIP LOCKED로 분리한다. 메일은 SMTP 수락 직후 중단되면 같은 코드를 중복 발송할 수 있지만 코드는 단일 사용이다. 만료·소진된 메일은 새 코드를 요청한다.

## 사용량과 관측

`GET /api/v1/account/usage`는 계정의 `storage_bytes`, `storage_limit_bytes`, `entries`, `entry_limit`, `blob_max_bytes`, 현재 적용 `plan`, `subscription_status`, `current_period_end`, `cancel_at_period_end`를 반환한다. 한도는 활성 계정별 재정의를 포함한 실제 적용 값이다. 파일 예약·미연결 파일·이력과 snapshot이 보존하는 과거 사진도 바이트에 포함한다. entry 수는 tombstone을 포함한다. 상한은 설정으로 관리하며 기존 상한을 낮춰도 데이터는 지우지 않는다. 신규 예약과 entry 생성은 사용자 잠금 안에서 검사한다. 기존 멱등 재시도는 quota를 중복 차감하지 않는다. 현재 금고·인증·DB 자체 크기는 blob quota에 포함하지 않는다.

이미지의 기본 실행 명령 `python -m app.server`는 구조화된 허용 목록 로그만 출력한다. 요청 ID·HTTP method·route template·상태만 남기고 URL/query, blob UUID, 본문, 이메일, 코드, 쿠키, 헤더, 예외 메시지와 traceback은 제외한다. SQLAlchemy/SMTP 오류 원문도 출력하지 않는다. worker 오류는 클래스명만 출력한다. 직접 uvicorn을 실행하면 이 로그 설정을 우회하므로 운영에서는 이미지 기본 명령을 사용한다. 운영 nginx/Caddy의 요청·오류 원문 로그는 비활성화했다. 개발 Compose의 Mailpit은 메일 원문을 보유하므로 운영에 포함하지 않는다.

모니터링 대상: 컨테이너 상태·재시작 횟수, API readiness, HTTP 5xx/429, 디스크 여유, 가장 오래된 pending 작업의 available_at, failed 삭제 작업 수, 마지막 성공 백업 시간, 복원 훈련 결과. 프록시 외부의 DB/API 포트는 공개하지 않는다. DB 관리·수동 진단 로그에 개인정보를 출력하지 않는다.

## 구독과 관리자 운영

`app/config.py`의 현재 기본 한도는 다음과 같다.

| 적용 플랜 | blob 저장 공간 | 삭제 표시 포함 기록 수 | 암호화 파일당 |
| --- | --- | --- | --- |
| Free | 100 MiB | 10,000 | 4 MiB |
| Pro | 5 GiB | 100,000 | 16 MiB |

Free 한도는 `MIROVEN_STORAGE_QUOTA_BYTES`·`MIROVEN_MAX_ENTRIES`·`MIROVEN_BLOB_MAX_BYTES`, Pro 한도는 대응하는 `MIROVEN_PRO_...` 설정으로 관리한다. Pro에는 최소한 설정된 Free 한도가 적용된다. 계정별 저장 공간·기록 수 재정의는 이용 권한이 활성일 때만 적용하며 계정별 파일 크기 재정의는 없다. 플랜 이름으로 한도를 추정하지 말고 서버 응답을 사용한다. 프로필은 기록 수에서, 암호화 문서 payload는 blob 사용량에서 제외한다. 한도를 낮춰도 기존 콘텐츠는 지우지 않는다.

`app/subscriptions.py`가 요청 시점에 이용 권한을 계산한다. `active`·`trialing`·`past_due`는 지정된 기간 종료 전까지, `canceled`는 미래 종료일이 있을 때만 권한을 유지한다. 기간 종료 또는 명시적 `expired`는 권한을 종료하고 Free 한도를 반환하며 계정별 재정의도 적용하지 않는다. `cancel_at_period_end`만으로 조기 종료하지 않는다. 결제 화면·외부 결제 제공업체 연동·자동 청구는 구현하지 않았다.

`MIROVEN_ADMIN_EMAILS`에 쉼표로 구분한 관리자 이메일을 설정하고 API를 재시작한다. 목록이 비어 있으면 `GET /admin`은 404로 비활성화된다. API origin의 `/admin`에서 일반 이메일 코드·세션 방식으로 인증하며 최초 가입에는 도메인·local-part 정책도 적용한다. HTML 페이지 자체는 권한을 주지 않는다. 관리자 API마다 허용 목록에 포함된 로그인 계정을 검사하고 상태 변경은 Origin·CSRF도 검사한다. 홈페이지·미리보기 origin에 credential CORS를 열지 않는다.

| 작업 | 경로 |
| --- | --- |
| 운영 메타데이터·사용량·구독 통계 | `GET /api/v1/admin/stats` |
| 계정 검색·필터·페이지 조회 | `GET /api/v1/admin/users` |
| 계정 메타데이터·실제 적용 한도 | `GET /api/v1/admin/users/{user_id}` |
| 구독·사용 한도 재정의 | `PUT /api/v1/admin/users/{user_id}/subscription` |
| 실패한 계정 삭제 재시도 | `POST /api/v1/admin/deletions/{deletion_id}/retry` |

구독 PUT은 `plan`·`status`·선택적 기간 시작/종료·`cancel_at_period_end`·저장 공간/기록 수 재정의·`provider`·`note`를 설정한다. 해당 필드를 교체하므로 생략한 선택 값은 기존 값 보존이 아닌 null/기본값으로 초기화한다. 변경 전 계정 상세를 읽고 정확한 제약은 `contracts/openapi.json`을 확인한다. 삭제 재시도는 실패한 작업만 받아 시도 횟수·실행 시각을 초기화하며 계정을 복구하지 않는다. 관리자 통계·검색은 이메일과 운영 메타데이터를 노출하지만 복호화된 기록·프로필·사진은 제공하지 않는다. 접근을 제한하고 응답을 공유 로그에 남기지 않는다.

## DB와 파일을 한 쌍으로 백업

호스트에 Python 3.12와 Docker Compose가 필요하다. API/worker가 이 Compose에만 있어야 하며 외부 writer·다른 replica·마이그레이션을 먼저 중지한다. 스크립트는 실행 중이던 API/worker를 정지하고 pg_dump와 blob tar를 만든 뒤 원래 실행 중이던 서비스만 다시 시작한다. 백업 중 API는 중단된다. DB 컨테이너는 살아 있어야 한다.

```sh
python scripts/backup_restore.py backup backups/2026-10-17 --env-file .env.production -f compose.production.yaml
python scripts/backup_restore.py verify backups/2026-10-17
```

새 폴더만 허용한다. `db.dump`, `blobs.tar`, SHA-256 manifest가 모두 있어야 성공이다. 해시 검사는 무결성을 확인하며 악의적 변조에 대한 서명은 아니다. 파일은 암호문이어도 DB에 이메일·세션 검증값·메일 작업이 있으므로 전체 백업을 암호화하고 접근을 제한한다. SECRET_KEY·env·이미지 digest는 별도 암호화 보관한다. 앱 비밀키를 잃으면 세션·삭제 영수증·미발송 작업을 그대로 복원할 수 없다. Windows에서는 디렉터리 mode 대신 ACL을 직접 적용한다.

S3는 이 스크립트가 **거절**한다. S3 운영 시 모든 writer를 정지한 상태에서 DB dump와 전용 bucket/prefix의 같은 시점 전체 사본을 한 세트로 보관하고, DB의 storage_key에 대응하는 크기·SHA-256을 검증한다. versioning·replication·Object Lock이 있으면 delete marker 뒤의 과거 버전도 정책에 따라 제거해야 한다. 실제 제공업체 백업·복원은 아직 미검증이며 기본 검증 배포는 로컬 저장소다.

## 삭제 보존 정책과 복원 시 재적용

기본 운영 정책은 **일일 백업, 최대 7일 보존, 추가 장기 보관 없음**이다. 온라인 데이터는 worker 완료 시 삭제되며 이전 백업의 암호문/이메일은 최대 7일간 격리 보관될 수 있다. 운영자가 매일 만료 백업을 제거하고 외부 복제본·S3 이전 버전에도 동일하게 적용한다. 자동 만료 스케줄은 배포 환경에서 구성하며 이 저장소는 호스트의 다른 파일을 자동 삭제하지 않는다.

삭제 영수증의 UUID 목록은 백업과 독립된 **최신 삭제 원장**으로 보관한다. 삭제 요청 후와 정기 백업 때 export하고, 자동화한다면 최소 5분마다 교체한다. 장애 시 마지막 export 이후 삭제는 빠질 수 있으므로 export 시각 이후의 요청 영수증도 수집·병합해야 한다. 이 구간을 확인할 수 없다면 오래된 백업을 외부에 공개하지 않는다. 삭제 원장은 모든 보관 백업보다 최신이어야 하며 백업보다 긴 30일간 보관한다.

```sh
# stdout에는 이메일 없이 UUID만 나온다. 별도 암호화 보관 위치에 저장한다.
docker compose --env-file .env.production -f compose.production.yaml run --rm --no-deps -T worker python scripts/deletion_ledger.py export > deletion-ledger.json
```

복구는 **새 Compose project·빈 DB·빈 blob 볼륨**에만 허용한다. 기존 데이터에 덮어쓰지 않는다. 새 project 이름과 env·도메인·볼륨을 확인하고 먼저 DB만 실행한다. 같은 SECRET_KEY와 호환 이미지를 사용한다.

```sh
docker compose --env-file .env.production -f compose.production.yaml -p miroven-restore up -d --wait db
python scripts/backup_restore.py restore backups/2026-10-17 --env-file .env.production -f compose.production.yaml -p miroven-restore
# 최신 원장을 stdin으로 전달; API가 정지한 상태에서 실행한다.
docker compose --env-file .env.production -f compose.production.yaml -p miroven-restore run --rm --no-deps -T worker python scripts/deletion_ledger.py apply < deletion-ledger.json
docker compose --env-file .env.production -f compose.production.yaml -p miroven-restore run --rm --no-deps worker python scripts/check_integrity.py
```

위 stdin 예시는 POSIX 셸이다. PowerShell에서는 `Get-Content -Raw deletion-ledger.json | docker compose ... run --rm --no-deps -T worker python scripts/deletion_ledger.py apply`를 사용한다. apply는 이전 DB의 해당 계정을 차단하고 세션을 폐기하며 삭제 작업을 재생성한다. worker를 실행해 원장 대상 삭제가 모두 complete인지 확인한 후 migrate/readiness·메일·로그인·두 기기 복호화를 검증하고 외부 트래픽을 연결한다. 복원 실패 시 서비스는 자동 시작하지 않는다. 부분 복원 볼륨은 진단용으로 격리하고 새 빈 project로 다시 시도한다.

## 업그레이드·되돌리기

현재 API는 트래픽을 열기 전에 Alembic `head` 전체를 적용한다. 제공 Compose의 migrate 서비스가 이를 자동 실행한다. `0004_attachments`는 다중 사진의 최소 요구이고 `0005_subscriptions`는 현재 계정·한도 조회에 필요한 테이블을, `0006_sync_budgets`는 동기화 DB 사용량 집계 열을 추가하므로 현재 서버를 첨부 파일 revision까지만 적용해 배포하지 않는다.

1. 현재 이미지 digest, schema revision, env를 기록하고 최신 삭제 원장을 export한다. 서비스 정지 백업을 만든 뒤 verify한다.
2. 외부 트래픽을 중지하고 API/worker를 정지한다. 새 이미지 태그를 env에 적용한다. DB는 유지한다.
3. `docker compose --env-file .env.production -f compose.production.yaml run --rm --no-deps migrate`로 마이그레이션하고 종료 코드 0을 확인한다. 이어 `up -d --wait`를 실행한다.
4. 내부 readiness·무결성 검사·로그인·기록/사진 복호화·삭제 상태를 확인한 후 트래픽을 연다. 실패 시 새 버전 writer를 중지한다.
5. schema 호환이 확인된 경우에만 이전 이미지로 복귀한다. 파괴적 downgrade를 자동 실행하지 않는다. 호환되지 않으면 이전 이미지와 백업 한 쌍을 새 project에 복원하고 **최신 삭제 원장을 재적용**한다. 백업 이후 일반 쓰기는 유실될 수 있으므로 복구 시점을 사용자에게 알린다.

`docker compose down`은 볼륨을 보존한다. 운영에서 `down --volumes`로 복구를 시도하지 않는다. 공개 전 검증은 [현황](API-Validation.ko)을 따른다.

## 암호화 프로필 문서

계정별 예약 ID `00000000-0000-4000-8000-000000000001`의 프로필은 DB의 암호화 문서·변경 이력·snapshot에 포함된다. 프로필 이미지는 payload 내부에 있으므로 별도 파일 객체가 없다. 기존 DB 백업·복원과 계정 삭제 경로에 함께 포함하며 별도 테이블·데이터 이전 작업을 추가하지 않는다. 프로필은 기록 한도·개수와 파일 사용량에서 제외한다. [계약](API-Sync-Protocol.ko#프로필-문서)을 따른다.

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
