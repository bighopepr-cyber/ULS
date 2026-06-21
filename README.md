# Universal Life System (ULS)

---

## IDENTITAS SISTEM

**Nama:** Universal Life System (ULS)
**Tipe:** Trust Infrastructure
**Versi:** 1.0.0-draft

ULS adalah lapisan kepercayaan (Trust Layer) yang menyediakan autentikasi perangkat, verifikasi identitas kriptografis, dan komunikasi aman antara pengguna dan mitra. ULS bukan bank, bukan payment processor, bukan identity provider, bukan data center.

---

## APA YANG ULS LAKUKAN

- Verifikasi Band
- Verifikasi Reader
- Verifikasi Session
- Verifikasi Merchant
- Enkripsi komunikasi
- Audit keamanan
- Manajemen sertifikat perangkat

## APA YANG ULS TIDAK LAKUKAN

- Menyimpan saldo
- Menyimpan rekening
- Menyimpan tiket
- Menyimpan rekam medis
- Menyimpan identitas pemerintah
- Menyimpan data pelanggan
- Menyimpan data bisnis mitra
- Memutuskan transaksi bisnis

---

## FILOSOFI & PRINSIP

**Trust First** — Setiap perangkat harus dapat dipercaya sebelum apapun terjadi.

**Zero Anonymous Device** — Semua Band, Reader, dan Mitra wajib memiliki identitas kriptografis. Tidak ada perangkat anonim.

**Privacy by Design** — ULS tidak menyimpan data pribadi maupun data bisnis.

**Supply Chain Security** — Seluruh distribusi perangkat wajib dapat diaudit dari pabrik hingga pengguna.

**Single Standard** — Seluruh implementasi menggunakan standar hardware, firmware, dan protokol yang sama.

**Trust before Business** — Trust diverifikasi dulu, baru logika bisnis berjalan.

**Zero Personal Data Storage** — Tidak ada data pribadi tersimpan di ULS.

**Single Trust Gateway** — Satu jalur verifikasi untuk semua mitra.

**Delegated Business Logic** — Semua keputusan bisnis ada di Partner, bukan ULS.

**Immutable Audit Trail** — Rekam jejak audit tidak dapat dihapus.

---

## ARSITEKTUR LAYER

```
+-------------------------------------------+
| Business Layer (Partner)                  |
+-------------------------------------------+
| Trust Layer (ULS)                         |
+-------------------------------------------+
| Communication Layer                       |
+-------------------------------------------+
| Hardware Layer                            |
+-------------------------------------------+
```

ULS hanya berada di Trust Layer.

---

## KOMPONEN SISTEM

### 1. ULS Band

Wearable NFC. Perangkat autentikasi pasif.

**Yang tersimpan di Band:**
- Band ID
- Device Certificate
- Public Key
- Secure Key Reference
- Hardware Version
- Firmware Version

**Yang TIDAK tersimpan di Band:**
- Nama
- Alamat
- Saldo
- NIK
- Rekam Medis
- Tiket
- Data layanan apapun

Band tidak pernah melakukan koneksi internet. Band tidak membuat keputusan apapun.

---

### 2. ULS Reader

Gateway. Tidak memiliki logika bisnis. Tidak menyimpan data user.

**Fungsi Reader:**
- Membaca Band via NFC
- Mengirim Challenge ke Band
- Melakukan validasi signature dasar
- Membuat Trust Request
- Mengirim Trust Request ke ULS
- Menerima Trust Assertion dari ULS
- Meneruskan hasil ke Partner

**Yang TIDAK dilakukan Reader:**
- Menyimpan data user
- Menyimpan saldo
- Mengambil keputusan bisnis

---

### 3. Mobile Application

Digunakan hanya untuk setup dan manajemen. Tidak aktif saat transaksi NFC berlangsung.

**Fungsi:**
- Login
- Aktivasi Session
- Pengaturan Session
- Persetujuan transaksi (jika diperlukan)
- Manajemen Band
- Recovery

---

### 4. ULS Trust Core (Cloud)

Pusat verifikasi. Tidak memiliki logika bisnis.

**Fungsi:**
- Device Verification
- Session Verification
- Certificate Validation
- Signature Verification
- Revocation
- Audit
- Encryption

---

### 5. Partner Backend

Pemilik layanan dan data. Bertanggung jawab penuh atas logika bisnis.

**Contoh Partner:**
- Bank
- Transportasi
- Rumah Sakit
- Pemerintah
- Kampus

**Tanggung jawab Partner:**
- Business Logic
- Data pelanggan
- Customer Service
- Payment
- Identity
- Medical
- Ticket
- Access
- Authorization

---

## ALUR ARSITEKTUR TINGKAT TINGGI

```
+--------------------+
| Mobile Application |
+---------+----------+
          |
    Session Activation
          |
          ▼
+-----------+    NFC    +----------+    TLS    +----------------+
| ULS Band  | <-------> | ULS Reader| <-------> | ULS Trust Core |
+-----------+           +----------+           +--------+-------+
                                                        |
                                          Trust Assertion|
                                                        ▼
                                              +------------------+
                                              | Partner Backend  |
                                              +------------------+
```

---

## ALUR TRANSAKSI LENGKAP

```
User Tap Band ke Reader
        ↓
Reader Detect Band
        ↓
Reader kirim Challenge ke Band
        ↓
Band generate Signature → Response ke Reader
        ↓
Reader buat Trust Request
        ↓
Reader kirim Trust Request ke ULS via TLS
        ↓
ULS verifikasi:
  - Band valid?
  - Reader valid?
  - Merchant valid?
  - Session aktif?
  - Signature valid?
  - Certificate valid?
  - Nonce belum dipakai?
  - Timestamp valid?
        ↓
ULS kirim Trust Assertion ke Partner
        ↓
Partner jalankan Business Logic:
  - Saldo cukup? (Bank)
  - Tiket aktif? (Transportasi)
  - Pasien terdaftar? (RS)
        ↓
Partner kirim hasil ke Reader
        ↓
Reader tampilkan SUCCESS / FAILED ke User
```

---

## SESSION

Session hanya dibuat melalui Mobile Application.

**Proses pembuatan Session:**
```
Login
  ↓
Biometric
  ↓
PIN
  ↓
Session Created
  ↓
Band Ready
```

**Atribut Session:**
- Session ID
- Expired Time
- Device Binding
- User Binding
- Band Binding

**Pilihan durasi:**
- 1 Jam
- 2 Jam
- 4 Jam
- 8 Jam
- 24 Jam

Session tidak dapat dipindahkan ke perangkat lain. Jika session berakhir, semua transaksi ditolak otomatis.

---

## TRUST REQUEST

Paket yang dikirim Reader ke ULS.

**Field wajib:**
- Protocol Version
- Band ID
- Reader ID
- Merchant ID
- Session ID
- Challenge ID
- Nonce
- Timestamp
- Signature
- Firmware Version

**Yang TIDAK boleh ada dalam Trust Request:**
- Nama
- Saldo
- Nomor Rekening
- Data Medis
- Data pribadi apapun

Trust Request wajib ditandatangani oleh Reader.

---

## TRUST ASSERTION (RESPONSE ULS)

ULS hanya mengembalikan status verifikasi. Tidak ada data pribadi.

**Kemungkinan response:**
- VALID
- INVALID
- BLOCKED
- REVOKED
- EXPIRED / SESSION_EXPIRED
- UNKNOWN_DEVICE
- UNKNOWN_READER
- UNKNOWN_BAND
- UNKNOWN_MERCHANT
- INVALID_SIGNATURE

---

## ERROR CODE

| Code | Keterangan |
|------|-----------|
| 1000 | SUCCESS |
| 1001 | INVALID_SIGNATURE |
| 1002 | INVALID_SESSION |
| 1003 | UNKNOWN_BAND |
| 1004 | UNKNOWN_READER |
| 1005 | UNKNOWN_MERCHANT |
| 1006 | CERTIFICATE_REVOKED |
| 1007 | SESSION_EXPIRED |
| 1008 | NONCE_REUSED |
| 1009 | TIMESTAMP_INVALID |
| 1010 | ACCESS_DENIED |
| 1011 | INTERNAL_ERROR |

---

## SECURITY MODEL

**10 Layer Keamanan per Transaksi:**

1. Band Authentication
2. Reader Authentication
3. Merchant Authentication
4. Session Validation
5. Certificate Validation
6. Digital Signature
7. Nonce Validation
8. Timestamp Validation
9. Replay Protection
10. Audit Logging

**Semua komunikasi menggunakan:**
- TLS
- Certificate
- Digital Signature
- Nonce
- Timestamp

**Replay Attack:** Wajib ditolak. Request dengan nonce lama, timestamp lama, atau signature lama langsung reject.

---

## CRYPTOGRAPHIC REQUIREMENT

**Challenge:**
- Harus random
- Tidak boleh berulang
- Minimum 128 bit
- Berlaku untuk satu transaksi saja

**Nonce:**
- Harus random
- Harus unik
- Sekali pakai
- Nonce yang pernah digunakan langsung ditolak

**Timestamp:**
- Wajib ada di setiap request
- Digunakan untuk replay protection, audit, dan ordering
- Timestamp di luar toleransi langsung ditolak

**Certificate:**
- Semua perangkat wajib punya certificate
- Semua certificate diterbitkan oleh ULS
- Validasi meliputi: status, expiry, revocation, chain

---

## REGISTRASI USER

User tidak pernah mendaftar langsung ke ULS.

```
User
  ↓
Partner (onboarding)
  ↓
Verifikasi Identitas oleh Partner
  ↓
Partner minta Band ke ULS
  ↓
ULS terbitkan Band
  ↓
Band dikirim ke Partner
  ↓
Partner serahkan ke User
```

---

## REGISTRASI MITRA (PARTNER)

**Syarat:**
- Memiliki legalitas
- Lolos verifikasi ULS
- Memiliki administrator

**Setelah disetujui:**
- Merchant ID diterbitkan
- Certificate diterbitkan
- Reader dapat didaftarkan

---

## REGISTRASI READER

**Syarat Reader:**
- Reader ID
- Merchant ID
- Certificate
- Private Key

Reader tanpa Certificate resmi ULS akan ditolak.

```
Reader
  ↓
Partner
  ↓
ULS Verification
  ↓
Certificate diterbitkan
  ↓
Reader Activated
```

---

## SUPPLY CHAIN

Semua distribusi perangkat wajib dapat ditelusuri. Riwayat tidak boleh dihapus.

```
Factory
  ↓
Distributor
  ↓
Partner
  ↓
Branch (Cabang)
  ↓
User
```

**Setiap perpindahan menghasilkan record berisi:**
- Signature
- Timestamp
- Location
- Operator

---

## AUDIT

Semua aktivitas menghasilkan Audit Event. Audit tidak menyimpan data pribadi.

**Field Audit Event:**
- Audit ID
- Timestamp
- Reader ID
- Merchant ID
- Band ID
- Protocol Version
- Result
- Signature

---

## REVOCATION

ULS dapat mencabut:
- Band
- Reader
- Merchant
- Certificate

Perangkat yang dicabut langsung ditolak secara otomatis. Status Revoked langsung aktif.

---

## RECOVERY

Tidak ada recovery online.

```
Band rusak / hilang
  ↓
User datang ke Partner (offline)
  ↓
Partner verifikasi identitas User
  ↓
Band lama dicabut oleh ULS
  ↓
Band baru diterbitkan
  ↓
Aktivasi
```

---

## DATA OWNERSHIP

Data dimiliki sepenuhnya oleh masing-masing Partner. ULS bukan pemilik data.

```
Bank          → Rekening, Saldo, Riwayat
Transportasi  → Tiket, Tarif
Rumah Sakit   → Rekam Medis, Jadwal
ULS           → Certificate, Session, Device, Audit
```

ULS tidak melakukan sinkronisasi database Partner. ULS tidak mengetahui nilai transaksi, saldo, diagnosis, tiket, atau data bisnis apapun.

---

## RESPONSIBILITY MATRIX

| Tanggung Jawab | ULS | Partner | User |
|----------------|-----|---------|------|
| Trust & Verification | ✓ | | |
| Certificate | ✓ | | |
| Session | ✓ | | |
| Encryption | ✓ | | |
| Audit | ✓ | | |
| Business Logic | | ✓ | |
| Payment | | ✓ | |
| Identity | | ✓ | |
| Customer Service | | ✓ | |
| Data Pelanggan | | ✓ | |
| Jaga Band | | | ✓ |
| Jaga Akun | | | ✓ |
| Aktivasi Session | | | ✓ |

---

## SUPPORT MODEL

**First Level Support:** Partner — menangani keluhan user dan masalah bisnis

**Second Level Support:** ULS — hanya menangani masalah infrastruktur Trust

---

## API PRINCIPLE

**ULS API menyediakan:**
- Authentication
- Verification
- Certificate
- Session

**ULS API TIDAK menyediakan:**
- Get Balance
- Get User
- Get Identity
- Get Medical Record
- Data bisnis apapun

---

## PARTNER DECISION FLOW

```
Trust VALID
  ↓
Partner jalankan validasi bisnis
  ↓
Lulus → APPROVE → Reader SUCCESS
  ↓
Gagal → REJECT → Reader FAILED
```

Contoh Bank:
- Saldo cukup? → Approve
- Saldo tidak cukup? → Reject

Contoh Transportasi:
- Tiket aktif? → Approve
- Tiket tidak ada? → Reject

Contoh Rumah Sakit:
- Pasien terdaftar? → Approve
- Tidak terdaftar? → Reject

ULS tidak mengetahui alasan apapun dari keputusan bisnis tersebut.

---

## FAILURE HANDLING

| Kegagalan | Penanganan |
|-----------|-----------|
| Reader gagal | Partner menangani |
| Business gagal | Partner menangani |
| Trust gagal | ULS menangani |

---

## PROTOCOL (ULP — Universal Life Protocol)

**Cakupan komunikasi ULP:**
- Band ⇄ Reader (NFC)
- Reader ⇄ ULS (TLS)
- ULS ⇄ Partner (TLS)

ULP tidak mengatur komunikasi internal Partner. ULP tidak membawa data bisnis.

**5 Prinsip keamanan protocol:**
1. Confidentiality
2. Integrity
3. Authenticity
4. Non-Repudiation
5. Availability

**Protocol Version** wajib ada di setiap request. Versi tidak kompatibel langsung reject.

---

## SKALABILITAS

Partner baru dapat bergabung tanpa mengubah protokol dan tanpa mengubah hardware Band.

Partner baru hanya perlu:
- API Integration
- Certificate
- Reader Registration

---

## USE CASE YANG DIDUKUNG

- Payment & Banking
- Transportasi & Ticketing
- Healthcare & Medical Record Access
- Smart Building & Access Control
- Kampus & Attendance
- Membership
- Government & Digital Identity
- Smart City
- Digital Signature
- Education

Semua menggunakan Trust Layer yang sama.

---

## VISI

ULS menjadi standar Trust Layer universal yang dapat digunakan oleh berbagai institusi tanpa mengambil alih kepemilikan data maupun logika bisnis mereka.

ULS memisahkan secara tegas:
- **Trust** → ULS
- **Identity** → Partner
- **Business** → Partner

Setiap organisasi tetap menjadi pemilik penuh atas data dan layanan mereka. ULS hanya menyediakan mekanisme autentikasi, verifikasi, dan audit yang konsisten untuk seluruh ekosistem.
