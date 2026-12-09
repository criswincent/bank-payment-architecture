# ADR-001: Pola Komunikasi untuk Pemrosesan Transfer

- **Status:** Accepted
- **Tanggal:** 2026-12-08
- **Pengambil keputusan:** Solution Architect, Tech Lead Payment

## Konteks
Proses transfer melibatkan beberapa langkah: validasi, fraud check, debit,
pengiriman ke switching, pencatatan, dan notifikasi. Ada sistem eksternal
yang bisa lambat atau gagal. Kita butuh keandalan tinggi dan tidak boleh
ada transaksi ganda saat terjadi retry.

## Opsi
1. **Sinkron penuh (REST berantai):** sederhana, tetapi kegagalan satu
   layanan merambat ke seluruh alur dan latency menumpuk.
2. **Asinkron penuh (event-driven):** tahan gagal dan mudah diskalakan,
   tetapi nasabah butuh respons langsung dan alurnya lebih sulit dilacak.
3. **Hibrida:** langkah kritis (validasi, debit) sinkron; langkah turunan
   (notifikasi, pencatatan analitik, fraud scoring lanjutan) asinkron via
   event broker.

## Keputusan
Memilih **opsi 3 (hibrida)**. Langkah yang memengaruhi saldo dan butuh
jawaban langsung berjalan sinkron dengan idempotency key. Langkah turunan
dipublikasikan sebagai event ke Kafka.

## Konsekuensi
**Positif**
- Notifikasi dan analitik tidak memperlambat transaksi.
- Kegagalan layanan non-kritis tidak menggagalkan transfer.
- Kapasitas tiap layanan dapat diskalakan terpisah.

**Negatif / Trade-off**
- Kompleksitas operasional bertambah (cluster Kafka, monitoring).
- Perlu desain idempotency dan outbox pattern agar event tidak hilang.
- Tim butuh pemahaman eventual consistency.

## Risiko & Mitigasi
| Risiko | Mitigasi |
|--------|----------|
| Event hilang saat layanan crash | Transactional outbox pattern |
| Pesan diproses dua kali | Consumer idempotent |
| Kafka down | Cluster multi-broker, replikasi lintas zona |

## Opsi yang Dipertimbangkan Ulang Nanti
Jika volume turun drastis, modular monolith dengan queue sederhana bisa
lebih murah.