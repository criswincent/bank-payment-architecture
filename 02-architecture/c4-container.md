# C4 Level 2: Container Diagram NusaPay

```mermaid
flowchart TB
    nasabah(["👤 Nasabah<br/>Mobile App"])

    subgraph nusapay["NusaPay (batas sistem)"]
        direction TB
        gw["<b>API Gateway</b><br/>Rate limit, OAuth2/OIDC,<br/>routing, WAF"]

        subgraph svc["Layanan Aplikasi (Kubernetes)"]
            transfer["<b>Transfer Service</b><br/>Validasi, debit, orkestrasi transfer"]
            qrissvc["<b>QRIS Payment Service</b><br/>Parsing QR, pembayaran merchant"]
            history["<b>History Service</b><br/>Riwayat & status transaksi"]
            notifsvc["<b>Notification Service</b><br/>Push/SMS, template pesan"]
            fraudsvc["<b>Fraud Check Service</b><br/>Rule engine + scoring"]
        end

        kafka[["<b>Kafka</b><br/>Event broker"]]
        txdb[("<b>Transaction DB</b><br/>PostgreSQL + outbox table")]
        histdb[("<b>History DB</b><br/>Read model")]
        cache[("<b>Redis</b><br/>Idempotency key, session")]
        audit[("<b>Audit Log Store</b><br/>Immutable, WORM")]
    end

    core["Core Banking<br/>(via integration layer)"]
    switching["Switching Antarbank"]
    qrisext["Penyelenggara QRIS"]
    pushgw["Push/SMS Gateway"]

    nasabah -->|"HTTPS / TLS 1.2+"| gw
    gw --> transfer
    gw --> qrissvc
    gw --> history

    transfer -->|"cek & simpan key"| cache
    transfer -->|"tulis transaksi + outbox<br/>(1 transaksi DB)"| txdb
    transfer -->|"sinkron: skoring awal"| fraudsvc
    transfer -->|"debit/kredit (sinkron)"| core
    transfer -->|"kirim antarbank"| switching
    qrissvc --> qrisext
    qrissvc --> txdb

    txdb -.->|"outbox relay"| kafka
    kafka -.->|"TransferCompleted"| notifsvc
    kafka -.->|"TransferCompleted"| history
    kafka -.->|"semua event"| audit
    kafka -.->|"analisis lanjutan"| fraudsvc

    history --> histdb
    notifsvc --> pushgw
```

**Legenda:** garis solid = sinkron (request/response), garis putus-putus = asinkron (event).

## Penjelasan Singkat

| Container | Tanggung jawab | Alasan terpisah |
|-----------|----------------|-----------------|
| API Gateway | Pintu masuk tunggal, autentikasi, rate limiting | Keamanan terpusat |
| Transfer Service | Inti alur uang, konsistensi transaksi | Paling kritis, perlu isolasi dan skala sendiri |
| Fraud Check Service | Skoring risiko | Aturan sering berubah, dikelola tim Risk |
| Notification Service | Kirim pesan | Boleh gagal tanpa menggagalkan transfer |
| History Service | Read model riwayat | Beban baca tinggi, dipisah dari jalur tulis (CQRS ringan) |
| Audit Log Store | Catatan permanen | Kebutuhan regulasi (NFR-7) |