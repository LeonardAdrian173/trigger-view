# 📚 Database Perpustakaan (Library Management System)

![MySQL](https://img.shields.io/badge/MySQL-8.4.3-blue?style=flat-square&logo=mysql)
![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

> Sistem manajemen perpustakaan sederhana dengan fitur peminjaman buku, tracking stok otomatis, dan logging aktivitas menggunakan MySQL triggers dan views.

---

## 📋 Daftar Isi

- [Tentang Project](#-tentang-project)
- [Fitur Utama](#-fitur-utama)
- [Struktur Database](#-struktur-database)
- [Tabel](#-tabel)
- [View](#-view)
- [Trigger](#-trigger)
- [Cara Penggunaan](#-cara-penggunaan)
- [Contoh Query](#-contoh-query)

---

## 🎯 Tentang Project

Database ini dirancang untuk mengelola sistem perpustakaan dengan fitur otomatis seperti:

- ✅ Pengurangan stok buku saat dipinjam
- ✅ Penambahan stok buku saat dikembalikan
- ✅ Update status stok (TERSEDIA/HABIS) secara otomatis
- ✅ Pencegahan peminjaman buku yang stoknya habis
- ✅ Logging aktivitas penambahan dan penghapusan buku

---

## ⭐ Fitur Utama

| Fitur                    | Deskripsi                             | Status    |
| ------------------------ | ------------------------------------- | --------- |
| 🔄 Auto Stock Management | Stok otomatis berkurang/bertambah     | ✅ Active |
| 🚫 Stock Validation      | Cegah peminjaman jika stok habis      | ✅ Active |
| 📊 Status Auto-Update    | Status TERSEDIA/HABIS update otomatis | ✅ Active |
| 📝 Activity Logging      | Catat semua aktivitas buku            | ✅ Active |
| 📈 Popular Books View    | Lihat buku paling populer             | ✅ Active |
| 🔍 Smart Views           | Multiple views untuk analisis         | ✅ Active |

---

## 🗂️ Struktur Database

```
db_perpus
├── 📦 Tables
│   ├── user (Tabel peminjam)
│   ├── buku (Tabel buku)
│   ├── peminjaman (Tabel transaksi peminjaman)
│   └── log_buku (Tabel log aktivitas)
│
├── 👁️ Views
│   ├── view_peminjaman (Data peminjaman lengkap)
│   ├── view_buku_populer (Statistik buku populer)
│   └── view_buku_habis (Daftar buku habis)
│
└── ⚡ Triggers
    ├── cegah_stok_0 (Validasi stok sebelum pinjam)
    ├── kurangi_stok (Auto kurangi stok)
    ├── tambah_stok (Auto tambah stok)
    ├── update_status_stok (Auto update status)
    ├── log_menambah_buku (Log buku baru)
    └── log_menghapus_buku (Log buku dihapus)
```

---

## 📦 Tabel

### 1️⃣ **Tabel `user`** 👤

Menyimpan data peminjam buku.

**Struktur:**
| Column | Type | Key | Extra | Deskripsi |
|--------|------|-----|-------|-----------|
| `id` | INT | PRI | AUTO_INCREMENT | ID unik user |
| `nama` | VARCHAR(35) | - | - | Nama peminjam |

**Contoh Data:**

```sql
+----+-------+
| id | nama  |
+----+-------+
|  1 | Andi  |
|  2 | Budi  |
|  3 | Citra |
+----+-------+
```

---

### 2️⃣ **Tabel `buku`** 📖

Menyimpan data buku yang tersedia di perpustakaan.

**Struktur:**
| Column | Type | Key | Default | Deskripsi |
|--------|------|-----|---------|-----------|
| `id` | INT | PRI | AUTO_INCREMENT | ID unik buku |
| `judul` | VARCHAR(100) | - | NULL | Judul buku |
| `stok` | INT | - | NULL | Jumlah stok tersedia |
| `status_stok` | ENUM('TERSEDIA','HABIS') | - | 'TERSEDIA' | Status ketersediaan |

**Contoh Data:**

```sql
+----+----------------+------+-------------+
| id | judul          | stok | status_stok |
+----+----------------+------+-------------+
|  1 | Laskar Pelangi |    5 | TERSEDIA    |
|  2 | Bumi Manusia   |    3 | TERSEDIA    |
|  3 | Atomic Habits  |    0 | HABIS       |
+----+----------------+------+-------------+
```

**📌 Catatan:**

- Field `status_stok` akan otomatis diupdate oleh trigger `update_status_stok`
- Stok akan otomatis berkurang/bertambah saat ada peminjaman/pengembalian

---

### 3️⃣ **Tabel `peminjaman`** 📝

Menyimpan data transaksi peminjaman buku.

**Struktur:**
| Column | Type | Key | Default | Deskripsi |
|--------|------|-----|---------|-----------|
| `id` | INT | PRI | AUTO_INCREMENT | ID transaksi |
| `buku_id` | INT | FK | NULL | ID buku yang dipinjam |
| `user_id` | INT | FK | NULL | ID peminjam |
| `tanggal_pinjam` | DATE | - | NULL | Tanggal peminjaman |
| `tanggal_kembali` | DATE | - | NULL | Tanggal pengembalian |
| `status` | ENUM('DIPINJAM','DIKEMBALIKAN') | - | 'DIPINJAM' | Status peminjaman |

**Foreign Keys:**

- `buku_id` → `buku(id)`
- `user_id` → `user(id)`

**Contoh Data:**

```sql
+----+---------+---------+----------------+-----------------+----------+
| id | buku_id | user_id | tanggal_pinjam | tanggal_kembali | status   |
+----+---------+---------+----------------+-----------------+----------+
|  1 |       1 |       1 | 2026-04-01     | 2026-04-07      | DIPINJAM |
|  2 |       2 |       2 | 2026-04-02     | 2026-04-08      | DIKEMBALIKAN |
+----+---------+---------+----------------+-----------------+----------+
```

---

### 4️⃣ **Tabel `log_buku`** 📋

Menyimpan log aktivitas penambahan dan penghapusan buku (diisi otomatis oleh trigger).

**Struktur:**
| Column | Type | Key | Default | Deskripsi |
|--------|------|-----|---------|-----------|
| `id` | INT | PRI | AUTO_INCREMENT | ID log |
| `buku_id` | INT | - | NULL | ID buku terkait |
| `aksi` | ENUM('DITAMBAH','DIHAPUS') | - | NULL | Jenis aktivitas |
| `judul` | VARCHAR(200) | - | NULL | Judul buku |
| `waktu` | TIMESTAMP | - | CURRENT_TIMESTAMP | Waktu aktivitas |

**Contoh Data:**

```sql
+----+---------+----------+----------------+---------------------+
| id | buku_id | aksi     | judul          | waktu               |
+----+---------+----------+----------------+---------------------+
|  1 |       1 | DITAMBAH | Laskar Pelangi | 2026-04-08 13:56:51 |
|  2 |       5 | DIHAPUS  | Harry Potter   | 2026-04-08 14:04:47 |
+----+---------+----------+----------------+---------------------+
```

**📌 Catatan:** Tabel ini hanya untuk read-only. Data diisi otomatis oleh trigger.

---

## 👁️ View

### 1️⃣ **View `view_peminjaman`** 🔍

Menampilkan data peminjaman lengkap dengan nama peminjam dan judul buku.

**Query:**

```sql
SELECT
    p.id,
    u.nama AS nama_peminjam,
    b.judul AS judul_buku,
    p.tanggal_pinjam,
    p.tanggal_kembali,
    p.status
FROM peminjaman p
JOIN user u ON p.user_id = u.id
JOIN buku b ON p.buku_id = b.id;
```

**Output:**

```sql
+----+---------------+----------------+----------------+-----------------+--------------+
| id | nama_peminjam | judul_buku     | tanggal_pinjam | tanggal_kembali | status       |
+----+---------------+----------------+----------------+-----------------+--------------+
|  1 | Andi          | Laskar Pelangi | 2026-04-01     | 2026-04-07      | DIPINJAM     |
|  2 | Budi          | Bumi Manusia   | 2026-04-02     | 2026-04-08      | DIKEMBALIKAN |
+----+---------------+----------------+----------------+-----------------+--------------+
```

**📌 Kegunaan:** Mempermudah melihat data peminjaman tanpa perlu JOIN manual.

---

### 2️⃣ **View `view_buku_populer`** 📊

Menampilkan daftar buku paling populer berdasarkan jumlah peminjaman.

**Query:**

```sql
SELECT
    b.judul,
    COUNT(p.id) AS total_dipinjam
FROM peminjaman p
JOIN buku b ON p.buku_id = b.id
GROUP BY b.id
ORDER BY total_dipinjam DESC;
```

**Output:**

```sql
+----------------+---------------+
| judul          | total_dipinjam|
+----------------+---------------+
| Laskar Pelangi |             5 |
| Bumi Manusia   |             3 |
| Atomic Habits  |             2 |
+----------------+---------------+
```

**📌 Kegunaan:** Untuk analisis buku yang paling sering dipinjam.

---

### 3️⃣ **View `view_buku_habis`** ⚠️

Menampilkan daftar buku yang stoknya habis (stok = 0).

**Query:**

```sql
SELECT * FROM buku WHERE stok = 0;
```

**Output:**

```sql
+----+--------------+------+-------------+
| id | judul        | stok | status_stok |
+----+--------------+------+-------------+
|  5 | Harry Potter |    0 | HABIS       |
+----+--------------+------+-------------+
```

**📌 Kegunaan:** Monitoring buku yang perlu direstock.

---

## ⚡ Trigger

### 1️⃣ **Trigger `cegah_stok_0`** 🚫

**Event:** `BEFORE INSERT` pada tabel `peminjaman`  
**Fungsi:** Mencegah peminjaman jika stok buku habis (≤ 0).

**Logic:**

```sql
IF (SELECT stok FROM buku WHERE id = NEW.buku_id) <= 0 THEN
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'Stok buku habis!';
END IF;
```

**Contoh:**

```sql
-- Jika buku ID 5 stoknya 0
INSERT INTO peminjaman (buku_id, user_id, tanggal_pinjam)
VALUES (5, 1, '2026-04-08');

-- Output: ERROR 1644 (45000): Stok buku habis!
```

**📌 Benefit:** Menjaga integritas data dan mencegah peminjaman buku yang tidak tersedia.

---

### 2️⃣ **Trigger `kurangi_stok`** ⬇️

**Event:** `AFTER INSERT` pada tabel `peminjaman`  
**Fungsi:** Mengurangi stok buku secara otomatis saat ada peminjaman baru.

**Logic:**

```sql
UPDATE buku SET stok = stok - 1 WHERE id = NEW.buku_id;
```

**Contoh:**

```sql
-- Sebelum insert: Buku ID 1 stok = 5
INSERT INTO peminjaman (buku_id, user_id, tanggal_pinjam)
VALUES (1, 1, '2026-04-08');

-- Setelah insert: Buku ID 1 stok = 4 (otomatis berkurang)
```

**📌 Benefit:** Tidak perlu manual update stok, semuanya otomatis!

---

### 3️⃣ **Trigger `tambah_stok`** ⬆️

**Event:** `AFTER UPDATE` pada tabel `peminjaman`  
**Fungsi:** Menambah stok buku saat status berubah dari DIPINJAM → DIKEMBALIKAN.

**Logic:**

```sql
IF NEW.status = 'DIKEMBALIKAN' AND OLD.status = 'DIPINJAM' THEN
    UPDATE buku SET stok = stok + 1 WHERE id = NEW.buku_id;
END IF;
```

**Contoh:**

```sql
-- Sebelum update: Buku ID 1 stok = 4
UPDATE peminjaman SET status = 'DIKEMBALIKAN' WHERE id = 1;

-- Setelah update: Buku ID 1 stok = 5 (otomatis bertambah)
```

**📌 Benefit:** Stok otomatis kembali saat buku dikembalikan.

---

### 4️⃣ **Trigger `update_status_stok`** 🔄

**Event:** `BEFORE UPDATE` pada tabel `buku`  
**Fungsi:** Mengupdate field `status_stok` otomatis saat stok berubah.

**Logic:**

```sql
SET NEW.status_stok = CASE
    WHEN NEW.stok = 0 THEN 'HABIS'
    ELSE 'TERSEDIA'
END;
```

**Contoh:**

```sql
-- Update stok menjadi 0
UPDATE buku SET stok = 0 WHERE id = 1;

-- Field status_stok otomatis berubah menjadi 'HABIS'
```

**📌 Benefit:** Status selalu sinkron dengan stok tanpa perlu update manual.

---

### 5️⃣ **Trigger `log_menambah_buku`** ➕

**Event:** `AFTER INSERT` pada tabel `buku`  
**Fungsi:** Mencatat aktivitas penambahan buku baru ke tabel `log_buku`.

**Logic:**

```sql
INSERT INTO log_buku (buku_id, aksi, judul)
VALUES (NEW.id, 'DITAMBAH', NEW.judul);
```

**Contoh:**

```sql
-- Insert buku baru
INSERT INTO buku (judul, stok) VALUES ('The Hobbit', 10);

-- Otomatis tercatat di log_buku:
-- | buku_id | aksi     | judul      | waktu               |
-- | 6       | DITAMBAH | The Hobbit | 2026-04-08 14:30:00 |
```

**📌 Benefit:** Tracking aktivitas penambahan buku untuk audit.

---

### 6️⃣ **Trigger `log_menghapus_buku`** ➖

**Event:** `AFTER DELETE` pada tabel `buku`  
**Fungsi:** Mencatat aktivitas penghapusan buku ke tabel `log_buku`.

**Logic:**

```sql
INSERT INTO log_buku (buku_id, aksi, judul)
VALUES (OLD.id, 'DIHAPUS', OLD.judul);
```

**Contoh:**

```sql
-- Hapus buku
DELETE FROM buku WHERE id = 5;

-- Otomatis tercatat di log_buku:
-- | buku_id | aksi    | judul        | waktu               |
-- | 5       | DIHAPUS | Harry Potter | 2026-04-08 14:35:00 |
```

**📌 Benefit:** Riwayat penghapusan tetap tersimpan meski data buku sudah dihapus.

---

## 🚀 Cara Penggunaan

### 1. **Instalasi Database**

```bash
# Login ke MySQL
mysql -u root -p

# Jalankan script SQL
source command_terurut.txt
```

### 2. **Atau Import Manual**

```bash
mysql -u root -p < command_terurut.txt
```

### 3. **Verifikasi Instalasi**

```sql
-- Cek tabel
SHOW TABLES;

-- Cek triggers
SHOW TRIGGERS;

-- Cek views
SHOW FULL TABLES WHERE TABLE_TYPE LIKE 'VIEW';
```

---

## 💡 Contoh Query

### **Tambah Buku Baru**

```sql
INSERT INTO buku (judul, stok, status_stok)
VALUES ('The Lord of the Rings', 7, 'TERSEDIA');

-- ✅ Otomatis tercatat di log_buku
```

### **Pinjam Buku**

```sql
INSERT INTO peminjaman (buku_id, user_id, tanggal_pinjam, tanggal_kembali, status)
VALUES (1, 1, '2026-04-08', '2026-04-15', 'DIPINJAM');

-- ✅ Stok buku ID 1 otomatis berkurang 1
-- ✅ Status_stok otomatis update jika stok = 0
```

### **Kembalikan Buku**

```sql
UPDATE peminjaman
SET status = 'DIKEMBALIKAN'
WHERE id = 1;

-- ✅ Stok buku otomatis bertambah 1
```

### **Lihat Buku Populer**

```sql
SELECT * FROM view_buku_populer;
```

### **Lihat Buku Habis**

```sql
SELECT * FROM view_buku_habis;
```

### **Lihat History Log**

```sql
SELECT * FROM log_buku ORDER BY waktu DESC;
```

---

## 📊 Diagram Alur Trigger

```
┌─────────────────────────────────────────────────────────────┐
│                    PEMINJAMAN BUKU                          │
└─────────────────────────────────────────────────────────────┘
                             │
                             ▼
              ┌──────────────────────────┐
              │  cegah_stok_0 (BEFORE)   │
              │  Check: stok <= 0?       │
              └──────────────────────────┘
                      │           │
                  (Ya)│           │(Tidak)
                      ▼           ▼
               ❌ ERROR!    INSERT peminjaman
                                  │
                                  ▼
                      ┌──────────────────────┐
                      │ kurangi_stok (AFTER) │
                      │ stok = stok - 1      │
                      └──────────────────────┘
                                  │
                                  ▼
                      ┌──────────────────────────┐
                      │ update_status_stok       │
                      │ Update status jika stok=0│
                      └──────────────────────────┘
                                  │
                                  ▼
                           ✅ SELESAI
```

```
┌─────────────────────────────────────────────────────────────┐
│                   PENGEMBALIAN BUKU                         │
└─────────────────────────────────────────────────────────────┘
                             │
                             ▼
                  UPDATE peminjaman
                  (status = DIKEMBALIKAN)
                             │
                             ▼
                  ┌──────────────────────┐
                  │ tambah_stok (AFTER)  │
                  │ stok = stok + 1      │
                  └──────────────────────┘
                             │
                             ▼
                  ┌──────────────────────────┐
                  │ update_status_stok       │
                  │ Update status = TERSEDIA │
                  └──────────────────────────┘
                             │
                             ▼
                      ✅ SELESAI
```

---

## 🔧 Maintenance

### **Reset Database**

```sql
DROP DATABASE IF EXISTS db_perpus;
CREATE DATABASE db_perpus;
```

### **Backup Database**

```bash
mysqldump -u root -p db_perpus > backup_perpus.sql
```

### **Restore Database**

```bash
mysql -u root -p db_perpus < backup_perpus.sql
```

---

## 📝 Catatan Penting

⚠️ **Foreign Key Constraint**

- Tidak bisa hapus buku yang sedang dipinjam
- Harus hapus data peminjaman dulu sebelum hapus buku

⚠️ **Trigger Dependencies**

- Jangan disable trigger jika ingin fitur otomatis berjalan
- Jika trigger di-drop, harus dibuat ulang dengan urutan yang benar

⚠️ **Data Integrity**

- Selalu cek view_buku_habis sebelum tambah peminjaman
- Gunakan view_peminjaman untuk monitoring transaksi

---

## 👨‍💻 Author

Created with ❤️ for learning MySQL Triggers & Views

---

## 📄 License

MIT License - Feel free to use and modify!

---

**🎉 Selamat menggunakan Database Perpustakaan! 📚**

> Untuk pertanyaan atau saran, silakan buat issue atau pull request.
