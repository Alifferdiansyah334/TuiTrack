<p align="center">
  <img src="src/main.jpeg" alt="Pratinjau TuiTrack" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Rust-2024_edition-000000?style=for-the-badge&logo=rust" alt="Rust" />
  <img src="https://img.shields.io/badge/Ratatui-0.29-1f6feb?style=for-the-badge" alt="Ratatui" />
  <img src="https://img.shields.io/badge/Crossterm-0.28-0f766e?style=for-the-badge" alt="Crossterm" />
  <img src="https://img.shields.io/badge/Reqwest-Binance_client-b45309?style=for-the-badge" alt="Reqwest" />
  <img src="https://img.shields.io/badge/Serde-local_storage-7c3aed?style=for-the-badge" alt="Serde" />
</p>

# TuiTrack

**TuiTrack** adalah dashboard pribadi berbasis terminal (TUI) yang ditulis dengan Rust untuk mencatat keuangan, melacak pekerjaan, menyimpan catatan rahasia, dan memantau pasar Binance — semuanya dalam satu workspace yang dikendalikan keyboard dan menyimpan data secara lokal.

## Fitur Utama

- Mencatat pengeluaran, tabungan, pemasukan, saldo saat ini, dan target keuangan dari satu antarmuka.
- Mengelola tugas/pekerjaan beserta progresnya tanpa berpindah aplikasi.
- Menyimpan catatan rahasia secara lokal dengan proteksi passkey.
- Memantau watchlist Binance (harga 24 jam, grafik candlestick per interval) dan saldo akun spot.
- Ganti tema (Forest, Amber, Ocean, Mono) dan bahasa (Indonesia, English) langsung di dalam TUI.
- Data runtime tetap lokal; `.env` dan `expenses.json` sudah diabaikan git.

## Modul

| Modul | Fungsi |
| --- | --- |
| Expense Tracker | Catat pengeluaran, tabungan, pemasukan, kategori, deskripsi, dan tanggal |
| Balance + Targets | Lacak saldo saat ini dan tetapkan target tabungan atau total saldo |
| Work Tracker | Kelola item pekerjaan dan progresnya langsung dari terminal |
| Secret Notes | Simpan catatan terkunci secara lokal dengan proteksi passkey |
| Binance Tracker | Muat harga watchlist, data grafik berdasarkan interval, dan snapshot akun |

## Tech Stack

| Lapisan | Tools |
| --- | --- |
| Bahasa | Rust (edition 2024) |
| Terminal UI | `ratatui`, `crossterm` |
| HTTP + API | `reqwest` (blocking, rustls-tls) |
| Serialisasi | `serde`, `serde_json` |
| Environment | `dotenvy` |
| Keamanan (signing API) | `hmac`, `sha2`, `hex` |
| Tanggal | `chrono` |
| Error handling | `anyhow` |

## Struktur Proyek

```text
src/
├── main.rs        # Entry point & event loop
├── app/           # Actions, mutations, dan metrics tiap modul (expense, work, secret, binance, target, reset)
├── state/         # State form, navigasi, catatan, target, dan pekerjaan
├── ui/            # Layer render ratatui (header, sidebar, table, charts, form, modal, tema)
├── binance.rs     # Pengambilan data Binance & akun
├── storage.rs     # Persistensi JSON lokal
├── security.rs    # Utilitas keamanan
├── models.rs      # Model data
└── formatting.rs  # Format angka & teks
```

## Prasyarat

- Toolchain Rust (mendukung edition 2024, Rust 1.85+)
- Terminal yang mendukung alternate screen mode

## Instalasi & Menjalankan

```bash
git clone https://github.com/Alifferdiansyah334/TuiTrack.git
cd TuiTrack
cp .env.example .env   # opsional, untuk fitur akun Binance
cargo run
```

Build rilis:

```bash
cargo build --release
./target/release/tuitrack
```

Validasi kode:

```bash
cargo check
cargo fmt --check
```

## Konfigurasi Environment

Fitur akun Binance membaca file `.env` lokal:

| Variabel | Keterangan |
| --- | --- |
| `BINANCE_API_KEY` | API key Binance (untuk data akun privat) |
| `BINANCE_API_SECRET` | API secret Binance |
| `BINANCE_PUBLIC_BASE_URL` | Opsional, default `https://data-api.binance.vision` |
| `BINANCE_PRIVATE_BASE_URL` | Opsional, default `https://api.binance.com` |
| `BINANCE_INSECURE_TLS` | Opsional, menonaktifkan verifikasi TLS (hanya untuk debugging) |

Jika `.env` tidak ada, aplikasi tetap berjalan: data pasar publik Binance tetap tersedia, tetapi data akun privat tidak dimuat.

## Endpoint Binance yang Digunakan

| Endpoint | Kegunaan |
| --- | --- |
| `GET /api/v3/ticker/24hr` | Statistik harga 24 jam watchlist |
| `GET /api/v3/klines` | Data grafik candlestick per interval |
| `GET /api/v3/ticker/price` | Harga terkini |
| `GET /api/v3/account` | Saldo akun spot (request ber-signature HMAC-SHA256) |

## Data & Privasi

Data runtime disimpan secara lokal di `expenses.json`.

- `expenses.json`, `.env`, dan `.env.*` diabaikan oleh git.
- `.env.example` disertakan sebagai template publik yang aman.
- Jika `expenses.json` belum ada, aplikasi mulai dengan data kosong.

## Shortcut Keyboard

- `Enter` — membuka modul atau mengonfirmasi aksi
- Tombol panah dan `j` / `k` — berpindah antar item dan panel
- `Tab` / `Shift+Tab` — berpindah fokus di form
- `/` — mencari atau memfilter (pada tampilan yang mendukung)
- `c` — menghapus filter aktif
- `t` — membuka pemilihan tema
- `l` — membuka pemilihan bahasa
- `q` — kembali ke layar utama

Petunjuk perintah juga ditampilkan secara langsung di footer.

## Kontribusi

1. Fork repositori dan buat branch baru.
2. Pastikan `cargo check` dan `cargo fmt --check` lolos.
3. Buka Pull Request. Jangan pernah commit `.env` atau `expenses.json`.

## Penulis

**Muhammad Alif Ferdyansyah** ([@Alifferdiansyah334](https://github.com/Alifferdiansyah334))
