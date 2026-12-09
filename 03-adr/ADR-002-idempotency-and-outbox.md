# ADR-002: Idempotency Key dan Transactional Outbox untuk Transfer

- **Status:** Accepted
- **Tanggal:** 2026-12-08
- **Terkait:** ADR-001, NFR-4 (tidak ada transaksi ganda/hilang)

## Konteks
Jaringan mobile tidak stabil. Nasabah bisa menekan tombol "Kirim" dua kali,
atau aplikasi melakukan retry otomatis saat timeout. Tanpa perlindungan,
satu niat transfer bisa mendebit saldo dua kali. Selain itu, kita perlu
memublikasikan event ke Kafka setelah transaksi tersimpan; jika layanan
crash di antara kedua langkah itu, event bisa hilang atau data tidak
konsisten (dual-write problem).

## Masalah yang Diselesaikan
1. **Duplikasi request** dari retry atau double-tap.
2. **Dual-write:** menulis ke database dan ke Kafka tidak bisa atomik.

## Opsi
**Untuk duplikasi:**
- A. Mengandalkan UI men-disable tombol → tidak cukup, retry bisa terjadi di level jaringan.
- B. **Idempotency key** dari client, divalidasi di server. ✅

**Untuk dual-write:**
- C. Tulis DB lalu publish Kafka langsung → event bisa hilang saat crash.
- D. Two-phase commit lintas DB dan Kafka → kompleks dan lambat.
- E. **Transactional outbox + relay** ✅

## Keputusan

### Idempotency
- Client mengirim header `Idempotency-Key` (UUID) per niat transfer.
- Server menyimpan `key → hasil` di Redis (TTL 24 jam) dan unique constraint
  di database sebagai pengaman kedua.
- Request dengan key yang sama mengembalikan hasil sebelumnya, tanpa
  memproses ulang.
- Key sama tetapi payload berbeda ditolak (HTTP 422).

### Transactional Outbox
- Perubahan data transaksi dan record event disimpan dalam **satu transaksi
  database lokal** (tabel `outbox`).
- Proses relay terpisah (misalnya Debezium CDC) membaca tabel outbox dan
  mengirimnya ke Kafka dengan at-least-once delivery.
- Consumer dibuat **idempotent** (cek `event_id` yang sudah diproses).

## Alur Singkat
1. Client kirim transfer + `Idempotency-Key`.
2. Server cek key; jika sudah ada, kembalikan hasil lama.
3. Dalam satu DB transaction: simpan transaksi dan baris outbox.
4. Relay mengirim event ke Kafka.
5. Consumer (notifikasi, history, audit) memproses; duplikat diabaikan.

## Konsekuensi
**Positif**
- Retry aman, nasabah tidak terdebit dua kali.
- Tidak ada event hilang meski layanan crash.
- Tidak perlu distributed transaction.

**Negatif / Trade-off**
- Event bisa terlambat beberapa ratus ms (eventual consistency).
- Tabel outbox perlu pembersihan berkala.
- Menambah komponen operasional (relay/CDC) yang perlu dimonitor.
- Semua consumer wajib idempotent, ini harus jadi standar tim.

## Risiko & Mitigasi
| Risiko | Mitigasi |
|--------|----------|
| Redis kehilangan data key | Unique constraint di DB sebagai pengaman akhir |
| Relay lag tinggi | Alert pada lag outbox, autoscale relay |
| Outbox membengkak | Job purge untuk event yang sudah terkirim |
| Core banking sudah mendebit tetapi respons timeout | Rekonsiliasi berkala dan status `PENDING` yang diselesaikan oleh job reconcile |