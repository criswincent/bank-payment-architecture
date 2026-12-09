# NusaPay: Resilience & Disaster Recovery

## 1. Target (dari NFR)
| NFR | Target | Implikasi desain |
|-----|--------|------------------|
| NFR-3 | Availability 99,95% (~22 menit downtime/bulan) | Tidak ada single point of failure, deploy tanpa downtime |
| NFR-5 | RPO ≤ 5 menit, RTO ≤ 1 jam | Replikasi data near-real-time, failover terlatih |
| NFR-4 | Tidak ada transaksi ganda/hilang | Idempotency, outbox, rekonsiliasi |

## 2. Prinsip
1. **Asumsikan semuanya bisa gagal**, termasuk core banking dan switching.
2. **Gagal dengan anggun (graceful degradation):** fitur non-kritis boleh turun, jalur uang dilindungi.
3. **Batasi dampak kegagalan (blast radius):** isolasi per layanan dan per zona.
4. **Pulihkan otomatis jika bisa, manual terlatih jika tidak.**
5. **Yang tidak pernah diuji, dianggap tidak berfungsi.**

## 3. Topologi Deployment

```mermaid
flowchart TB
    user(["Nasabah"])
    gslb["Global Load Balancer / DNS Failover"]

    subgraph dc1["Data Center Utama (Aktif)"]
        direction TB
        a1["Zona A: App + Kafka"]
        a2["Zona B: App + Kafka"]
        db1[("DB Primary")]
    end

    subgraph dc2["Data Center DR (Standby hangat)"]
        direction TB
        b1["App (kapasitas diperkecil,<br/>autoscale saat failover)"]
        kb["Kafka (mirror)"]
        db2[("DB Replica")]
    end

    user --> gslb
    gslb -->|"normal"| dc1
    gslb -.->|"failover"| dc2
    db1 ==>|"replikasi asinkron<br/>lag dipantau (target < 1 menit)"| db2
    a1 -.->|"MirrorMaker"| kb
```

| Lapisan | Strategi |
|---------|----------|
| Aplikasi | Minimal 3 replika lintas 2 zona, rolling/canary deploy |
| Database | Primary + sinkron di zona kedua dalam DC utama, replika asinkron ke DC DR |
| Kafka | Replication factor 3, `min.insync.replicas=2`, mirroring ke DC DR |
| Cache (Redis) | Cluster dengan replika; kehilangan cache tidak boleh merusak konsistensi (DB tetap sumber kebenaran) |
| Jaringan | Link ganda dan provider ganda |

**Pola DR yang dipilih: warm standby.** Pilot light lebih murah tetapi RTO sulit mencapai 1 jam; active-active penuh paling cepat tetapi mahal dan kompleks untuk data transaksional. Warm standby adalah titik tengah yang paling masuk akal untuk target ini (dicatat sebagai ADR-004).

## 4. Pola Ketahanan di Level Aplikasi

| Pola | Dipakai di mana | Perilaku |
|------|-----------------|----------|
| **Timeout** | Semua panggilan keluar | Tidak ada panggilan tanpa batas waktu |
| **Retry + exponential backoff + jitter** | Panggilan idempotent saja | Menghindari retry storm |
| **Circuit breaker** | Core banking, switching, fraud engine, push gateway | Buka sirkuit saat gagal berulang, cepat menolak, coba pulih bertahap |
| **Bulkhead** | Thread/connection pool terpisah per dependensi | Lambatnya switching tidak menghabiskan resource layanan lain |
| **Rate limiting / load shedding** | API Gateway | Saat overload, prioritaskan transaksi, tolak sisanya dengan jelas |
| **Fallback** | Per dependensi (lihat tabel) | Degradasi terkendali |
| **Idempotency** | Semua operasi tulis | Aman di-retry (ADR-002) |

### Degradasi per Dependensi

| Dependensi gagal | Dampak | Perilaku sistem |
|------------------|--------|-----------------|
| Notification Service / Push Gateway | Notifikasi tertunda | Transfer tetap sukses; pesan antre di Kafka dan terkirim saat pulih |
| History Service | Riwayat lambat/kosong | Transfer tetap jalan; tampilkan pesan "riwayat sementara tidak tersedia" |
| Fraud Engine (lanjutan) | Skoring tertunda | Aturan sinkron dasar tetap berjalan; transaksi dinilai ulang saat pulih |
| Fraud Engine (sinkron) | Tidak bisa menilai risiko | **Fail-safe:** batasi nominal rendah, tolak di atas ambang (keputusan risk appetite, dibahas dengan tim Risk) |
| Switching antarbank | Transfer antarbank gagal | Transfer sesama bank tetap jalan; antarbank ditolak cepat atau diantre dengan status jelas |
| Core banking | Tidak bisa debit/kredit | Transaksi finansial ditolak dengan pesan jelas; fitur baca tetap tersedia |

## 5. Penanganan Status Tidak Pasti (Debit Sukses, Respons Timeout)

Ini kasus paling berbahaya di sistem pembayaran: **uang mungkin sudah bergerak, tetapi kita tidak tahu.**

```mermaid
stateDiagram-v2
    [*] --> INITIATED
    INITIATED --> PENDING: request dikirim ke core/switching
    PENDING --> SUCCESS: respons sukses
    PENDING --> FAILED: respons gagal tegas
    PENDING --> UNKNOWN: timeout / respons hilang
    UNKNOWN --> SUCCESS: inquiry/rekonsiliasi: berhasil
    UNKNOWN --> REVERSED: inquiry: gagal, dana dikembalikan
    UNKNOWN --> MANUAL_REVIEW: tetap tidak terselesaikan
    SUCCESS --> [*]
    FAILED --> [*]
    REVERSED --> [*]
    MANUAL_REVIEW --> SUCCESS
    MANUAL_REVIEW --> REVERSED
```

**Aturan:**
1. Timeout **tidak pernah** dianggap gagal. Statusnya `UNKNOWN`, bukan `FAILED`.
2. Nasabah melihat status "Sedang diproses", bukan "Gagal", sehingga tidak mengulang transfer.
3. **Job inquiry otomatis** menanyakan status ke core/switching dengan referensi transaksi yang sama (interval 30 detik, lalu 2 menit, 10 menit).
4. Jika masih tidak jelas setelah batas waktu, transaksi masuk `MANUAL_REVIEW` untuk tim operasi.
5. **Rekonsiliasi harian (dan intra-hari)** membandingkan catatan NusaPay dengan core banking dan switching. Selisih menghasilkan tiket otomatis.
6. Reversal wajib idempotent dan tercatat di audit log.

## 6. Strategi Backup

| Data | Frekuensi | Retensi | Catatan |
|------|-----------|---------|---------|
| Database transaksi | Backup penuh harian + log (WAL) kontinu | Sesuai kebijakan retensi | Mendukung point-in-time recovery |
| Audit log | Replikasi ke penyimpanan WORM terpisah | ≥ 5 tahun | Tidak bisa dihapus/diubah |
| Konfigurasi & IaC | Di Git | Permanen | Lingkungan bisa dibangun ulang |
| Secrets/kunci | Backup terenkripsi di vault terpisah | Sesuai kebijakan | Akses dengan dual control |

Backup diuji dengan **restore test berkala**. Backup yang belum pernah dipulihkan belum bisa disebut backup.

## 7. Prosedur Failover ke DC DR (ringkas)

1. **Deteksi & keputusan:** alert DC utama tidak sehat; Incident Commander memutuskan failover (target ≤ 10 menit).
2. **Freeze:** hentikan penulisan di DC utama bila masih memungkinkan, untuk mencegah split-brain.
3. **Promosi database replika** menjadi primary dan verifikasi lag/data terakhir.
4. **Scale up aplikasi** di DC DR, aktifkan konsumen Kafka dari offset terakhir yang termirror.
5. **Alihkan lalu lintas** lewat GSLB/DNS.
6. **Validasi:** smoke test transaksi, cek rekonsiliasi untuk jendela waktu RPO.
7. **Komunikasi:** update status ke stakeholder internal dan regulator bila diwajibkan.
8. **Failback** dilakukan terencana setelah DC utama pulih dan data tersinkron (bukan buru-buru).

**Estimasi anggaran waktu RTO (60 menit):** deteksi + keputusan 10 · promosi DB 10 · scale up 15 · pengalihan trafik 10 · validasi 10 · cadangan 5.

## 8. Pengujian Ketahanan

| Jenis uji | Frekuensi | Tujuan |
|-----------|-----------|--------|
| Load & stress test | Sebelum rilis besar dan sebelum musim puncak | Validasi NFR-1, NFR-2 |
| Chaos engineering (matikan pod/zona di staging, lalu terbatas di produksi) | Bulanan | Validasi pola ketahanan |
| Restore test backup | Bulanan | Pastikan backup bisa dipulihkan |
| **DR drill** (failover sungguhan) | Minimal 2× setahun | Validasi RPO/RTO dan kesiapan tim |
| Tabletop exercise insiden | Per kuartal | Latihan koordinasi dan komunikasi |

## 9. Observability & SLO

- **SLI/SLO utama:** keberhasilan transaksi ≥ 99,95%, latency p95 < 500 ms, replication lag DB < 1 menit, lag outbox < 5 detik.
- **Error budget:** jika habis, rilis fitur baru dihentikan sampai stabil.
- **Tiga pilar:** metrics (Prometheus/Grafana), logs terpusat, distributed tracing (OpenTelemetry) dengan correlation ID di setiap transaksi.
- **Alert** berbasis gejala yang dirasakan nasabah, bukan sekadar CPU tinggi; target deteksi < 2 menit (NFR-8).
- **Runbook** untuk setiap alert penting.

## 10. Risiko Residual
| Risiko | Mitigasi |
|--------|----------|
| Replikasi asinkron berarti ada potensi kehilangan data hingga RPO | Rekonsiliasi pasca-failover terhadap core banking dan switching sebagai sumber kebenaran |
| Failover otomatis salah memicu (false positive) | Failover diputuskan manusia (Incident Commander), bukan otomatis penuh |
| Ketergantungan pada pihak ketiga yang tidak bisa kita DR-kan | Kontrak SLA, monitoring, mode degradasi |
| Tim kurang latihan | DR drill terjadwal, rotasi peserta |