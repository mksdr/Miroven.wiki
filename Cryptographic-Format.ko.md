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
| backup | `miroven-encrypted-backup`, version `1` |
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

Web Crypto의 현재 키는 PIN wrapping을 위해 extractable한 `CryptoKey`로 생성·가져옵니다. 잠금 해제 중에는 이 키가 IndexedDB의 `device-keys/primary`에 존재하며, 잠그면 삭제되고 PIN envelope만 남습니다. 따라서 PIN은 기기·브라우저가 이미 장악된 상황을 방어하는 수단이 아닙니다.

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

## backup v1

파일명은 `miroven-YYYY-MM-DD.miroven-backup.json`, 최대 크기는 100 MiB입니다. `miroven-encrypted-backup` 형식만 가져올 수 있습니다.

백업 JSON에는 다음이 들어갑니다.

- Vault Key Envelope
- v3 encrypted local entries
- serialized sync outbox(사진 blob envelope 포함 가능)
- server cursor와 sync state

Recovery Code는 포함되지 않습니다. outer JSON 전체가 추가로 암호화되는 형식은 아니므로 format, export time, IDs, revision, sync state, ciphertext 크기 같은 메타데이터는 파일을 열면 보일 수 있습니다. 본문과 사진 내용, 데이터 키, Vault Key는 암호문/봉투 형태입니다.

import는 100 MiB, 최대 entry/outbox 각 100,000개, field type·buffer length·positive revision을 검사하고 Recovery Code로 envelope와 모든 entry/outbox를 복호 검증합니다. 기존 로컬 금고가 비어 있지 않으면 덮어쓰지 않습니다.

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
