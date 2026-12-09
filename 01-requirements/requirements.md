# NusaPay: Requirements & NFR

## 1. Latar Belakang
NusaBank memiliki core banking monolit yang mulai mencapai batas kapasitas
akibat pertumbuhan transaksi mobile banking (+40% YoY). Proyek ini merancang
platform transfer antarbank dan pembayaran QRIS yang skalabel dan aman,
berjalan berdampingan dengan core banking existing.

## 2. Tujuan Bisnis
| ID | Tujuan | Indikator |
|----|--------|-----------|
| BG-1 | Menangani lonjakan transaksi tanpa downtime | Tidak ada outage saat puncak (gajian/Harbolnas) |
| BG-2 | Mempercepat peluncuran fitur baru | Time-to-market fitur turun dari 6 bulan ke 6 minggu |
| BG-3 | Menjaga kepatuhan regulasi | 0 temuan kritis audit |

## 3. Stakeholder
| Stakeholder | Kepentingan |
|-------------|-------------|
| Business Owner (Digital Banking) | Fitur cepat rilis, pengalaman nasabah |
| Risk & Compliance | Kepatuhan OJK/BI, audit trail |
| Information Security | Proteksi data, anti-fraud |
| IT Operations | Stabilitas, monitoring, biaya operasional |
| Nasabah | Transaksi cepat, aman, selalu tersedia |

## 4. Kebutuhan Fungsional (ringkas)
- FR-1: Nasabah dapat transfer ke rekening sesama bank dan antarbank.
- FR-2: Nasabah dapat membayar via scan QRIS.
- FR-3: Nasabah menerima notifikasi real-time (push/SMS).
- FR-4: Nasabah dapat melihat riwayat transaksi.
- FR-5: Transaksi mencurigakan ditandai dan dapat diblokir (fraud check).

## 5. Kebutuhan Non-Fungsional (NFR)
| ID | Kategori | Target | Cara Verifikasi |
|----|----------|--------|-----------------|
| NFR-1 | Performa | Latency p95 < 500 ms (di luar waktu switching eksternal) | Load test |
| NFR-2 | Kapasitas | 2.000 TPS puncak, skalabel hingga 5.000 TPS | Load/stress test |
| NFR-3 | Availability | 99,95% per bulan (~22 menit downtime) | Monitoring SLO |
| NFR-4 | Konsistensi | Tidak ada transaksi ganda atau hilang (exactly-once efek bisnis) | Idempotency test |
| NFR-5 | DR | RPO ≤ 5 menit, RTO ≤ 1 jam | DR drill |
| NFR-6 | Keamanan | Enkripsi in-transit (TLS 1.2+) dan at-rest; autentikasi OAuth2/OIDC | Pentest, review |
| NFR-7 | Audit | Seluruh transaksi tercatat, immutable, disimpan ≥ 5 tahun | Audit review |
| NFR-8 | Observability | Distributed tracing dan alert < 2 menit | Uji alerting |

## 6. Asumsi & Batasan
- Core banking existing tidak diganti, hanya diakses via lapisan integrasi.
- Data nasabah sensitif tetap di on-prem/private cloud.
- Switching antarbank dan QRIS menggunakan infrastruktur nasional (pihak ketiga).

## 7. Di Luar Lingkup
Kartu kredit, pinjaman, dan fitur investasi.
