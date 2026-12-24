# 🎮 Sunib Game Store Platform

**Sunib Game Store** adalah platform toko game digital yang dirancang untuk mendukung **SDG 8 (*Decent Work and Economic Growth*)** dengan menyediakan ruang distribusi terpusat bagi industri kreatif game lokal Indonesia. Proyek ini merupakan tugas akhir (*Assurance of Learning*) mata kuliah **Database Technology LB20** oleh **Group 3** (Joel Zeroun Petra Juskianto, Rafif Firdausy Ahla, dan Yosef Praditia Sotyohadi).

---

## 🔗 Tautan Proyek

* **GitHub Repository:** [rffrdsy/Finpro_DatabaseTechnology](https://github.com/rffrdsy/Finpro_DatabaseTechnology)
* **Deployed Website:** [sunib-game-store-vercel.vercel.app](https://sunib-game-store-vercel.vercel.app/)
* **Presentation Video:** [YouTube Video](https://youtu.be/wGZwWIfLDYA?si=u37Jb1ICiERkUIG3)
* **Presentation Slide:** [Figma_Presentation](https://www.figma.com/proto/98tyYOxMh8JlZcOigvg9hg/Finpro_Database?node-id=133-60&t=iztmsEQBdv9rIBtV-0&scaling=contain&content-scaling=fixed&page-id=126%3A62)

---

## 🛠️ Tech Stack & Arsitektur

* **Database:** PostgreSQL (di-host pada **Neon**) — 14 tabel relasional (3NF) dengan 16 relasi *foreign key*.
* **Object Storage:** **Neon Object Storage** (bucket publik `sunib-assets`) — menyimpan seluruh aset gambar biner sehingga database hanya menyimpan *path* relatif (`/assets/images/...`).
* **Backend:** Express.js + TypeScript dengan `node-postgres` (tanpa ORM).
* **Frontend:** Next.js (sudut pandang pengguna / *User POV*).

> **Catatan Ruang Lingkup:** Seluruh data katalog bersifat statis dan dikelola langsung melalui PostgreSQL (tanpa halaman admin di website).

---

## 🗄️ Ringkasan Skema Database (14 Tabel)

### 1. Data Katalog (Statis — 8 Tabel)

| Tabel | Peran |
| :--- | :--- |
| `publisher` | Master 6 studio game lokal lintas provinsi (Banten, Jawa Timur, Jawa Barat, DI Yogyakarta). |
| `category` | Master 6 genre (*Adventure*, *Horror*, *Simulation*, *RPG*, *Visual Novel*, *Action*). |
| `game` | Katalog 16 judul game lokal (rentang harga Rp65.000–Rp245.000). |
| `game_category` | Tabel penghubung *many-to-many* antara `game` dan `category` (31 baris). |
| `game_image` | Galeri *carousel* maksimal 5 gambar per game (27 baris; `UNIQUE (game_id, display_order)`). |
| `system_requirement` | Spesifikasi perangkat minimum, berelasi 1:1 dengan `game` (16 baris). |
| `promo_banner` | Banner promo *landing page* (2–10 slide). `promo_image_path` disinkronkan otomatis dari slide 1 `game_image`. |
| `payment_method` | Master metode bayar (*QRIS*, *GoPay*, *BCA VA*, *DANA*, *Klaim Gratis*). |

### 2. Data Pengguna & Transaksi (Dinamis — 6 Tabel)

| Tabel | Peran |
| :--- | :--- |
| `user_table` | Akun pengguna dengan *password* berformat *hash* bcrypt. |
| `wishlist` | Daftar game incaran (`UNIQUE (user_id, game_id)`). |
| `order_table` | Riwayat pesanan dengan `total_amount` otomatis (harga dasar − diskon aktif + PPN 11%). |
| `payment` | Catatan pembayaran berelasi 1:1 dengan `order_table`. |
| `game_library` | Bukti kepemilikan game aktif (`UNIQUE (user_id, game_id)`), terisi otomatis setelah pembayaran sukses. |
| `review` | Ulasan bintang 1–5 terverifikasi (`UNIQUE (user_id, game_id)`). |

---

## ⚙️ Logika Database (PostgreSQL)

* **5 Stored Procedure:** `sp_register_user`, `sp_update_user_profile`, `sp_toggle_wishlist`, `sp_checkout_and_pay`, `sp_submit_or_update_review`.
* **5 Function:** `fn_get_active_game_discount`, `fn_calculate_price_with_tax`, `fn_check_user_owns_game`, `fn_get_game_rating_summary`, `fn_get_user_age`.
* **12 Trigger (dari 7 Fungsi Trigger):**
  * 6 trigger pengisian gambar *default* (`trg_*_default_image`).
  * Pembuatan cover awal otomatis saat game baru ditambahkan (`trg_after_game_insert_cover`).
  * Penjagaan satu *thumbnail* aktif per game (`trg_before_game_image_thumbnail`).
  * Sinkronisasi `promo_banner.promo_image_path` dari slide 1 `game_image` (`trg_after_game_image_sync_promo`).
  * Perhitungan `total_amount` otomatis termasuk PPN 11% (`trg_before_order_insert`).
  * Pemindahan game ke `game_library` & penghapusan dari `wishlist` pascabayar (`trg_after_payment_success`).
  * Validasi kepemilikan game sebelum ulasan dikirim (`trg_before_review_insert`).

---

## 📂 Struktur File Database

1. **`database/schema.sql`** — DDL lengkap (Sequence, 14 Tabel, Indeks, 5 Function, 12 Trigger, 5 Stored Procedure).
2. **`database/seed.sql`** — DML data *dummy* awal (**139 baris** di 14 tabel).
3. **`database/queries.sql`** — Demonstrasi kueri kompleks (Filter `NULL`/`ILIKE`, `JOIN`, `LATERAL`, `GROUP BY`/`HAVING`, `UNION`/`INTERSECT`/`EXCEPT`, *Subquery*, CTE + `DENSE_RANK()`, dan `VIEW`).

---

## 🚀 Cara Menjalankan Database

1. Buat project baru di **Neon** (PostgreSQL).
2. Jalankan `database/schema.sql` di SQL Editor Neon.
3. Jalankan `database/seed.sql` untuk mengisi 139 baris data awal.
4. *(Opsional)* Jalankan kueri di `database/queries.sql` untuk memverifikasi jumlah tabel (14), total baris (139), dan sinkronisasi gambar `promo_banner`.
