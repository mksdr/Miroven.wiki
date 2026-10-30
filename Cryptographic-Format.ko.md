# Miroven 암호화 형식 명세

[English](Cryptographic-Format) · **한국어**


상태: 현재 write format 및 호환 계약

이 문서는 구현 식별자와 byte-level 계약을 설명합니다. 독립 암호감사나 보안성 증명은 아닙니다.

## 버전 요약

| 대상 | 식별자/버전 |
| --- | --- |
| IndexedDB | `private-journal`, version `4` |
| 현재 로컬 entry crypto | `3` |
| sync envelope crypto | `1` |
| recovery format | `base32-hkdf-sha256-v1` |
| backup | `miroven-encrypted-backup`, version `2` (v1 읽기 제한은 아래 참조) |
| 로컬 최근 검색어 crypto | `1` (device-only, AES-256-GCM) |

IndexedDB store는 `entries`, `device-keys`, `vault-envelopes`, `sync-outbox`, `sync-meta`, `remote-stage`입니다. 이 이름과 버전은 호환 계약 테스트로 고정됩니다. 제품 릴리스만으로 기존 식별자와 데이터 형식 버전을 바꾸지 않습니다.

## 키 계층

```text
Recovery Secret (25 bytes)
  └─ HKDF-SHA-256 + 16-byte salt
       └─ Recovery Wrapping Key
            └─ AES-256-GCM → Vault Key Envelope

Vault Key (32 bytes)
  ├─ AES-256-GCM → local entry data keys
  ├─ AES-256-GCM → sync entry/blob data keys
  ├─ AES-256-GCM → on-device recent searches (device-keys store)
  └─ optional PIN envelope for the current device key slot
```

Web Crypto의 현재 키는 PIN wrapping을 위해 extractable한 `CryptoKey`로 생성·가져옵니다. PIN이 설정되어 있으면 검증 후 해제 키는 현재 문서의 메모리에만 두며 IndexedDB `device-keys/primary`에 새로 쓰지 않습니다. PIN이 없으면 기존 영구 키 저장 동작을 유지합니다. 따라서 PIN은 기기·브라우저가 이미 장악된 상황을 방어하는 수단이 아닙니다.

## 복구 코드와 Vault Key Envelope

- Recovery Secret: CSPRNG 25 bytes = 200 bits
- Alphabet: `ABCDEFGHJKLMNPQRSTUVWXYZ23456789`
- Code: Base32 40문자 + SHA-256 digest 앞 2 Base32 checksum 문자
- 표시: 5문자 그룹 8개와 checksum 2문자
- HKDF: SHA-256, random 16-byte salt
- Info: `private-journal:recovery-wrap-key:v1`
- Envelope: AES-256-GCM, random 12-byte nonce
- AAD: `private-journal:vault-key-envelope:v1`
- Plain payload: 32-byte Vault Key
- Resulting wrapped key length: 48 bytes(GCM tag 포함)

2문자 checksum은 오타 감지용이며 비밀번호 해시나 공격 방어 수단이 아닙니다.

## 로컬 entry crypto v3

각 entry의 JSON은 본문, `createdAt`, 사진 data URL과 dimensions/MIME을 포함합니다. 새 글은 `attachmentVersion: 2`와 순서가 있는 `images` 배열(최대 4개, 각 항목의 고유 `id`)을 사용합니다. 기존 단일 `image`는 읽을 때 한 장으로 해석하며 자동 일괄 재작성하지 않습니다.

원격 본문에는 사진별 `blobId`와 메타데이터를 넣고 사진마다 별도 봉투로 암호화합니다. 새 동기화 작업은 API의 `attachment_version: 2`와 `blob_ids`를 사용합니다. 기존 단일 사진 payload 및 저장된 구형 Outbox의 `blob`도 읽을 수 있습니다. 백업 v1은 선택적 `blobs` 목록과 `attachmentVersion`을 보존하며 모든 파일을 검증한 후 가져옵니다. 암호화 버전과 AAD는 변경하지 않습니다.

1. random 32-byte entry data key 생성
2. entry JSON을 AES-256-GCM으로 암호화
   - IV: random 12 bytes
   - AAD: `private-journal:entry:{entry_id}:v3`
3. raw entry data key를 Vault Key로 AES-256-GCM 암호화
   - nonce: random 12 bytes
   - AAD: `private-journal:data-key:{entry_id}:v3`
4. raw key buffer를 사용 후 0으로 덮음

v1/v2 record는 읽기 호환 경로가 있으나 새 기록은 v3으로 씁니다. 백업 export는 v3이 아닌 기록이 남아 있으면 거부합니다.

## sync envelope v1

entry와 blob은 각각 새로운 random 32-byte data key로 암호화합니다.

- Content AAD: `private-journal:sync:{entry|blob}:{id}:r{revision}:v1`
- Data-key AAD: `private-journal:sync:{entry|blob}:data-key:{id}:v1`
- Content/key nonce: 각각 random 12 bytes
- Algorithm: AES-256-GCM

서버에는 ciphertext, nonce, wrapped data key, revision, ID와 운영 메타데이터가 저장됩니다. ID·revision·크기·수신 시각은 E2EE로 숨겨지지 않습니다.

## PIN envelope

- PIN: 숫자 4~8자리 (오프라인 무차별 대입 방어를 위해 6~8자리 권장)
- KDF: PBKDF2-SHA-256
- 새 envelope: 300,000 iterations, random 16-byte salt
- legacy envelope: 저장된 값이 없을 때 100,000 iterations fallback
- Wrapping: AES-256-GCM, random 12-byte IV
- 실패 제한: 5회부터 30/60/120/300초 backoff

PIN은 화면 무단 열람을 방지하기 위한 로컬 UI 편의 잠금 장치이며, 브라우저 저장소 복사본에 대한 완전한 오프라인 암호 강도를 보장하지 않습니다 (4자리 약 13.3비트, 6자리 약 19.9비트, 8자리 약 26.6비트). 따라서 최소 6자리 이상 설정을 권장하며, 고엔트로피 복구 코드를 PIN 대신 외부에 안전하게 보관해야 합니다.

첫 복구 코드 생성은 기기 키를 교체하고 로컬 기록을 재암호화한다. 이 작업은 금고가 잠금 해제된
상태여도 PIN이 설정되어 있으면 거부한다. 복구 코드 생성과 PIN 키 변경은 같은 금고 mutation
잠금을 사용하며, 복구 코드 생성은 최종 쓰기 트랜잭션에서도 PIN과 복구 봉투가 없는지 다시 검사한다.
Web Locks는 같은 origin에서 잠금 규칙에 참여하는 탭을 조정하고, 대체 큐는 현재 JavaScript
런타임 내부만 조정한다. PIN·복구 봉투 형식은 변경하지 않는다.

## backup v2 및 이전 v1

파일명은 `miroven-YYYY-MM-DD.miroven-backup.json`, 최대 크기는 100 MiB입니다. `miroven-encrypted-backup` 형식만 가져올 수 있습니다.

백업 JSON에는 다음이 들어갑니다.

- Vault Key Envelope
- v3 encrypted local entries
- serialized sync outbox(사진 blob envelope 포함 가능)
- server cursor와 sync state

Recovery Code는 포함되지 않습니다. outer JSON 전체가 추가로 암호화되는 형식은 아니므로 format, export time, IDs, revision, sync state, ciphertext 크기 같은 메타데이터는 파일을 열면 보일 수 있습니다. 본문과 사진 내용, 데이터 키, Vault Key는 암호문/봉투 형태입니다.

import는 100 MiB, 최대 entry/outbox 각 100,000개, field type·buffer length·positive revision을 검사하고 Recovery Code로 금고 봉투를 해제하고 v2 manifest를 인증한 뒤 기록과 upsert 암호문을 검증합니다. 기존 로컬 금고가 비어 있지 않으면 덮어쓰지 않습니다.

## 로컬 최근 검색어 crypto v1

최근 검색어(최대 10개 문자열 배열)는 현재 기기 전용으로 보관되며, 백업 export·원격 동기화·진단 보고서에서 제외됩니다.

1. 검색어 배열 JSON을 UTF-8 바이트로 인코딩
2. Vault Key(기기 키)로 AES-256-GCM 암호화
   - IV: random 12 bytes
   - AAD: `private-journal:recent-searches:v1`
3. IndexedDB `device-keys` 스토어에 key `recent-searches`로 저장
4. 기존 레거시 `localStorage`의 `miroven:recent_searches` 평문 데이터는 최초 읽기 시 암호화 마이그레이션 후 즉시 삭제

## 변경 규칙

- AAD 문자열, DB/store 이름, format/version을 바꾸면 새 버전과 migration·호환 테스트가 필요합니다.
- 기존 버전 의미를 조용히 변경하지 않습니다.
- 암호 형식 변경 전 독립 검토와 이전 형식 fixture 테스트를 추가합니다.

관련 문서: [백업 가이드](Backup-and-Restore.ko) · [현재 보안 기준](Security-Model.ko)

IndexedDB v4는 snapshot을 원자적으로 조정하기 위한 remote-stage를 추가합니다. 기존 암호문과 AAD는 유지합니다. 서명된 API 커서는 백업 v1에 숫자 0으로 기록하며, 복원 후 새 API·계정 바인딩으로 전체 snapshot을 받아 조정합니다.

## 백업 v2 인증과 전환

새 내보내기는 `miroven-encrypted-backup` version `2`를 사용한다. 기존 v1 필드에 `authentication: {"algorithm":"hmac-sha256","tag":"<base64>"}`를 추가한다. HMAC-SHA-256은 root의 `authentication` 속성만 제외한 전체 JSON을 인증한다. 기록·배열 순서·Outbox 삭제·revision·상태·내보낸 시각·커서·형식/버전·금고 봉투를 모두 포함한다. 정규화 바이트는 object key를 JavaScript 기본 문자열 정렬로 재귀 정렬한 compact ECMAScript JSON.stringify 결과의 UTF-8이다. 배열 순서는 유지하며 공백·object 속성 순서 변경은 검증에 영향을 주지 않는다. 파일 전체 암호화나 최신성 증명은 아니다.

32-byte raw Vault Key를 HKDF-SHA-256 입력으로 사용한다. salt는 봉투의 16-byte recoverySalt, info는 UTF-8 `private-journal:backup-auth:v2`, 출력은 256-bit HMAC 키다. 32-byte tag를 padding을 포함하는 표준 canonical Base64로 기록한다. 파생 키는 추출 불가이고 기존 기록·복구 키와 용도를 분리한다. 파생 후 임시 raw Vault Key 버퍼를 지운다. 가져올 때 복구 코드로 금고 봉투를 해제하고 operation 정규화나 금고 저장 전에 전체 manifest 인증을 확인한다. 기존 개별 기록 검증도 유지하며 복구 코드는 파일에 넣지 않는다.

호환성:

- v2 백업은 업데이트된 앱에서 복원한다. v1 전용 앱은 거부한다. 기존 IndexedDB·기록/sync 암호문·AAD·복구 코드는 유지하며 API 마이그레이션은 없다.
- 삭제 operation이 없는 신뢰할 수 있는 v1 파일은 사진과 미전송/충돌 upsert를 포함해 계속 가져올 수 있다. 최신 앱에서 다시 내보내 v2로 전환한다. v1 메타데이터는 인증되지 않으며 전환으로 과거의 무결성을 소급 보증할 수 없다.
- pending 또는 conflict 삭제가 하나라도 포함된 v1 파일은 금고에 쓰기 전에 거부한다. 원본 파일을 보관하고 원래 기기의 최신 앱에서 인증된 백업을 다시 내보낸다. 원래 기기를 사용할 수 없으면 원본을 보존하고 별도로 검토된 복구 절차를 사용한다. operation을 수동 삭제하거나 파일을 downgrade하지 않는다.
- v2 인증 태그를 지우고 버전을 v1로 바꿔도 인증되지 않은 삭제를 가져올 수 없다. 정상 v2 삭제와 충돌 상태는 그대로 왕복 보존한다.

복원·동기화 결과를 확인하기 전까지 원본을 보관한다.

### 독립 호환성 fixture

`backup-v2.json`은 동일한 합성 v1 fixture와 테스트 전용 복구 코드를 사용한다. 버전 2와 전체 manifest 인증 태그는 Python cryptography의 HKDF/AESGCM 및 Python hmac으로 독립 계산했다. HKDF info·salt·JSON 정규화·tag 인코딩의 구현 간 호환성을 확인하며 사용자 데이터나 운영 키는 포함하지 않는다.

## PIN 해제 키의 수명과 기존 금고

PIN 해제는 현재 문서 컨텍스트에만 적용한다. 새로고침·새 탭·다른 페이지 이동·브라우저 프로세스 재시작 후에는 PIN을 다시 입력한다. pagehide(bfcache 진입 포함)에서 현재 메모리 세션을 폐기하고 bfcache 복귀 시 잠금 상태를 다시 확인한다. 수동/유휴 잠금 및 PIN 변경은 BroadcastChannel, 불가능하면 storage 이벤트로 다른 참여 탭의 메모리와 복호화 화면을 정리한다. 키와 PIN은 전송하지 않는다. 두 알림 방식이 모두 불가능하면 다른 탭에 즉시 알릴 수 없으므로 각 탭이 별도로 잠겨야 한다. 한 탭을 열어도 다른 탭은 열리지 않으며, 진행 중인 느린 PIN 파생 작업은 이미 폐기한 세션을 복구할 수 없다.

IndexedDB 버전·store 이름·암호문·AAD·PIN 봉투·PBKDF2 매개변수·복구 코드·백업 형식은 유지한다. 중앙 키 접근자는 PIN 봉투가 있으면 구버전의 영구 `primary` 키를 무시한다. 기존 키는 올바른 PIN으로 봉투와 일치하는 것을 확인한 첫 해제 시 삭제하고 메모리 세션을 만든다. 불일치한 기존 금고에서 마지막 사용 가능한 키를 조용히 잃지 않기 위한 절차다. 첫 검증 전까지 구버전 키는 디스크에 남으므로 업데이트 후 PIN 해제를 한 번 완료한다. 키가 다르면 금고를 열지 않고 원본 브라우저 데이터와 복구 코드를 보존하여 복구하도록 안내하며 키를 삭제하지 않는다.

업데이트 후 구버전 탭을 모두 닫거나 다시 불러온다. 이미 실행 중인 구버전 JavaScript의 키 사용·저장을 소급 차단할 수는 없다. 업데이트된 앱은 구버전 저장 키로 PIN 입력을 우회하지 않는다. PIN 제거에는 올바른 PIN을 요구하며, 검증된 키의 영구 저장과 PIN 봉투 제거를 한 트랜잭션으로 처리해 PIN 없는 로컬 전용 금고를 재시작 후에도 사용할 수 있다. 복구/백업 가져오기는 기존 PIN 아래에 영구 키를 설치하지 않으며 빈 금고의 PIN을 먼저 제거해야 한다. 백업 내보내기는 해제된 메모리 키를 사용한다. 기록·초안·최근 검색어·사진·미전송 Outbox·충돌 데이터는 보존한다.

PIN은 여전히 오프라인 엔트로피가 제한된 편의 잠금이다. 변조된 클라이언트·브라우저, XSS, OS 메모리 검사, 이미 열린 탭에 대한 접근을 방어하는 변경은 아니다.

PIN이 설정된 금고를 새로 실행하면 잠금을 해제한 뒤 암호화된 초안을 복원한다. 복원이 완료된 후에만 자동 저장을 시작하므로 잠긴 세션의 빈 입력창이 저장된 초안을 덮어쓰거나 삭제하지 않는다.
