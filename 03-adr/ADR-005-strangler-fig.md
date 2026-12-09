# ADR-005: Migrasi dengan Pola Strangler Fig

- **Status:** Accepted
- **Tanggal:** 2026-12-09
- **Pengambil keputusan:** Solution Architect, Head of Digital Banking, Head of IT Operations, Risk & Compliance
- **Terkait:** BG-1, BG-2, BG-3, [Migration Roadmap](../06-migration/migration-roadmap.md), ADR-004

## Konteks
Fungsi transfer dan pembayaran saat ini berjalan di monolit mobile banking
yang terhubung langsung ke core banking. Sistem ini melayani jutaan
nasabah dan tidak boleh mengalami downtime berkepanjangan.

Kita perlu memindahkan fungsi tersebut ke arsitektur NusaPay. Pertanyaannya:
**bagaimana cara berpindah** tanpa membahayakan layanan yang sedang berjalan?

Kendala:
- Perilaku sistem lama mengandung banyak aturan tak tertulis dan edge case.
- Transaksi keuangan menuntut akurasi; kesalahan berdampak langsung ke nasabah
  dan reputasi.
- Ada periode trafik puncak (gajian, Lebaran, Harbolnas) saat perubahan berisiko tinggi.
- Core banking tidak diganti dan tetap menjadi sumber kebenaran saldo.

## Faktor Keputusan
1. Risiko terhadap nasabah dan operasional harus dapat dikontrol dan dibalik (rollback).
2. Tidak ada downtime yang terencana untuk nasabah.
3. Pembelajaran bertahap: kegagalan kecil lebih baik daripada kegagalan besar.
4. Biaya dan durasi masih dapat diterima.
5. Perilaku sistem lama dapat diverifikasi terhadap sistem baru.

## Opsi yang Dipertimbangkan

| Opsi | Deskripsi | Risiko | Rollback | Durasi | Biaya |
|------|-----------|--------|----------|--------|-------|
| **A. Big-bang** | Mengganti seluruh sistem sekaligus pada satu tanggal cutover | Sangat tinggi | Sulit, sering tidak realistis | Singkat di atas kertas | Rendah di awal, risiko biaya besar |
| **B. Paralel jangka panjang** | Kedua sistem berjalan penuh dalam waktu lama, nasabah dipindah per kelompok | Sedang | Mudah | Panjang | Tinggi (biaya ganda, data sulit sinkron) |
| **C. Strangler fig** | Fungsi dipindahkan satu per satu di balik routing layer; sistem lama "dicekik" perlahan hingga dimatikan | Rendah-sedang, terdistribusi | Cepat, per fitur | Menengah-panjang | Sedang |
| **D. Rewrite total di samping lalu switch** | Membangun sistem baru terpisah selama berbulan-bulan, lalu pindah | Tinggi | Sulit | Panjang | Tinggi |

### Analisis singkat
- **A dan D** menumpuk seluruh risiko pada satu titik waktu, sementara umpan balik
  dari produksi baru datang setelah semuanya terlanjur berubah.
- **B** menjaga keamanan tetapi menimbulkan biaya ganda dan masalah sinkronisasi
  data yang berkepanjangan.
- **C** memungkinkan setiap fungsi divalidasi dengan trafik nyata secara bertahap
  dan dibalik dalam hitungan menit.

## Keputusan
Memilih **opsi C: strangler fig**, dengan mekanisme berikut.

| Aspek | Keputusan |
|-------|-----------|
| Routing | API Gateway mengarahkan permintaan ke sistem lama atau NusaPay berdasarkan feature flag per fitur dan per segmen nasabah |
| Peluncuran | Canary bertahap: karyawan internal → 1% → 5% → 25% → 50% → 100% |
| Urutan | Dari risiko terendah: History (read-only) → Notifikasi & Fraud → Transfer sesama bank → Transfer antarbank & QRIS → Dekomisi |
| Validasi | Shadow traffic dan parallel run dengan rekonsiliasi otomatis sebelum trafik dinaikkan |
| Data | Core banking tetap sumber kebenaran saldo; dual-read tanpa dual-write ke dua sumber kebenaran |
| Rollback | Kill switch di gateway, target < 5 menit; sistem lama dipertahankan sampai fase dekomisi |
| Gerbang keputusan | Kenaikan trafik hanya jika SLO, rekonsiliasi, dan kesiapan operasi terpenuhi |
| Penutupan | Setiap fase memiliki exit criteria; fase dekomisi memiliki tanggal target dan sponsor eksekutif |
| Change freeze | Tidak ada cutover besar pada periode trafik puncak |

## Konsekuensi

**Positif**
- Risiko terdistribusi dan dapat dibalik cepat; dampak kegagalan terbatas pada persentase kecil nasabah.
- Tim belajar dari produksi sejak fase awal yang berisiko rendah.
- Tidak ada downtime terencana.
- Setiap fase menghasilkan nilai nyata dan dapat dihentikan bila prioritas berubah.

**Negatif / Trade-off**
- Durasi total lebih panjang dibanding big-bang.
- Selama masa transisi, **dua sistem harus dipelihara** (biaya dan beban tim).
- Routing layer dan mekanisme dual-read menambah kompleksitas sementara.
- Konsistensi pengalaman nasabah harus dijaga selama sebagian fitur lama dan sebagian baru.

## Risiko & Mitigasi

| Risiko | Mitigasi |
|--------|----------|
| Migrasi mandek di tengah, dua sistem hidup selamanya | Exit criteria per fase, tanggal dekomisi, sponsor eksekutif, pelacakan biaya sistem ganda |
| Perilaku tersembunyi sistem lama terlewat | Shadow traffic, parallel run, wawancara engineer sistem lama, dokumentasi edge case |
| Inkonsistensi data antara dua sistem | Core sebagai satu-satunya sumber saldo, rekonsiliasi otomatis, tanpa dual-write |
| Tim kewalahan menjaga dua sistem | Batasi work in progress, tim platform khusus, prioritas jelas |
| Cutover bertepatan dengan puncak trafik | Change freeze pada periode puncak |
| Jadwal pihak ketiga (switching/QRIS) mundur | Mulai koordinasi dan sertifikasi sejak fase awal |

## Kriteria Peninjauan Ulang
- Dua fase berturut-turut melewati jadwal secara signifikan.
- Biaya pemeliharaan dua sistem melampaui anggaran yang disepakati.
- Sistem lama mengalami kegagalan kritis sehingga percepatan migrasi diperlukan.
- Strategi bisnis berubah (misalnya penggantian core banking).

## Catatan
Durasi dan urutan fase pada roadmap adalah **asumsi ilustratif** untuk latihan
portofolio dan perlu disesuaikan dengan kapasitas tim serta kalender operasional
di implementasi nyata.