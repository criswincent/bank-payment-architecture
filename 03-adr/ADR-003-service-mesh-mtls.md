# ADR-003: mTLS antar Layanan dengan Service Mesh (Zero Trust)

- **Status:** Accepted
- **Tanggal:** 2026-12-09
- **Pengambil keputusan:** Solution Architect, Security Architect, Head of Platform Engineering
- **Terkait:** NFR-6, [Security Architecture](../04-security/security-architecture.md), ADR-001

## Konteks
NusaPay terdiri dari beberapa layanan (Transfer, QRIS, History, Notification,
Fraud Check) yang saling berkomunikasi di dalam cluster Kubernetes. Layanan
tersebut menangani data finansial dan memicu pergerakan uang.

Pertanyaan desain: apakah cukup mengandalkan **jaringan privat dan segmentasi
jaringan**, atau setiap layanan juga harus **memverifikasi identitas lawan
bicaranya** secara kriptografis?

Pertimbangan:
- Jika satu layanan diretas, penyerang bisa mencoba memanggil layanan lain
  dari dalam jaringan (lateral movement).
- Regulasi dan praktik keamanan perbankan mendorong pendekatan berlapis
  dan prinsip zero trust.
- Jumlah layanan akan bertambah seiring migrasi, sehingga pengelolaan
  sertifikat manual tidak akan berkelanjutan.

## Faktor Keputusan
1. Mencegah lateral movement jika satu layanan terkompromi.
2. Enkripsi seluruh lalu lintas internal (data in-transit).
3. Otorisasi yang jelas: siapa boleh memanggil siapa.
4. Beban operasional dan latency tambahan harus terkelola.
5. Tidak membebani developer untuk mengurus sertifikat di tiap layanan.

## Opsi yang Dipertimbangkan

| Opsi | Deskripsi | Keamanan | Beban operasional | Catatan |
|------|-----------|----------|-------------------|---------|
| **A. Jaringan privat saja** | Mengandalkan segmentasi jaringan dan firewall | Sedang | Rendah | Lalu lintas internal tidak terenkripsi; identitas layanan tidak diverifikasi |
| **B. TLS di tiap aplikasi (manual)** | Setiap layanan mengelola sertifikat sendiri | Tinggi | Tinggi | Rotasi sertifikat rawan lupa dan tidak konsisten |
| **C. Service mesh dengan mTLS otomatis** | Sidecar/proxy mengelola mTLS dan sertifikat berumur pendek | Tinggi | Sedang | Komponen tambahan yang harus dikelola |
| **D. mTLS hanya untuk layanan kritis** | Mesh sebagian (Transfer, QRIS, Fraud) | Sedang-tinggi | Sedang | Zona abu-abu sulit dijelaskan dan diaudit |

## Keputusan
Memilih **opsi C: service mesh dengan mTLS otomatis untuk seluruh layanan**,
dikombinasikan dengan **authorization policy per layanan** dan **network policy**
Kubernetes (default deny).

| Aspek | Keputusan |
|-------|-----------|
| Enkripsi | mTLS wajib (mode strict) untuk semua komunikasi antar layanan |
| Identitas | Setiap layanan memiliki identitas sendiri (service account) dan sertifikat berumur pendek |
| Rotasi sertifikat | Otomatis oleh mesh, tanpa campur tangan developer |
| Otorisasi | Policy eksplisit, misalnya hanya Transfer Service yang boleh memanggil Fraud Check sinkron |
| Jaringan | Network policy default deny; hanya jalur yang diizinkan yang terbuka |
| Observability | Metrics dan tracing dari mesh dipakai untuk memantau antar layanan |
| Rollout | Mulai mode *permissive* di staging, lalu *strict* setelah semua layanan terverifikasi |

## Konsekuensi

**Positif**
- Penyerang yang menguasai satu layanan tidak otomatis bisa memanggil layanan lain.
- Semua lalu lintas internal terenkripsi tanpa perubahan kode aplikasi.
- Sertifikat dirotasi otomatis sehingga risiko sertifikat kedaluwarsa berkurang.
- Kebijakan akses terdokumentasi sebagai kode dan mudah diaudit.

**Negatif / Trade-off**
- Latency bertambah tipis (proxy dan handshake); perlu diukur terhadap NFR-1.
- Konsumsi resource bertambah (sidecar di setiap pod).
- Kompleksitas operasional naik; tim butuh keahlian mesh dan troubleshooting-nya.
- Mesh menjadi komponen kritis baru; kegagalan control plane harus diantisipasi.

## Risiko & Mitigasi

| Risiko | Mitigasi |
|--------|----------|
| Control plane mesh gagal | Deploy HA multi-replika; data plane tetap berjalan dengan konfigurasi terakhir |
| Sertifikat gagal dirotasi | Alert pada masa berlaku sertifikat; uji rotasi berkala |
| Latency melampaui target | Load test sejak awal; tuning, dan evaluasi mode tanpa sidecar bila perlu |
| Salah konfigurasi policy memutus layanan | Rollout bertahap, policy diuji di staging, dikelola lewat GitOps |
| Tim kurang pengalaman | Pelatihan, runbook, dan dukungan tim platform |

## Kriteria Peninjauan Ulang
- Overhead latency atau biaya resource terbukti tidak proporsional.
- Jumlah layanan tetap sangat kecil sehingga mesh tidak lagi sepadan.
- Muncul alternatif yang lebih ringan dengan jaminan keamanan setara.

## Catatan
Keputusan ini berlaku untuk lalu lintas **antar layanan internal**. Lalu lintas
dari nasabah dan partner eksternal diatur terpisah di API Gateway
(OAuth2, TLS, dan mTLS untuk partner).