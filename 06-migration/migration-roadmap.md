# NusaPay: Migration Roadmap (Strangler Fig)

## 1. Konteks & Tujuan
Fungsi transfer dan pembayaran saat ini berjalan di monolit mobile banking
(`LegacyMobileApp`) yang terhubung langsung ke core banking. Tujuan migrasi:
- Memindahkan fungsi ke NusaPay **bertahap**, tanpa big-bang dan tanpa downtime.
- Setiap tahap bisa **di-rollback** dalam hitungan menit.
- Nasabah tidak merasakan perubahan selain peningkatan kecepatan dan stabilitas.

**Di luar lingkup:** penggantian core banking. Core tetap menjadi sistem pencatat
saldo (system of record); NusaPay mengaksesnya lewat integration layer.

## 2. Mengapa Bukan Big-Bang?
| Pendekatan | Risiko | Keputusan |
|------------|--------|-----------|
| Big-bang (ganti semua sekaligus) | Satu kegagalan berdampak ke seluruh nasabah, rollback sulit | Ditolak |
| Paralel penuh jangka panjang | Biaya ganda, data sulit sinkron | Ditolak |
| **Strangler fig** | Risiko terdistribusi, bisa dihentikan/dibalik kapan saja | **Dipilih** |

## 3. Arsitektur Transisi

Kuncinya adalah **routing layer** di API Gateway yang memutuskan permintaan
diarahkan ke sistem lama atau ke NusaPay.

```mermaid
flowchart LR
    app(["Mobile App"])
    gw["API Gateway<br/>(routing + feature flag)"]

    subgraph legacy["Sistem Lama"]
        lm["Legacy Monolith"]
    end

    subgraph new["NusaPay"]
        ts["Transfer Service"]
        qs["QRIS Service"]
        hs["History Service"]
    end

    ig["Integration Layer"]
    core["Core Banking"]

    app --> gw
    gw -->|"fitur yang belum dimigrasi"| lm
    gw -->|"fitur yang sudah dimigrasi<br/>(persentase trafik bertahap)"| ts
    gw --> qs
    gw --> hs
    lm --> core
    ts --> ig --> core
    qs --> ig
```

**Mekanisme kontrol:**
- **Feature flag per fitur dan per segmen nasabah** (karyawan internal, lalu persentase kecil, lalu seluruh nasabah).
- **Canary release:** 1% → 5% → 25% → 50% → 100%, dengan syarat metrik sehat di tiap langkah.
- **Kill switch:** satu perubahan konfigurasi mengembalikan 100% trafik ke sistem lama.

## 4. Fase Migrasi

```mermaid
gantt
    title Roadmap Migrasi NusaPay (indikatif)
    dateFormat  YYYY-MM-DD
    axisFormat  %b %Y
    section Fase 0
    Fondasi (gateway, CI/CD, observability, integration layer) :f0, 2027-01-01, 90d
    section Fase 1
    History / Read-only (risiko terendah)                      :f1, after f0, 60d
    section Fase 2
    Notifikasi & Fraud Check (event-driven)                     :f2, after f1, 75d
    section Fase 3
    Transfer sesama bank                                        :f3, after f2, 90d
    section Fase 4
    Transfer antarbank + QRIS                                   :f4, after f3, 105d
    section Fase 5
    Dekomisi fitur lama & optimasi                              :f5, after f4, 60d
```

| Fase | Cakupan | Alasan urutan | Kriteria selesai (exit criteria) |
|------|---------|---------------|----------------------------------|
| **0. Fondasi** | API Gateway, routing/feature flag, service mesh, CI/CD, observability, integration layer, vault, Kafka | Semua fase berikutnya bergantung padanya | Pipeline berjalan, dashboard SLO aktif, DR drill awal berhasil |
| **1. History (read-only)** | Riwayat dan status transaksi | Tidak mengubah saldo, risiko terendah; melatih proses migrasi | 100% trafik baca lewat NusaPay, hasil identik dengan sistem lama (shadow compare) |
| **2. Notifikasi & Fraud** | Notification Service, Fraud Check (mode shadow dulu) | Berbasis event, kegagalan tidak menggagalkan transaksi | Notifikasi terkirim ≥ 99,9%, fraud shadow tidak melewatkan kasus yang ditangkap sistem lama |
| **3. Transfer sesama bank** | Transfer internal (debit/kredit di core) | Alur uang pertama tetapi tanpa pihak eksternal | Selisih rekonsiliasi 0 selama 30 hari, tanpa transaksi ganda |
| **4. Antarbank + QRIS** | Integrasi switching dan QRIS | Paling kompleks (pihak ketiga, status UNKNOWN) | SLO terpenuhi 2 siklus gajian, sertifikasi dengan penyelenggara lulus |
| **5. Dekomisi** | Matikan fungsi lama, arsipkan data, optimasi biaya | Menutup utang teknis | Tidak ada trafik ke fungsi lama selama 60 hari |

> Durasi di atas hanya contoh. Sesuaikan dengan ukuran tim, dan beri buffer
> untuk musim puncak (gajian akhir bulan, Lebaran, Harbolnas): **hindari cutover besar pada periode tersebut (change freeze).**

## 5. Strategi Data

Prinsip: **core banking tetap sumber kebenaran saldo.** NusaPay hanya memiliki data transaksinya sendiri.

| Data | Pendekatan |
|------|-----------|
| Saldo & rekening | Tidak dimigrasi; diakses via integration layer |
| Riwayat transaksi lama | Backfill ke History DB (batch, terenkripsi, diverifikasi dengan checksum dan jumlah baris) |
| Transaksi baru | Ditulis ke Transaction DB NusaPay, event ke Kafka |
| Masa transisi | **Dual-read:** riwayat gabungan dari data lama dan baru; tidak ada dual-write ke dua sumber kebenaran |
| Konfigurasi (limit, template) | Dimigrasi lewat skrip yang bisa diulang (idempotent) |

**Verifikasi sebelum menaikkan trafik:**
1. **Shadow traffic:** permintaan produksi disalin ke NusaPay, responsnya dibandingkan dengan sistem lama tanpa memengaruhi nasabah.
2. **Parallel run + rekonsiliasi:** hasil kedua sistem dibandingkan secara otomatis.
3. **Data quality check:** jumlah, total nominal, dan sampel acak.

## 6. Rencana Rollback

| Pemicu | Tindakan | Target waktu |
|--------|----------|--------------|
| Error rate melebihi ambang di fase canary | Kill switch: kembalikan trafik ke sistem lama | < 5 menit |
| Selisih rekonsiliasi ditemukan | Hentikan kenaikan trafik, investigasi, rollback jika terkait kode baru | < 15 menit |
| Insiden keamanan | Isolasi layanan, kembalikan trafik, aktifkan runbook insiden | < 15 menit |

**Syarat agar rollback aman:**
- Sistem lama tetap berjalan dan terawat sampai Fase 5.
- Transaksi yang dibuat lewat NusaPay tetap terlihat di riwayat saat trafik dikembalikan (karena dual-read).
- Operasi finansial yang sedang berjalan (`PENDING/UNKNOWN`) diselesaikan oleh job rekonsiliasi, bukan dibatalkan paksa.

## 7. Gerbang Keputusan (Go/No-Go) per Kenaikan Trafik

Trafik dinaikkan hanya jika **semua** terpenuhi selama periode observasi (misalnya 3-7 hari kerja):

- [ ] Success rate transaksi ≥ SLO (99,95%)
- [ ] Latency p95 < 500 ms
- [ ] Selisih rekonsiliasi = 0
- [ ] Tidak ada insiden Sev-1/Sev-2 terbuka terkait komponen baru
- [ ] Tim operasi siap (runbook diperbarui, on-call terjadwal)
- [ ] Persetujuan dari Business Owner, Risk, dan Security

## 8. Organisasi & Perubahan

| Aspek | Rencana |
|-------|---------|
| Tim | Tim per layanan (you build it, you run it), satu tim platform untuk gateway/mesh/observability |
| Skill | Pelatihan Kubernetes, Kafka, observability; pairing dengan engineer sistem lama |
| Pengetahuan sistem lama | Dokumentasikan perilaku lama (termasuk edge case tak tertulis) sebelum dimigrasi; libatkan engineer senior sistem lama |
| Komunikasi | Update rutin ke stakeholder; pemberitahuan ke Customer Service sebelum tiap rilis |
| Regulator | Konsultasikan perubahan material sesuai ketentuan yang berlaku |

## 9. Risiko Migrasi

| Risiko | Dampak | Mitigasi |
|--------|--------|----------|
| Perilaku tersembunyi sistem lama tidak terdokumentasi | Regresi fungsional | Shadow traffic, parallel run, wawancara engineer lama |
| Sistem lama dan baru tidak konsisten | Riwayat/saldo membingungkan | Core sebagai satu-satunya sumber saldo, dual-read, rekonsiliasi |
| Tim kewalahan menjaga dua sistem | Burnout, kualitas turun | Batasi work in progress, jadwalkan dekomisi tegas |
| Migrasi berhenti di tengah (dua sistem selamanya) | Biaya ganda | Exit criteria dan tanggal dekomisi dengan sponsor eksekutif |
| Cutover bertepatan dengan puncak trafik | Outage berdampak besar | Change freeze periode puncak |
| Ketergantungan jadwal pihak ketiga (switching/QRIS) | Fase 4 mundur | Mulai koordinasi dan sertifikasi sejak Fase 2 |

## 10. Indikator Keberhasilan
- 0 outage yang disebabkan migrasi
- Time-to-market fitur baru ≤ 6 minggu (BG-2)
- Penurunan insiden terkait kapasitas saat puncak (BG-1)
- Biaya sistem lama berhasil dimatikan sesuai rencana