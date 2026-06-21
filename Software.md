# ULS Software Blueprint — Full Rust + Columnar Architecture

---

## STACK KEPUTUSAN

**Language:** Rust (stable)
**Async Runtime:** Tokio
**Web Framework:** Axum
**Columnar Storage:** Apache Arrow (arrow2 atau arrow-rs)
**Database:** Apache Arrow + Parquet untuk audit, PostgreSQL untuk state
**Serialization:** Apache Arrow IPC / FlatBuffers
**Crypto:** RustCrypto (p256, ed25519-dalek, sha2, hmac, aes-gcm)
**NFC Protocol:** Custom over ISO 14443 / ISO 7816
**TLS:** rustls
**gRPC:** tonic
**Queue:** Custom in-memory + persistent Apache Arrow
**Observability:** tracing + opentelemetry

---

## PRINSIP ARSITEKTUR SOFTWARE

- Zero heap allocation di hot path transaksi
- Columnar layout untuk semua batch processing dan audit
- Row layout hanya untuk state aktif (session, device)
- No ORM — query langsung ke PostgreSQL via sqlx
- No shared mutable state — semua via message passing (tokio channels)
- Trust Core adalah pure function: input → verification result
- Semua side effect (audit, revocation) diproses async
- Semua perangkat keras dimodelkan sebagai immutable identity

---

## STRUKTUR WORKSPACE

```
uls-workspace/
├── Cargo.toml                  # workspace root
│
├── crates/
│   ├── uls-core/               # domain model & trust logic
│   ├── uls-crypto/             # semua operasi kriptografi
│   ├── uls-protocol/           # ULP message types
│   ├── uls-columnar/           # Arrow schema & batch ops
│   ├── uls-storage/            # persistence layer
│   ├── uls-session/            # session management
│   ├── uls-audit/              # audit engine
│   ├── uls-revocation/         # revocation engine
│   ├── uls-reader-gateway/     # Reader ↔ ULS API
│   ├── uls-partner-gateway/    # ULS ↔ Partner API
│   ├── uls-mobile-api/         # Mobile App API
│   ├── uls-supply-chain/       # supply chain tracking
│   ├── uls-cert-authority/     # certificate management
│   └── uls-cli/                # admin tooling
```

---

## WORKSPACE Cargo.toml

```toml
[workspace]
members = [
    "crates/uls-core",
    "crates/uls-crypto",
    "crates/uls-protocol",
    "crates/uls-columnar",
    "crates/uls-storage",
    "crates/uls-session",
    "crates/uls-audit",
    "crates/uls-revocation",
    "crates/uls-reader-gateway",
    "crates/uls-partner-gateway",
    "crates/uls-mobile-api",
    "crates/uls-supply-chain",
    "crates/uls-cert-authority",
    "crates/uls-cli",
]
resolver = "2"

[workspace.dependencies]
tokio          = { version = "1", features = ["full"] }
axum           = { version = "0.7" }
tonic          = { version = "0.11" }
sqlx           = { version = "0.7", features = ["postgres", "runtime-tokio-rustls", "uuid", "chrono"] }
arrow          = { version = "51", features = ["ipc"] }
parquet        = { version = "51" }
ed25519-dalek  = { version = "2" }
p256           = { version = "0.13" }
sha2           = { version = "0.10" }
hmac           = { version = "0.12" }
aes-gcm        = { version = "0.10" }
rand           = { version = "0.8" }
uuid           = { version = "1", features = ["v4"] }
chrono         = { version = "0.4" }
serde          = { version = "1", features = ["derive"] }
serde_json     = { version = "1" }
rustls         = { version = "0.23" }
tracing        = { version = "0.1" }
tracing-subscriber = { version = "0.3" }
thiserror      = { version = "1" }
anyhow         = { version = "1" }
bytes          = { version = "1" }
```

---

## CRATE: uls-core

Domain model. Pure Rust. Tidak ada IO.

```rust
// crates/uls-core/src/lib.rs

pub mod band;
pub mod reader;
pub mod merchant;
pub mod session;
pub mod trust;
pub mod error;
pub mod types;
```

```rust
// crates/uls-core/src/types.rs

use uuid::Uuid;

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct BandId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct ReaderId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct MerchantId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct SessionId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct CertId(pub Uuid);

#[derive(Debug, Clone, PartialEq, Eq, Hash)]
pub struct AuditId(pub Uuid);

#[derive(Debug, Clone)]
pub struct Nonce(pub [u8; 32]);

#[derive(Debug, Clone)]
pub struct Challenge(pub [u8; 32]);

#[derive(Debug, Clone)]
pub struct Signature(pub Vec<u8>);

#[derive(Debug, Clone)]
pub struct PublicKey(pub Vec<u8>);

#[derive(Debug, Clone)]
pub struct Certificate(pub Vec<u8>);

impl Nonce {
    pub fn generate() -> Self {
        use rand::RngCore;
        let mut bytes = [0u8; 32];
        rand::thread_rng().fill_bytes(&mut bytes);
        Self(bytes)
    }
}

impl Challenge {
    pub fn generate() -> Self {
        use rand::RngCore;
        let mut bytes = [0u8; 32];
        rand::thread_rng().fill_bytes(&mut bytes);
        Self(bytes)
    }
}
```

```rust
// crates/uls-core/src/band.rs

use crate::types::*;
use chrono::{DateTime, Utc};

#[derive(Debug, Clone)]
pub struct Band {
    pub band_id:          BandId,
    pub certificate:      Certificate,
    pub public_key:       PublicKey,
    pub hardware_version: String,
    pub firmware_version: String,
    pub status:           BandStatus,
    pub issued_at:        DateTime<Utc>,
    pub merchant_id:      MerchantId,
}

#[derive(Debug, Clone, PartialEq)]
pub enum BandStatus {
    Active,
    Revoked,
    Blocked,
    Lost,
}

impl Band {
    pub fn is_valid(&self) -> bool {
        self.status == BandStatus::Active
    }
}
```

```rust
// crates/uls-core/src/reader.rs

use crate::types::*;
use chrono::{DateTime, Utc};

#[derive(Debug, Clone)]
pub struct Reader {
    pub reader_id:        ReaderId,
    pub merchant_id:      MerchantId,
    pub certificate:      Certificate,
    pub public_key:       PublicKey,
    pub firmware_version: String,
    pub status:           ReaderStatus,
    pub registered_at:    DateTime<Utc>,
}

#[derive(Debug, Clone, PartialEq)]
pub enum ReaderStatus {
    Active,
    Revoked,
    Blocked,
}

impl Reader {
    pub fn is_valid(&self) -> bool {
        self.status == ReaderStatus::Active
    }
}
```

```rust
// crates/uls-core/src/merchant.rs

use crate::types::*;
use chrono::{DateTime, Utc};

#[derive(Debug, Clone)]
pub struct Merchant {
    pub merchant_id:   MerchantId,
    pub certificate:   Certificate,
    pub public_key:    PublicKey,
    pub status:        MerchantStatus,
    pub registered_at: DateTime<Utc>,
}

#[derive(Debug, Clone, PartialEq)]
pub enum MerchantStatus {
    Active,
    Revoked,
    Suspended,
}

impl Merchant {
    pub fn is_valid(&self) -> bool {
        self.status == MerchantStatus::Active
    }
}
```

```rust
// crates/uls-core/src/session.rs

use crate::types::*;
use chrono::{DateTime, Utc};

#[derive(Debug, Clone)]
pub struct Session {
    pub session_id:  SessionId,
    pub band_id:     BandId,
    pub device_id:   String,
    pub user_ref:    String,      // opaque reference, bukan data pribadi
    pub created_at:  DateTime<Utc>,
    pub expires_at:  DateTime<Utc>,
    pub status:      SessionStatus,
}

#[derive(Debug, Clone, PartialEq)]
pub enum SessionStatus {
    Active,
    Expired,
    Revoked,
}

impl Session {
    pub fn is_active(&self) -> bool {
        self.status == SessionStatus::Active
            && self.expires_at > Utc::now()
    }
}

#[derive(Debug, Clone, Copy)]
pub enum SessionDuration {
    OneHour,
    TwoHours,
    FourHours,
    EightHours,
    TwentyFourHours,
}

impl SessionDuration {
    pub fn to_seconds(&self) -> i64 {
        match self {
            Self::OneHour         => 3600,
            Self::TwoHours        => 7200,
            Self::FourHours       => 14400,
            Self::EightHours      => 28800,
            Self::TwentyFourHours => 86400,
        }
    }
}
```

```rust
// crates/uls-core/src/trust.rs

use crate::types::*;

#[derive(Debug, Clone)]
pub struct TrustRequest {
    pub protocol_version: ProtocolVersion,
    pub band_id:          BandId,
    pub reader_id:        ReaderId,
    pub merchant_id:      MerchantId,
    pub session_id:       SessionId,
    pub challenge_id:     Challenge,
    pub nonce:            Nonce,
    pub timestamp:        i64,      // unix epoch millis
    pub signature:        Signature,
    pub firmware_version: String,
}

#[derive(Debug, Clone, PartialEq)]
pub struct ProtocolVersion {
    pub major: u8,
    pub minor: u8,
}

impl ProtocolVersion {
    pub const CURRENT: Self = Self { major: 1, minor: 0 };

    pub fn is_compatible(&self) -> bool {
        self.major == Self::CURRENT.major
    }
}

#[derive(Debug, Clone, PartialEq)]
pub enum TrustAssertion {
    Valid,
    Invalid,
    Blocked,
    Revoked,
    SessionExpired,
    UnknownBand,
    UnknownReader,
    UnknownMerchant,
    InvalidSignature,
    NonceReused,
    TimestampInvalid,
    ProtocolIncompatible,
    InternalError,
}

impl TrustAssertion {
    pub fn error_code(&self) -> u16 {
        match self {
            Self::Valid                => 1000,
            Self::InvalidSignature     => 1001,
            Self::SessionExpired       => 1002,
            Self::UnknownBand          => 1003,
            Self::UnknownReader        => 1004,
            Self::UnknownMerchant      => 1005,
            Self::Revoked              => 1006,
            Self::NonceReused          => 1008,
            Self::TimestampInvalid     => 1009,
            Self::Blocked              => 1010,
            Self::Invalid              => 1001,
            Self::ProtocolIncompatible => 1010,
            Self::InternalError        => 1011,
        }
    }

    pub fn is_valid(&self) -> bool {
        *self == Self::Valid
    }
}
```

```rust
// crates/uls-core/src/error.rs

use thiserror::Error;

#[derive(Debug, Error)]
pub enum UlsError {
    #[error("invalid signature")]
    InvalidSignature,
    #[error("session expired")]
    SessionExpired,
    #[error("nonce reused")]
    NonceReused,
    #[error("timestamp out of range")]
    TimestampInvalid,
    #[error("unknown device: {0}")]
    UnknownDevice(String),
    #[error("revoked device: {0}")]
    RevokedDevice(String),
    #[error("protocol incompatible")]
    ProtocolIncompatible,
    #[error("storage error: {0}")]
    Storage(String),
    #[error("crypto error: {0}")]
    Crypto(String),
    #[error("internal error: {0}")]
    Internal(String),
}
```

---

## CRATE: uls-crypto

```rust
// crates/uls-crypto/src/lib.rs

pub mod signature;
pub mod certificate;
pub mod nonce_store;
pub mod challenge;
pub mod encryption;
```

```rust
// crates/uls-crypto/src/signature.rs

use ed25519_dalek::{Verifier, VerifyingKey, Signature};
use uls_core::error::UlsError;

pub fn verify_ed25519(
    public_key_bytes: &[u8],
    message:          &[u8],
    signature_bytes:  &[u8],
) -> Result<(), UlsError> {
    let key = VerifyingKey::from_bytes(
        public_key_bytes.try_into()
            .map_err(|_| UlsError::Crypto("invalid public key length".into()))?
    ).map_err(|e| UlsError::Crypto(e.to_string()))?;

    let sig = Signature::from_bytes(
        signature_bytes.try_into()
            .map_err(|_| UlsError::Crypto("invalid signature length".into()))?
    );

    key.verify(message, &sig)
        .map_err(|_| UlsError::InvalidSignature)
}

pub fn build_signing_payload(
    band_id:    &[u8],
    reader_id:  &[u8],
    nonce:      &[u8],
    timestamp:  i64,
    challenge:  &[u8],
) -> Vec<u8> {
    let mut payload = Vec::with_capacity(
        band_id.len() + reader_id.len() + nonce.len() + 8 + challenge.len()
    );
    payload.extend_from_slice(band_id);
    payload.extend_from_slice(reader_id);
    payload.extend_from_slice(nonce);
    payload.extend_from_slice(&timestamp.to_be_bytes());
    payload.extend_from_slice(challenge);
    payload
}
```

```rust
// crates/uls-crypto/src/nonce_store.rs

// In-memory nonce store dengan TTL
// Production: ganti dengan Redis atau distributed store

use std::collections::HashMap;
use std::sync::Arc;
use tokio::sync::Mutex;
use chrono::{DateTime, Utc, Duration};

#[derive(Clone)]
pub struct NonceStore {
    inner: Arc<Mutex<HashMap<[u8; 32], DateTime<Utc>>>>,
    ttl:   Duration,
}

impl NonceStore {
    pub fn new(ttl_seconds: i64) -> Self {
        Self {
            inner: Arc::new(Mutex::new(HashMap::new())),
            ttl:   Duration::seconds(ttl_seconds),
        }
    }

    pub async fn check_and_insert(&self, nonce: [u8; 32]) -> bool {
        let mut map = self.inner.lock().await;
        let now = Utc::now();

        // cleanup expired
        map.retain(|_, inserted_at| now - *inserted_at < self.ttl);

        if map.contains_key(&nonce) {
            return false; // nonce reused
        }

        map.insert(nonce, now);
        true
    }
}
```

```rust
// crates/uls-crypto/src/certificate.rs

use uls_core::types::Certificate;
use uls_core::error::UlsError;

pub struct CertValidator;

impl CertValidator {
    pub fn validate(cert: &Certificate) -> Result<(), UlsError> {
        // 1. parse DER/PEM
        // 2. cek expiry
        // 3. cek chain ke ULS Root CA
        // 4. cek revocation status
        // implementasi lengkap menggunakan rustls / webpki
        if cert.0.is_empty() {
            return Err(UlsError::Crypto("empty certificate".into()));
        }
        Ok(())
    }
}
```

---

## CRATE: uls-columnar

Semua schema Arrow dan batch operations.

```rust
// crates/uls-columnar/src/lib.rs

pub mod audit_schema;
pub mod supply_chain_schema;
pub mod batch_writer;
pub mod parquet_sink;
```

```rust
// crates/uls-columnar/src/audit_schema.rs

use arrow::array::*;
use arrow::datatypes::*;
use arrow::record_batch::RecordBatch;
use std::sync::Arc;

pub fn audit_schema() -> Schema {
    Schema::new(vec![
        Field::new("audit_id",        DataType::Utf8,  false),
        Field::new("timestamp",       DataType::Int64, false),
        Field::new("band_id",         DataType::Utf8,  false),
        Field::new("reader_id",       DataType::Utf8,  false),
        Field::new("merchant_id",     DataType::Utf8,  false),
        Field::new("protocol_version",DataType::Utf8,  false),
        Field::new("result",          DataType::Utf8,  false),
        Field::new("error_code",      DataType::UInt16,false),
        Field::new("signature",       DataType::Utf8,  false),
    ])
}

pub struct AuditRecord {
    pub audit_id:         String,
    pub timestamp:        i64,
    pub band_id:          String,
    pub reader_id:        String,
    pub merchant_id:      String,
    pub protocol_version: String,
    pub result:           String,
    pub error_code:       u16,
    pub signature:        String,
}

pub struct AuditBatch {
    audit_ids:         Vec<String>,
    timestamps:        Vec<i64>,
    band_ids:          Vec<String>,
    reader_ids:        Vec<String>,
    merchant_ids:      Vec<String>,
    protocol_versions: Vec<String>,
    results:           Vec<String>,
    error_codes:       Vec<u16>,
    signatures:        Vec<String>,
}

impl AuditBatch {
    pub fn new() -> Self {
        Self {
            audit_ids:         Vec::new(),
            timestamps:        Vec::new(),
            band_ids:          Vec::new(),
            reader_ids:        Vec::new(),
            merchant_ids:      Vec::new(),
            protocol_versions: Vec::new(),
            results:           Vec::new(),
            error_codes:       Vec::new(),
            signatures:        Vec::new(),
        }
    }

    pub fn push(&mut self, r: AuditRecord) {
        self.audit_ids.push(r.audit_id);
        self.timestamps.push(r.timestamp);
        self.band_ids.push(r.band_id);
        self.reader_ids.push(r.reader_id);
        self.merchant_ids.push(r.merchant_id);
        self.protocol_versions.push(r.protocol_version);
        self.results.push(r.result);
        self.error_codes.push(r.error_code);
        self.signatures.push(r.signature);
    }

    pub fn len(&self) -> usize {
        self.audit_ids.len()
    }

    pub fn into_record_batch(self) -> RecordBatch {
        let schema = Arc::new(audit_schema());
        RecordBatch::try_new(
            schema,
            vec![
                Arc::new(StringArray::from(self.audit_ids)),
                Arc::new(Int64Array::from(self.timestamps)),
                Arc::new(StringArray::from(self.band_ids)),
                Arc::new(StringArray::from(self.reader_ids)),
                Arc::new(StringArray::from(self.merchant_ids)),
                Arc::new(StringArray::from(self.protocol_versions)),
                Arc::new(StringArray::from(self.results)),
                Arc::new(UInt16Array::from(self.error_codes)),
                Arc::new(StringArray::from(self.signatures)),
            ],
        ).expect("audit record batch construction failed")
    }
}
```

```rust
// crates/uls-columnar/src/supply_chain_schema.rs

use arrow::array::*;
use arrow::datatypes::*;
use arrow::record_batch::RecordBatch;
use std::sync::Arc;

pub fn supply_chain_schema() -> Schema {
    Schema::new(vec![
        Field::new("record_id",    DataType::Utf8,  false),
        Field::new("device_id",    DataType::Utf8,  false),
        Field::new("device_type",  DataType::Utf8,  false),
        Field::new("from_node",    DataType::Utf8,  false),
        Field::new("to_node",      DataType::Utf8,  false),
        Field::new("timestamp",    DataType::Int64, false),
        Field::new("location",     DataType::Utf8,  true),
        Field::new("operator",     DataType::Utf8,  false),
        Field::new("signature",    DataType::Utf8,  false),
    ])
}
```

```rust
// crates/uls-columnar/src/parquet_sink.rs

use arrow::record_batch::RecordBatch;
use parquet::arrow::ArrowWriter;
use parquet::file::properties::WriterProperties;
use std::fs::File;
use std::path::Path;

pub fn write_parquet(batch: RecordBatch, path: &Path) -> anyhow::Result<()> {
    let file  = File::create(path)?;
    let props = WriterProperties::builder()
        .set_compression(parquet::basic::Compression::SNAPPY)
        .build();

    let mut writer = ArrowWriter::try_new(file, batch.schema(), Some(props))?;
    writer.write(&batch)?;
    writer.close()?;
    Ok(())
}
```

---

## CRATE: uls-storage

```rust
// crates/uls-storage/src/lib.rs

pub mod band_store;
pub mod reader_store;
pub mod merchant_store;
pub mod session_store;
pub mod revocation_store;
pub mod cert_store;
```

```rust
// crates/uls-storage/src/band_store.rs

use sqlx::PgPool;
use uls_core::band::{Band, BandStatus};
use uls_core::types::{BandId, MerchantId, Certificate, PublicKey};
use uls_core::error::UlsError;
use chrono::Utc;

pub struct BandStore {
    pool: PgPool,
}

impl BandStore {
    pub fn new(pool: PgPool) -> Self {
        Self { pool }
    }

    pub async fn get(&self, band_id: &BandId) -> Result<Option<Band>, UlsError> {
        let row = sqlx::query!(
            r#"
            SELECT
                band_id,
                certificate,
                public_key,
                hardware_version,
                firmware_version,
                status,
                issued_at,
                merchant_id
            FROM bands
            WHERE band_id = $1
            "#,
            band_id.0
        )
        .fetch_optional(&self.pool)
        .await
        .map_err(|e| UlsError::Storage(e.to_string()))?;

        Ok(row.map(|r| Band {
            band_id:          BandId(r.band_id),
            certificate:      Certificate(r.certificate),
            public_key:       PublicKey(r.public_key),
            hardware_version: r.hardware_version,
            firmware_version: r.firmware_version,
            status:           match r.status.as_str() {
                "active"  => BandStatus::Active,
                "revoked" => BandStatus::Revoked,
                "blocked" => BandStatus::Blocked,
                "lost"    => BandStatus::Lost,
                _         => BandStatus::Blocked,
            },
            issued_at:   r.issued_at,
            merchant_id: MerchantId(r.merchant_id),
        }))
    }

    pub async fn revoke(&self, band_id: &BandId) -> Result<(), UlsError> {
        sqlx::query!(
            "UPDATE bands SET status = 'revoked', revoked_at = $1 WHERE band_id = $2",
            Utc::now(),
            band_id.0
        )
        .execute(&self.pool)
        .await
        .map_err(|e| UlsError::Storage(e.to_string()))?;
        Ok(())
    }
}
```

```rust
// crates/uls-storage/src/session_store.rs

use sqlx::PgPool;
use uls_core::session::{Session, SessionStatus};
use uls_core::types::{SessionId, BandId};
use uls_core::error::UlsError;

pub struct SessionStore {
    pool: PgPool,
}

impl SessionStore {
    pub fn new(pool: PgPool) -> Self {
        Self { pool }
    }

    pub async fn get(&self, session_id: &SessionId) -> Result<Option<Session>, UlsError> {
        let row = sqlx::query!(
            r#"
            SELECT
                session_id,
                band_id,
                device_id,
                user_ref,
                created_at,
                expires_at,
                status
            FROM sessions
            WHERE session_id = $1
            "#,
            session_id.0
        )
        .fetch_optional(&self.pool)
        .await
        .map_err(|e| UlsError::Storage(e.to_string()))?;

        Ok(row.map(|r| Session {
            session_id: SessionId(r.session_id),
            band_id:    BandId(r.band_id),
            device_id:  r.device_id,
            user_ref:   r.user_ref,
            created_at: r.created_at,
            expires_at: r.expires_at,
            status:     match r.status.as_str() {
                "active"  => SessionStatus::Active,
                "expired" => SessionStatus::Expired,
                _         => SessionStatus::Revoked,
            },
        }))
    }

    pub async fn get_active_by_band(
        &self,
        band_id: &BandId,
    ) -> Result<Option<Session>, UlsError> {
        let row = sqlx::query!(
            r#"
            SELECT
                session_id, band_id, device_id, user_ref,
                created_at, expires_at, status
            FROM sessions
            WHERE band_id = $1
              AND status = 'active'
              AND expires_at > NOW()
            ORDER BY created_at DESC
            LIMIT 1
            "#,
            band_id.0
        )
        .fetch_optional(&self.pool)
        .await
        .map_err(|e| UlsError::Storage(e.to_string()))?;

        Ok(row.map(|r| Session {
            session_id: SessionId(r.session_id),
            band_id:    BandId(r.band_id),
            device_id:  r.device_id,
            user_ref:   r.user_ref,
            created_at: r.created_at,
            expires_at: r.expires_at,
            status:     SessionStatus::Active,
        }))
    }
}
```

```rust
// crates/uls-storage/src/revocation_store.rs

// Fast revocation check menggunakan in-memory bloom filter
// + PostgreSQL sebagai source of truth

use sqlx::PgPool;
use uls_core::types::{BandId, ReaderId, MerchantId};
use uls_core::error::UlsError;

pub struct RevocationStore {
    pool: PgPool,
}

impl RevocationStore {
    pub fn new(pool: PgPool) -> Self {
        Self { pool }
    }

    pub async fn is_band_revoked(&self, band_id: &BandId) -> Result<bool, UlsError> {
        let row = sqlx::query!(
            "SELECT 1 as exists FROM bands WHERE band_id = $1 AND status = 'revoked'",
            band_id.0
        )
        .fetch_optional(&self.pool)
        .await
        .map_err(|e| UlsError::Storage(e.to_string()))?;
        Ok(row.is_some())
    }

    pub async fn is_reader_revoked(&self, reader_id: &ReaderId) -> Result<bool, UlsError> {
        let row = sqlx::query!(
            "SELECT 1 as exists FROM readers WHERE reader_id = $1 AND status = 'revoked'",
            reader_id.0
        )
        .fetch_optional(&self.pool)
        .await
        .map_err(|e| UlsError::Storage(e.to_string()))?;
        Ok(row.is_some())
    }

    pub async fn is_merchant_revoked(
        &self,
        merchant_id: &MerchantId,
    ) -> Result<bool, UlsError> {
        let row = sqlx::query!(
            "SELECT 1 as exists FROM merchants WHERE merchant_id = $1 AND status = 'revoked'",
            merchant_id.0
        )
        .fetch_optional(&self.pool)
        .await
        .map_err(|e| UlsError::Storage(e.to_string()))?;
        Ok(row.is_some())
    }
}
```

---

## CRATE: uls-audit

```rust
// crates/uls-audit/src/lib.rs

use tokio::sync::mpsc;
use uls_columnar::audit_schema::{AuditBatch, AuditRecord};
use uls_columnar::parquet_sink::write_parquet;
use uls_core::types::AuditId;
use chrono::Utc;
use std::path::PathBuf;
use uuid::Uuid;

pub struct AuditEvent {
    pub band_id:          String,
    pub reader_id:        String,
    pub merchant_id:      String,
    pub protocol_version: String,
    pub result:           String,
    pub error_code:       u16,
    pub signature:        String,
}

pub struct AuditEngine {
    sender: mpsc::Sender<AuditEvent>,
}

impl AuditEngine {
    pub fn new(output_dir: PathBuf, batch_size: usize) -> Self {
        let (tx, rx) = mpsc::channel::<AuditEvent>(10_000);
        tokio::spawn(audit_worker(rx, output_dir, batch_size));
        Self { sender: tx }
    }

    pub async fn record(&self, event: AuditEvent) {
        // fire and forget — tidak blocking transaksi
        let _ = self.sender.send(event).await;
    }
}

async fn audit_worker(
    mut rx:         mpsc::Receiver<AuditEvent>,
    output_dir:     PathBuf,
    batch_size:     usize,
) {
    let mut batch = AuditBatch::new();

    while let Some(event) = rx.recv().await {
        batch.push(AuditRecord {
            audit_id:         Uuid::new_v4().to_string(),
            timestamp:        Utc::now().timestamp_millis(),
            band_id:          event.band_id,
            reader_id:        event.reader_id,
            merchant_id:      event.merchant_id,
            protocol_version: event.protocol_version,
            result:           event.result,
            error_code:       event.error_code,
            signature:        event.signature,
        });

        if batch.len() >= batch_size {
            let filename = format!(
                "{}/audit_{}.parquet",
                output_dir.display(),
                Utc::now().timestamp_millis()
            );
            let record_batch = batch.into_record_batch();
            let _ = write_parquet(record_batch, std::path::Path::new(&filename));
            batch = AuditBatch::new();
        }
    }
}
```

---

## CRATE: uls-session (Trust Engine Logic)

```rust
// crates/uls-session/src/trust_engine.rs

use uls_core::trust::{TrustRequest, TrustAssertion};
use uls_crypto::signature::{verify_ed25519, build_signing_payload};
use uls_crypto::nonce_store::NonceStore;
use uls_storage::band_store::BandStore;
use uls_storage::reader_store::ReaderStore;
use uls_storage::merchant_store::MerchantStore;
use uls_storage::session_store::SessionStore;
use uls_storage::revocation_store::RevocationStore;
use chrono::Utc;

const TIMESTAMP_TOLERANCE_MS: i64 = 30_000; // 30 detik

pub struct TrustEngine {
    bands:      BandStore,
    readers:    ReaderStore,
    merchants:  MerchantStore,
    sessions:   SessionStore,
    revocation: RevocationStore,
    nonces:     NonceStore,
}

impl TrustEngine {
    pub fn new(
        bands:      BandStore,
        readers:    ReaderStore,
        merchants:  MerchantStore,
        sessions:   SessionStore,
        revocation: RevocationStore,
    ) -> Self {
        Self {
            bands,
            readers,
            merchants,
            sessions,
            revocation,
            nonces: NonceStore::new(300), // 5 menit TTL
        }
    }

    pub async fn verify(&self, req: &TrustRequest) -> TrustAssertion {
        // 1. Protocol version
        if !req.protocol_version.is_compatible() {
            return TrustAssertion::ProtocolIncompatible;
        }

        // 2. Timestamp
        let now_ms = Utc::now().timestamp_millis();
        if (now_ms - req.timestamp).abs() > TIMESTAMP_TOLERANCE_MS {
            return TrustAssertion::TimestampInvalid;
        }

        // 3. Nonce
        let nonce_ok = self.nonces
            .check_and_insert(req.nonce.0)
            .await;
        if !nonce_ok {
            return TrustAssertion::NonceReused;
        }

        // 4. Merchant
        let merchant = match self.merchants.get(&req.merchant_id).await {
            Ok(Some(m)) => m,
            Ok(None)    => return TrustAssertion::UnknownMerchant,
            Err(_)      => return TrustAssertion::InternalError,
        };
        if !merchant.is_valid() {
            return TrustAssertion::Revoked;
        }

        // 5. Reader
        let reader = match self.readers.get(&req.reader_id).await {
            Ok(Some(r)) => r,
            Ok(None)    => return TrustAssertion::UnknownReader,
            Err(_)      => return TrustAssertion::InternalError,
        };
        if !reader.is_valid() {
            return TrustAssertion::Revoked;
        }
        if reader.merchant_id != req.merchant_id {
            return TrustAssertion::Invalid;
        }

        // 6. Band
        let band = match self.bands.get(&req.band_id).await {
            Ok(Some(b)) => b,
            Ok(None)    => return TrustAssertion::UnknownBand,
            Err(_)      => return TrustAssertion::InternalError,
        };
        if !band.is_valid() {
            return TrustAssertion::Revoked;
        }

        // 7. Session
        let session = match self.sessions
            .get_active_by_band(&req.band_id)
            .await
        {
            Ok(Some(s)) => s,
            Ok(None)    => return TrustAssertion::SessionExpired,
            Err(_)      => return TrustAssertion::InternalError,
        };
        if !session.is_active() {
            return TrustAssertion::SessionExpired;
        }

        // 8. Signature
        let payload = build_signing_payload(
            req.band_id.0.as_bytes(),
            req.reader_id.0.as_bytes(),
            &req.nonce.0,
            req.timestamp,
            &req.challenge_id.0,
        );
        if verify_ed25519(&band.public_key.0, &payload, &req.signature.0).is_err() {
            return TrustAssertion::InvalidSignature;
        }

        TrustAssertion::Valid
    }
}
```

---

## CRATE: uls-reader-gateway

HTTP/gRPC endpoint yang Reader panggil.

```rust
// crates/uls-reader-gateway/src/main.rs

use axum::{Router, routing::post, extract::State, Json};
use std::sync::Arc;
use uls_session::trust_engine::TrustEngine;
use uls_audit::AuditEngine;

mod handlers;
mod dto;

#[derive(Clone)]
pub struct AppState {
    pub trust_engine: Arc<TrustEngine>,
    pub audit_engine: Arc<AuditEngine>,
}

#[tokio::main]
async fn main() {
    let state = AppState {
        trust_engine: Arc::new(build_trust_engine().await),
        audit_engine: Arc::new(AuditEngine::new(
            std::path::PathBuf::from("/data/audit"),
            1000,
        )),
    };

    let app = Router::new()
        .route("/v1/trust/verify", post(handlers::verify_trust))
        .with_state(state);

    let listener = tokio::net::TcpListener::bind("0.0.0.0:8080").await.unwrap();
    axum::serve(listener, app).await.unwrap();
}

async fn build_trust_engine() -> TrustEngine {
    // setup pool, stores, engine
    todo!()
}
```

```rust
// crates/uls-reader-gateway/src/dto.rs

use serde::{Deserialize, Serialize};

#[derive(Debug, Deserialize)]
pub struct TrustRequestDto {
    pub protocol_version: String,
    pub band_id:          String,
    pub reader_id:        String,
    pub merchant_id:      String,
    pub session_id:       String,
    pub challenge_id:     String,
    pub nonce:            String,   // hex
    pub timestamp:        i64,
    pub signature:        String,   // hex
    pub firmware_version: String,
}

#[derive(Debug, Serialize)]
pub struct TrustResponseDto {
    pub result:     String,
    pub error_code: u16,
    pub audit_ref:  String,
}
```

```rust
// crates/uls-reader-gateway/src/handlers.rs

use axum::{extract::State, Json};
use crate::{AppState, dto::{TrustRequestDto, TrustResponseDto}};
use uls_core::trust::{TrustRequest, TrustAssertion, ProtocolVersion};
use uls_core::types::*;
use uls_audit::AuditEvent;
use uuid::Uuid;

pub async fn verify_trust(
    State(state): State<AppState>,
    Json(dto): Json<TrustRequestDto>,
) -> Json<TrustResponseDto> {

    let req = map_dto_to_domain(&dto);
    let assertion = state.trust_engine.verify(&req).await;

    let audit_ref = Uuid::new_v4().to_string();

    state.audit_engine.record(AuditEvent {
        band_id:          dto.band_id.clone(),
        reader_id:        dto.reader_id.clone(),
        merchant_id:      dto.merchant_id.clone(),
        protocol_version: dto.protocol_version.clone(),
        result:           format!("{:?}", assertion),
        error_code:       assertion.error_code(),
        signature:        audit_ref.clone(),
    }).await;

    Json(TrustResponseDto {
        result:     format!("{:?}", assertion),
        error_code: assertion.error_code(),
        audit_ref,
    })
}

fn map_dto_to_domain(dto: &TrustRequestDto) -> TrustRequest {
    let parts: Vec<&str> = dto.protocol_version.split('.').collect();
    let major = parts.get(0).and_then(|v| v.parse().ok()).unwrap_or(0);
    let minor = parts.get(1).and_then(|v| v.parse().ok()).unwrap_or(0);

    let nonce_bytes = hex::decode(&dto.nonce).unwrap_or_default();
    let sig_bytes   = hex::decode(&dto.signature).unwrap_or_default();
    let challenge_bytes = hex::decode(&dto.challenge_id).unwrap_or_default();

    let mut nonce = [0u8; 32];
    nonce.copy_from_slice(&nonce_bytes[..32.min(nonce_bytes.len())]);

    let mut challenge = [0u8; 32];
    challenge.copy_from_slice(&challenge_bytes[..32.min(challenge_bytes.len())]);

    TrustRequest {
        protocol_version: ProtocolVersion { major, minor },
        band_id:          BandId(dto.band_id.parse().unwrap()),
        reader_id:        ReaderId(dto.reader_id.parse().unwrap()),
        merchant_id:      MerchantId(dto.merchant_id.parse().unwrap()),
        session_id:       SessionId(dto.session_id.parse().unwrap()),
        challenge_id:     Challenge(challenge),
        nonce:            Nonce(nonce),
        timestamp:        dto.timestamp,
        signature:        Signature(sig_bytes),
        firmware_version: dto.firmware_version.clone(),
    }
}
```

---

## DATABASE SCHEMA (PostgreSQL)

```sql
-- bands
CREATE TABLE bands (
    band_id          UUID PRIMARY KEY,
    certificate      BYTEA        NOT NULL,
    public_key       BYTEA        NOT NULL,
    hardware_version TEXT         NOT NULL,
    firmware_version TEXT         NOT NULL,
    status           TEXT         NOT NULL DEFAULT 'active',
    issued_at        TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    revoked_at       TIMESTAMPTZ,
    merchant_id      UUID         NOT NULL,
    CONSTRAINT bands_status_check
        CHECK (status IN ('active','revoked','blocked','lost'))
);

-- readers
CREATE TABLE readers (
    reader_id        UUID PRIMARY KEY,
    merchant_id      UUID         NOT NULL,
    certificate      BYTEA        NOT NULL,
    public_key       BYTEA        NOT NULL,
    firmware_version TEXT         NOT NULL,
    status           TEXT         NOT NULL DEFAULT 'active',
    registered_at    TIMESTAMPTZ  NOT NULL DEFAULT NOW(),
    revoked_at       TIMESTAMPTZ,
    CONSTRAINT readers_status_check
        CHECK (status IN ('active','revoked','blocked'))
);

-- merchants
CREATE TABLE merchants (
    merchant_id   UUID PRIMARY KEY,
    certificate   BYTEA       NOT NULL,
    public_key    BYTEA       NOT NULL,
    status        TEXT        NOT NULL DEFAULT 'active',
    registered_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    revoked_at    TIMESTAMPTZ,
    CONSTRAINT merchants_status_check
        CHECK (status IN ('active','revoked','suspended'))
);

-- sessions
CREATE TABLE sessions (
    session_id UUID PRIMARY KEY,
    band_id    UUID        NOT NULL REFERENCES bands(band_id),
    device_id  TEXT        NOT NULL,
    user_ref   TEXT        NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    expires_at TIMESTAMPTZ NOT NULL,
    status     TEXT        NOT NULL DEFAULT 'active',
    CONSTRAINT sessions_status_check
        CHECK (status IN ('active','expired','revoked'))
);
CREATE INDEX idx_sessions_band_active
    ON sessions(band_id, status, expires_at);

-- supply chain
CREATE TABLE supply_chain_records (
    record_id   UUID PRIMARY KEY,
    device_id   UUID        NOT NULL,
    device_type TEXT        NOT NULL,
    from_node   TEXT        NOT NULL,
    to_node     TEXT        NOT NULL,
    timestamp   TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    location    TEXT,
    operator    TEXT        NOT NULL,
    signature   TEXT        NOT NULL
);
CREATE INDEX idx_supply_chain_device
    ON supply_chain_records(device_id, timestamp);

-- revocation log (append only)
CREATE TABLE revocation_log (
    log_id      UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    device_type TEXT        NOT NULL,
    device_id   UUID        NOT NULL,
    revoked_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    reason      TEXT        NOT NULL,
    operator    TEXT        NOT NULL,
    signature   TEXT        NOT NULL
);
```

---

## COLUMNAR STORAGE STRATEGY

```
Audit Events
    ↓
AuditBatch (in-memory, Arrow columnar)
    ↓
Flush setiap 1000 records atau 5 detik
    ↓
Parquet file (compressed Snappy)
    ↓
Partisi: /audit/year=YYYY/month=MM/day=DD/audit_TIMESTAMP.parquet

Supply Chain Records
    ↓
SupplyChainBatch (Arrow columnar)
    ↓
Parquet file
    ↓
Partisi: /supply-chain/device_type=X/TIMESTAMP.parquet

Query Engine:
    Apache DataFusion (Rust native)
    → query Parquet langsung tanpa load ke memory
    → predicate pushdown
    → columnar execution
```

---

## ALUR DATA LENGKAP

```
Reader → POST /v1/trust/verify
           │
           ▼
    TrustRequestDto (JSON)
           │
           ▼
    map_dto_to_domain()
           │
           ▼
    TrustEngine::verify()
      ├── check protocol version
      ├── check timestamp
      ├── check nonce (NonceStore)
      ├── load & check merchant (DB)
      ├── load & check reader (DB)
      ├── load & check band (DB)
      ├── load & check session (DB)
      └── verify signature (ed25519)
           │
           ▼
    TrustAssertion (enum)
           │
      ┌────┴────┐
      │         │
   fire audit  return TrustResponseDto
   (async,       (JSON ke Reader)
   non-blocking)
      │
      ▼
   AuditEngine channel
      │
      ▼
   AuditBatch (columnar)
      │
      ▼
   Parquet file
```

---

## DEPLOYMENT

```
uls-reader-gateway    → port 8080  (Reader facing, mTLS)
uls-partner-gateway   → port 8081  (Partner facing, mTLS)
uls-mobile-api        → port 8082  (Mobile App, TLS + JWT)
uls-cert-authority    → port 8083  (internal only)
uls-supply-chain      → port 8084  (internal only)

PostgreSQL            → port 5432
Parquet Storage       → local disk / S3-compatible

Semua service di-deploy sebagai binary tunggal.
Tidak ada runtime dependency (no JVM, no Python).
Binary size ~10-15MB per service.
```

---

## KEPUTUSAN TEKNIS PENTING

**Kenapa columnar untuk audit?**
Audit hanya di-write, jarang di-read. Saat di-read, query selalu per kolom (misal: semua event dari band_id X). Columnar jauh lebih efisien untuk pattern ini.

**Kenapa row store untuk session/device?**
Session dan device di-lookup per baris (by ID). Row store optimal untuk point lookup.

**Kenapa ed25519 bukan RSA?**
Key lebih kecil, signature lebih kecil, verifikasi lebih cepat. Cocok untuk embedded device (Band, Reader).

**Kenapa Nonce in-memory?**
Replay window hanya 5 menit. In-memory cukup untuk single node. Scale-out → Redis.

**Kenapa audit async?**
Audit tidak boleh memblock transaksi. Fire-and-forget via tokio channel.

**Kenapa tidak ada ORM?**
ULS query sangat sederhana dan predictable. sqlx memberikan compile-time query checking tanpa overhead ORM.
