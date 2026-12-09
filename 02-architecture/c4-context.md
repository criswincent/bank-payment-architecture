# C4 Level 1: System Context NusaPay

```mermaid
flowchart TB
    nasabah(["👤 Nasabah<br/>Pengguna mobile banking"])
    cs(["🎧 Customer Service<br/>Menangani komplain transaksi"])
    risk(["🛡️ Tim Risk & Fraud<br/>Memantau transaksi mencurigakan"])

    nusapay["<b>NusaPay</b><br/>Platform transfer &<br/>pembayaran QRIS"]

    core["Core Banking NusaBank<br/>(sistem existing)"]
    switching["Switching Antarbank<br/>(infrastruktur nasional)"]
    qris["Penyelenggara QRIS<br/>(infrastruktur nasional)"]
    notif["Layanan Notifikasi<br/>(Push / SMS Gateway)"]
    fraud["Sistem Fraud Engine"]

    nasabah -->|"Transfer, bayar QRIS,<br/>lihat riwayat"| nusapay
    cs -->|"Cek status transaksi"| nusapay
    risk -->|"Review & blokir"| nusapay

    nusapay -->|"Debit/kredit rekening"| core
    nusapay -->|"Kirim transfer antarbank"| switching
    nusapay -->|"Proses pembayaran QR"| qris
    nusapay -->|"Kirim notifikasi"| notif
    nusapay -->|"Skoring risiko"| fraud
```