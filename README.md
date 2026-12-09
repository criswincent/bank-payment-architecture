# NusaPay: Modernisasi Platform Transfer & Pembayaran Digital Bank

> **Architecture case study** untuk bank fiktif **NusaBank**. Repo ini
> menunjukkan cara saya merancang, memutuskan, dan mengomunikasikan arsitektur
> sistem pembayaran yang skalabel, aman, dan patuh regulasi.

**Penulis:** Criswincent Enrico Geraldy  · criswincent@gmail.com
**Peran yang dituju:** IT Architect / Solution Architect (perbankan)
**Terakhir diperbarui:** Desember 2026

> ⚠️ **Disclaimer:** Ini proyek portofolio fiktif. NusaBank, NusaPay, angka,
> dan skenario adalah rekaan. Seluruh isi disusun dari pengetahuan publik dan
> **bukan** arsitektur internal bank mana pun.

---

## 1. Ringkasan (TL;DR)

NusaBank memiliki core banking monolit yang mulai mencapai batas kapasitas
akibat pertumbuhan transaksi mobile banking. Proyek ini merancang platform
**transfer antarbank dan pembayaran QRIS** yang:

- menangani **2.000 TPS puncak** dengan availability **99,95%**
- menjamin **tidak ada transaksi ganda atau hilang**
- memenuhi **RPO ≤ 5 menit dan RTO ≤ 1 jam**
- dimigrasikan **bertahap tanpa downtime** (strangler fig), dengan core banking
  tetap sebagai sistem pencatat saldo

## 2. Gambaran Arsitektur

```mermaid
flowchart LR
    app(["📱 Mobile App"]) --> gw["API Gateway<br/>OAuth2 · WAF · rate limit"]
    gw --> ts["Transfer Service"]
    gw --> qs["QRIS Service"]
    gw --> hs["History Service"]
    ts -->|"event (outbox)"| k[["Kafka"]]
    k --> ns["Notification Service"]
    k --> hs
    k --> au[("Audit Log · WORM")]
    ts --> ig["Integration Layer"]
    ig --> core["Core Banking"]
    ig --> sw["Switching / QRIS<br/>(pihak ketiga)"]
```

Diagram lengkap (C4 Context dan Container) ada di folder
[`02-architecture`](./02-architecture). Zona jaringan ada di
[`04-security`](./04-security), dan topologi DR di [`05-resilience`](./05-resilience).

## 3. Keputusan Arsitektur Utama

| # | Keputusan | Alasan singkat | Trade-off utama |
|---|-----------|----------------|-----------------|
| [ADR-001](./03-adr/ADR-001-event-driven-vs-sync.md) | **Komunikasi hibrida:** langkah kritis sinkron, langkah turunan asinkron (Kafka) | Notifikasi dan analitik tidak memperlambat transaksi; kegagalan non-kritis tidak menggagalkan transfer | Kompleksitas operasional dan eventual consistency |
| [ADR-002](./03-adr/ADR-002-idempotency-and-outbox.md) | **Idempotency key + transactional outbox** | Retry aman; tidak ada event hilang tanpa distributed transaction | Event sedikit terlambat; semua consumer wajib idempotent |
| [ADR-003](./03-adr/ADR-003-service-mesh-mtls.md) | **mTLS antar layanan dengan service mesh** (zero trust) | Mencegah lateral movement; sertifikat dirotasi otomatis | Latency dan resource bertambah; komponen kritis baru |
| [ADR-004](./03-adr/ADR-004-dr-strategy.md) | **Warm standby** untuk DR, failover diputuskan manusia | Memenuhi RTO 1 jam dengan biaya wajar; menghindari split-brain | Potensi kehilangan data hingga RPO; biaya kapasitas standby |
| [ADR-005](./03-adr/ADR-005-strangler-fig.md) | **Strangler fig** untuk migrasi | Risiko terdistribusi, rollback cepat, tanpa downtime | Durasi lebih panjang; dua sistem berjalan paralel |

## 4. Persoalan Sulit yang Saya Bahas


1. **Retry dan double-tap** → idempotency key dengan pengaman unique constraint di DB (ADR-002).
2. **Dual-write ke database dan Kafka** → transactional outbox (ADR-002).
3. **Core banking sudah mendebit tapi respons timeout** → timeout dianggap
   status `UNKNOWN`, bukan `FAILED`; diselesaikan lewat inquiry otomatis dan
   rekonsiliasi ([`05-resilience`](./05-resilience)).
4. **Satu layanan terkompromi** → mTLS, authorization policy per layanan, dan
   network policy default deny (ADR-003).
5. **Fraud engine gagal di jalur transaksi** → keputusan *fail-safe* berbasis
   risk appetite, bukan sekadar keputusan teknis.
6. **Bencana di data center utama** → warm standby dengan anggaran waktu RTO
   per tahap (ADR-004).
7. **Migrasi tanpa downtime** → routing di gateway, canary, kill switch,
   dan rollback < 5 menit (ADR-005, [`06-migration`](./06-migration)).

## 5. Struktur Repositori & Status

| Folder | Isi | Status |
|--------|-----|--------|
| [`01-requirements`](./01-requirements) | Tujuan bisnis, stakeholder, FR, NFR terukur | ✅ Selesai |
| [`02-architecture`](./02-architecture) | C4 Context dan Container | ✅ Selesai |
| [`03-adr`](./03-adr) | Architecture Decision Records (ADR-001 sampai ADR-005) | ✅ Selesai |
| [`04-security`](./04-security) | Zona jaringan, identitas, proteksi data, STRIDE, pemetaan regulasi | ✅ Selesai |
| [`05-resilience`](./05-resilience) | HA, DR, pola ketahanan, penanganan status `UNKNOWN` | ✅ Selesai |
| [`06-migration`](./06-migration) | Roadmap strangler fig, strategi data, rollback, go/no-go | ✅ Selesai |
| `07-cost-risk` | Estimasi biaya kasar dan risk register gabungan | ⏳ Direncanakan |
| `08-poc` | Transfer service dengan idempotency + outbox (Docker Compose) | ⏳ Direncanakan |
| `presentation` | Deck 10-12 slide untuk manajemen | ⏳ Direncanakan |

## 6. Cara Membaca Repo Ini

Waktu terbatas? Urutan 15 menit:

1. Bagian **Ringkasan** dan **Gambaran Arsitektur** di atas
2. [ADR-002](./03-adr/ADR-002-idempotency-and-outbox.md): contoh pola pikir saya dalam mengambil keputusan
3. Bagian *Penanganan Status Tidak Pasti* di [`05-resilience`](./05-resilience)
4. Tabel fase dan gerbang go/no-go di [`06-migration`](./06-migration)

Punya waktu lebih? Baca [`04-security`](./04-security) untuk model ancaman dan
pemetaan regulasi, lalu ADR-003 sampai ADR-005.

## 7. Pendekatan & Referensi

- **Notasi:** C4 Model, Mermaid, ADR (format Michael Nygard)
- **Kerangka acuan:** konsep dasar TOGAF, AWS/Azure Well-Architected, STRIDE
- **Regulasi yang dipetakan (tingkat konsep):** POJK penyelenggaraan TI bank,
  POJK ketahanan siber bank, UU PDP, ketentuan Bank Indonesia (QRIS dan sistem
  pembayaran), PCI DSS, ISO/IEC 27001. Detail pasal perlu diverifikasi ke
  sumber resmi OJK/BI karena sering diperbarui.

## 8. Asumsi & Batasan

- Core banking tidak diganti; diakses via integration layer.
- Angka NFR, durasi fase, dan anggaran waktu RTO adalah **asumsi ilustratif**
  untuk latihan desain, bukan data nyata.
- Belum ada implementasi produksi; PoC (jika selesai) hanya membuktikan pola
  idempotency dan outbox, bukan sistem lengkap.
- Belum ada analisis biaya; keputusan seperti pilihan warm standby masih
  menunggu validasi dari sisi anggaran.


## 10. Kontak

Tertarik berdiskusi tentang arsitektur atau kolaborasi?
**[Criswincent Enrico Geraldy]** · [email : criswincent@gmail.com]  · [GitHub : criswincent] 

