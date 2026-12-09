# NusaPay: Security Architecture

## 1. Prinsip Desain
1. **Defense in depth:** tidak ada satu kontrol yang menjadi satu-satunya pelindung.
2. **Zero trust:** tidak ada kepercayaan otomatis, bahkan antar layanan internal.
3. **Least privilege:** setiap layanan dan manusia hanya mendapat akses minimum.
4. **Secure by default:** konfigurasi default menolak, bukan mengizinkan.
5. **Auditability:** semua aksi sensitif tercatat dan tidak bisa diubah.

## 2. Zona Jaringan

```mermaid
flowchart TB
    internet(["🌐 Internet<br/>Mobile App / Partner"])

    subgraph dmz["Zona DMZ"]
        cdn["CDN + DDoS Protection"]
        waf["WAF"]
        gw["API Gateway<br/>(OAuth2, rate limit, mTLS partner)"]
    end

    subgraph app["Zona Aplikasi (Kubernetes, private subnet)"]
        svc["Transfer / QRIS / History /<br/>Notification / Fraud Service"]
        mesh["Service Mesh<br/>(mTLS antar layanan)"]
        kafka[["Kafka"]]
    end

    subgraph data["Zona Data (isolated subnet)"]
        db[("Transaction DB<br/>enkripsi at-rest")]
        vault["Secrets Vault + HSM/KMS"]
        audit[("Audit Log (WORM)")]
    end

    subgraph integ["Zona Integrasi"]
        ig["Integration Layer<br/>(proxy ke core banking & switching)"]
    end

    core["Core Banking"]
    ext["Switching / QRIS<br/>(pihak ketiga)"]

    internet --> cdn --> waf --> gw --> svc
    svc --- mesh
    svc --> db
    svc --> vault
    svc --> kafka --> audit
    svc --> ig --> core
    ig --> ext
```

**Aturan lalu lintas:**
- Internet hanya boleh menyentuh DMZ. Tidak ada akses langsung ke zona aplikasi atau data.
- Zona data hanya menerima koneksi dari zona aplikasi, dengan allow-list per layanan.
- Core banking dan pihak ketiga hanya diakses lewat integration layer (satu titik kontrol dan pencatatan).
- Akses admin hanya lewat bastion host dengan MFA dan session recording.

## 3. Identitas & Otorisasi

### 3.1 Nasabah (mobile app)
| Aspek | Keputusan |
|-------|-----------|
| Protokol | OAuth2 Authorization Code + PKCE, OIDC |
| Token | Access token umur pendek (5-15 menit), refresh token dengan rotasi |
| Login | PIN/password + biometrik; device binding |
| Transaksi sensitif | Step-up auth (OTP atau konfirmasi biometrik) di atas ambang nominal tertentu |
| Perangkat | Deteksi root/jailbreak, certificate pinning, attestation |

### 3.2 Layanan ke layanan
- **mTLS** di service mesh; sertifikat berumur pendek dan dirotasi otomatis.
- Otorisasi per layanan (policy: siapa boleh memanggil apa).

### 3.3 Partner eksternal
- mTLS + OAuth2 client credentials, scope terbatas, rate limit per partner, IP allow-list.

### 3.4 Karyawan/Admin
- SSO dengan MFA, RBAC, akses *just-in-time* untuk produksi, semua sesi direkam.

## 4. Perlindungan Data

| Data | Klasifikasi | Kontrol |
|------|-------------|---------|
| Nomor rekening, nama, nominal | Rahasia | Enkripsi at-rest (AES-256), TLS in-transit, masking di log dan UI |
| PIN, kredensial | Sangat rahasia | Tidak pernah disimpan plaintext; hashing kuat (Argon2/bcrypt) atau diproses di HSM |
| Nomor kartu (jika ada) | Sangat rahasia | Tokenisasi; cakupan PCI DSS dipersempit |
| Kunci enkripsi | Sangat rahasia | KMS/HSM, rotasi berkala, pemisahan tugas |
| Log aplikasi | Internal | Tanpa data sensitif (redaksi otomatis) |

**Praktik tambahan:** enkripsi level field untuk kolom sensitif, pemisahan kunci per lingkungan, backup terenkripsi, dan data produksi tidak boleh dipakai di non-produksi tanpa anonimisasi.

## 5. Anti-Fraud & Deteksi Ancaman

- **Fraud Check Service** dua lapis:
  - *Sinkron:* aturan cepat (velocity check, limit harian, blacklist penerima, anomali perangkat/lokasi).
  - *Asinkron:* scoring lanjutan dari event Kafka; transaksi mencurigakan ditandai untuk ditinjau tim Risk.
- **Rate limiting dan bot protection** di gateway untuk mencegah credential stuffing.
- **SIEM** menghimpun log gateway, layanan, jaringan, dan audit; ada alert untuk pola anomali.
- **Respons insiden:** runbook, jalur eskalasi, dan latihan berkala (tabletop exercise).

## 6. Keamanan Pengembangan (DevSecOps)

| Tahap | Kontrol |
|-------|---------|
| Coding | Standar secure coding, code review wajib |
| Build | SAST, SCA (dependency scanning), secret scanning |
| Image/container | Scan image, base image minimal, tanpa root |
| Deploy | Policy-as-code (admission controller), IaC scanning |
| Runtime | DAST, pentest berkala, runtime monitoring |
| Rilis | Approval terpisah dari pembuat kode (segregation of duties) |

## 7. Audit & Kepatuhan

- **Audit log immutable** (WORM), memuat siapa, apa, kapan, dari mana; retensi minimal 5 tahun (NFR-7).
- Pemisahan peran: developer tidak punya akses produksi tetap.
- Pemetaan kontrol ke regulasi (lihat tabel di bawah).

### Pemetaan Regulasi (tingkat konsep)

| Area | Acuan yang perlu dipelajari | Kontrol terkait |
|------|----------------------------|-----------------|
| Penyelenggaraan TI bank | POJK tentang penyelenggaraan teknologi informasi oleh bank umum | Tata kelola, manajemen risiko TI, DR, audit |
| Ketahanan siber bank | POJK tentang ketahanan dan keamanan siber bagi bank umum | SIEM, respons insiden, pelaporan insiden |
| Perlindungan data pribadi | UU No. 27 Tahun 2022 tentang PDP | Enkripsi, minimisasi data, hak subjek data, notifikasi kebocoran |
| Sistem pembayaran & QRIS | Ketentuan Bank Indonesia (standar QRIS, keamanan sistem pembayaran) | Autentikasi, limit, rekonsiliasi |
| Data kartu | PCI DSS | Tokenisasi, segmentasi jaringan |
| Standar manajemen keamanan | ISO/IEC 27001 | Kerangka ISMS |

> **Catatan:** nomor pasal dan ketentuan detail sengaja tidak aku tulis karena regulasi sering diperbarui. Cek teks terbaru di situs OJK dan Bank Indonesia sebelum mencantumkannya di portofolio.

## 8. Ancaman Utama & Mitigasi (ringkas, gaya STRIDE)

| Ancaman | Contoh skenario | Mitigasi |
|---------|-----------------|----------|
| **S**poofing | Penyerang menyamar sebagai nasabah | MFA, device binding, token berumur pendek |
| **T**ampering | Mengubah nominal di tengah jalan | TLS, signature request, validasi server-side |
| **R**epudiation | Nasabah menyangkal transaksi | Audit log immutable, konfirmasi step-up |
| **I**nformation disclosure | Kebocoran data dari log atau DB | Enkripsi, masking, akses minimum |
| **D**enial of service | Banjir request saat puncak | CDN/DDoS protection, rate limit, autoscaling |
| **E**levation of privilege | Layanan dipakai untuk akses data lain | mTLS, policy per layanan, segmentasi jaringan |

## 9. Risiko Residual
- Rekayasa sosial terhadap nasabah (phishing, penipuan): mitigasi lewat edukasi, peringatan di app, dan deteksi anomali; tidak bisa dihilangkan sepenuhnya.
- Kerentanan pihak ketiga (switching, vendor): kontrak keamanan, monitoring, dan rencana kontinjensi.
- Ancaman orang dalam (insider): pemisahan tugas, monitoring akses, rotasi.