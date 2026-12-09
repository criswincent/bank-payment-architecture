# ADR-004: Strategi Disaster Recovery (Warm Standby)

- **Status:** Accepted
- **Tanggal:** 2026-12-09
- **Pengambil keputusan:** Solution Architect, Head of IT Operations, Risk & Compliance
- **Terkait:** NFR-3, NFR-5, ADR-001, ADR-002, [Resilience & DR](../05-resilience/resilience-and-dr.md)

## Konteks
NusaPay memproses transfer dan pembayaran QRIS yang kritis bagi nasabah dan
diatur regulator. Jika data center utama tidak tersedia (kebakaran, gangguan
listrik/jaringan, kegagalan massal), layanan harus pulih dalam batas waktu
yang disepakati dan dengan kehilangan data minimal.

Target dari requirements:
- **RTO ≤ 1 jam** (waktu maksimum layanan pulih)
- **RPO ≤ 5 menit** (kehilangan data maksimum yang dapat diterima)
- **Availability 99,95%** per bulan

Kendala:
- Data transaksi bersifat finansial, sehingga konsistensi lebih penting daripada kecepatan.
- Anggaran terbatas; biaya DR yang tidak proporsional akan sulit disetujui.
- Core banking dan switching adalah pihak/sistem eksternal yang memiliki
  rencana DR sendiri dan tidak sepenuhnya kita kendalikan.

## Faktor Keputusan (Decision Drivers)
1. Memenuhi RTO ≤ 1 jam dan RPO ≤ 5 menit secara realistis dan teruji.
2. Biaya DR proporsional terhadap risiko bisnis.
3. Kompleksitas operasional yang dapat dikelola tim.
4. Risiko inkonsistensi data (split-brain, transaksi ganda) harus minimal.
5. Dapat diuji secara berkala tanpa mengganggu produksi.

## Opsi yang Dipertimbangkan

| Opsi | Deskripsi | RTO tipikal | RPO tipikal | Biaya relatif | Kompleksitas |
|------|-----------|-------------|-------------|---------------|--------------|
| **A. Backup & restore** | Backup dipulihkan di lokasi lain saat bencana | Jam hingga hari | Jam | Rendah | Rendah |
| **B. Pilot light** | Hanya komponen inti (database) menyala di DR; aplikasi dibangun saat bencana | 1-4 jam | Menit | Rendah-sedang | Sedang |
| **C. Warm standby** | Seluruh stack berjalan di DR dengan kapasitas diperkecil; di-scale up saat failover | 15-60 menit | Menit | Sedang | Sedang |
| **D. Active-active** | Dua data center melayani trafik bersamaan | Mendekati 0 | Mendekati 0 | Tinggi | Tinggi |

### Analisis singkat
- **A** tidak memenuhi RTO 1 jam; membangun ulang lingkungan dari backup memakan waktu terlalu lama.
- **B** berpotensi melewati RTO karena aplikasi, Kafka, dan konfigurasi harus dibangun saat krisis, saat tim paling tertekan.
- **C** memenuhi target dengan margin yang wajar karena semua komponen sudah terpasang, terkonfigurasi, dan dapat diuji rutin.
- **D** memberi RTO terbaik, tetapi untuk data transaksional kita harus menangani replikasi sinkron lintas lokasi (latency naik) atau konflik penulisan (risiko inkonsistensi). Biaya dan kompleksitasnya melebihi kebutuhan target saat ini.

## Keputusan
Memilih **opsi C: warm standby** dengan rincian berikut.

| Komponen | Keputusan |
|----------|-----------|
| Database | Replikasi asinkron ke DC DR; target replication lag < 1 menit, alert jika melampaui ambang |
| Kafka | Mirroring topik penting ke DC DR |
| Aplikasi | Berjalan di DC DR dengan kapasitas diperkecil; autoscale saat failover |
| Trafik | GSLB/DNS failover, pengalihan dilakukan setelah keputusan manusia |
| Keputusan failover | **Manual oleh Incident Commander**, bukan otomatis penuh |
| Pengujian | DR drill minimal 2× setahun, restore test backup bulanan |
| Pemulihan data pasca-failover | Rekonsiliasi dengan core banking dan switching untuk jendela waktu RPO |

## Alasan Failover Tidak Otomatis Penuh
Failover otomatis pada sistem transaksional berisiko:
- **False positive** (gangguan jaringan sesaat dianggap bencana).
- **Split-brain**, yaitu dua data center sama-sama merasa menjadi primary dan menerima penulisan.

Biaya satu failover yang salah (potensi transaksi ganda atau data tidak konsisten)
lebih besar daripada menunggu beberapa menit untuk keputusan manusia.
Detektor dan alert tetap otomatis; yang manual hanya keputusan akhirnya.

## Anggaran Waktu RTO (60 menit)

| Tahap | Alokasi |
|-------|---------|
| Deteksi dan keputusan failover | 10 menit |
| Promosi database replika | 10 menit |
| Scale up aplikasi dan aktivasi Kafka consumer | 15 menit |
| Pengalihan trafik | 10 menit |
| Validasi (smoke test, cek rekonsiliasi) | 10 menit |
| Cadangan waktu (buffer) | 5 menit |

Anggaran ini diverifikasi lewat DR drill; jika hasil drill menunjukkan tahap
tertentu melampaui alokasi, prosedur atau otomasi tahap itu diperbaiki.

## Konsekuensi

**Positif**
- Memenuhi target RTO/RPO dengan biaya yang proporsional.
- Seluruh komponen sudah terpasang di DR sehingga dapat diuji secara nyata.
- Risiko split-brain dan false failover ditekan lewat keputusan manusia.

**Negatif / Trade-off**
- Ada biaya tetap untuk menjalankan kapasitas DR yang sebagian besar waktu tidak melayani trafik.
- Replikasi asinkron berarti **potensi kehilangan data hingga nilai RPO**; harus ditutup dengan rekonsiliasi.
- Failover memerlukan tim yang terlatih dan tersedia 24/7.
- Failback (kembali ke DC utama) adalah prosedur tersendiri yang kompleks dan harus direncanakan.

## Risiko & Mitigasi

| Risiko | Mitigasi |
|--------|----------|
| Replication lag melampaui RPO saat bencana | Monitoring dan alert lag; kapasitas jaringan antar DC dipantau |
| Kapasitas DR tidak cukup saat beban puncak | Autoscale terukur, load test di DR, reservasi kapasitas |
| Konfigurasi DR menyimpang dari produksi (drift) | Infrastructure as Code; pipeline yang sama untuk kedua lokasi |
| Tim tidak siap saat kejadian nyata | DR drill terjadwal, rotasi peserta, runbook diperbarui setiap drill |
| Ketergantungan pada DR pihak ketiga (core, switching) | Kontrak SLA, uji bersama jika memungkinkan, mode degradasi |
| Kredensial/kunci tidak tersedia di DR | Replikasi vault terenkripsi, prosedur dual control teruji |

## Kriteria Peninjauan Ulang
Keputusan ini ditinjau ulang jika:
- Target RTO/RPO diperketat (misalnya RTO < 15 menit) → pertimbangkan active-active.
- Hasil DR drill berulang kali gagal memenuhi RTO.
- Biaya DR tidak lagi proporsional terhadap volume transaksi.
- Regulator menetapkan persyaratan DR baru.

## Catatan
Angka waktu pada tabel RTO adalah **asumsi desain** untuk latihan portofolio dan
perlu divalidasi lewat pengujian pada implementasi nyata.