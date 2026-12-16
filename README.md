# Simple Cashier

Program Simple Cashier merupakan proyek praktikum Pemrograman Komputer 2 (BD322) yang dikembangkan menggunakan Python. Proyek ini dibuat secara bertahap untuk mempelajari dasar pemrograman berorientasi objek (*Object-Oriented Programming* atau OOP), pengelolaan data produk, encapsulation, inheritance, polymorphism, struktur data list, dictionary, stack, queue, penyimpanan data menggunakan CSV, JSON, dan basis data SQLite, serta validasi masukan, penanganan kesalahan, dan pengujian otomatis.

## Deskripsi Proyek

Simple Cashier merupakan program kasir sederhana yang berfokus pada pengelolaan data produk, harga, stok, perhitungan subtotal, katalog produk, antrean order, riwayat tindakan, dan persistensi data. Pengembangan dilakukan secara bertahap sesuai materi praktikum setiap minggu.

## Teknologi yang Digunakan

- **Bahasa pemrograman:** Python
- **Version control:** Git
- **Repository hosting:** GitHub
- **Format penyimpanan:** SQLite (Minggu 09), setelah sebelumnya CSV dan JSON (Minggu 07)
- **Pengujian:** function `test_*` berisi `assert`, tanpa pustaka pihak ketiga (Minggu 12)
- **Konsep pemrograman:** Object-Oriented Programming (OOP), Encapsulation, Inheritance, Polymorphism, List, Dictionary, Stack, Queue, File Handling, Persistence, Database (SQLite), Validation, Error Handling, dan Testing

## Struktur Proyek

```text
aplikasi-kasir/
├── .gitignore
├── main.py
├── data/
│   ├── products.csv
│   ├── orders.json
│   └── schema.sql
├── models/
│   ├── product.py
│   ├── food_product.py
│   ├── digital_product.py
│   ├── product_catalog.py
│   ├── cart_item.py
│   └── order.py
├── services/
│   ├── order_queue.py
│   ├── action_history.py
│   └── cart_service.py
├── repositories/
│   ├── database.py
│   ├── product_repository.py
│   └── order_repository.py
├── utils/
│   └── validators.py
├── tests/
│   └── test_cashier.py
├── scripts/
│   └── init_db.py
├── docs/
│   └── uts-checkpoint.md
└── README.md
```

### Keterangan

- `.gitignore`: Menjaga berkas hasil dan berkas rahasia (`__pycache__/`, `.venv/`, `.env`, `*.db`, `*.sqlite3`) agar tidak ikut ter-commit.
- `main.py`: Menjalankan menu interaktif Simple Cashier: daftar produk, pencarian, tambah ke keranjang, lihat keranjang, checkout, dan antrean order. Seluruh pertanyaan di dalam menu dibaca lewat fungsi `tanya()`.
- `data/products.csv`: Menyimpan data produk dalam format CSV, dipakai sebagai data awal untuk basis data.
- `data/orders.json`: Menyimpan daftar order dalam format JSON pada Minggu 07.
- `data/schema.sql`: Mendefinisikan tiga tabel basis data, yaitu `products`, `orders`, dan `order_items`.
- `data/cashier.db`: Basis data SQLite hasil `scripts/init_db.py`. Berkas ini tidak ikut ter-commit karena sudah tercakup `.gitignore`.
- `models/product.py`: Berisi class utama `Product`, termasuk data dan perilaku dasar produk.
- `models/food_product.py`: Berisi class `FoodProduct` untuk produk makanan yang memiliki tanggal kedaluwarsa.
- `models/digital_product.py`: Berisi class `DigitalProduct` untuk produk digital.
- `models/product_catalog.py`: Berisi class `ProductCatalog` untuk menyimpan, mengambil, menghapus, menampilkan, dan mencari produk.
- `models/cart_item.py`: Berisi class `CartItem`, satu baris keranjang berupa produk, jumlah, dan subtotalnya.
- `models/order.py`: Berisi class `Order`, catatan transaksi yang sudah selesai beserta statusnya.
- `services/order_queue.py`: Berisi class `OrderQueue` untuk mengelola antrean order menggunakan `deque`.
- `services/action_history.py`: Berisi class `ActionHistory` untuk mengelola riwayat tindakan menggunakan list.
- `services/cart_service.py`: Berisi class `Cart` untuk mengumpulkan `CartItem`, menghitung total, dan mengosongkan keranjang.
- `repositories/database.py`: Satu-satunya tempat yang mengetahui bahwa basis datanya SQLite; berisi `get_connection()`, `create_schema()`, dan jenis kesalahan `DatabaseUnavailable`.
- `repositories/product_repository.py`: Membaca dan menyimpan data produk menggunakan SQL.
- `repositories/order_repository.py`: Membaca dan menyimpan object `Order` ke tabel `orders` dan `order_items` menggunakan SQL.
- `utils/validators.py`: Berisi empat aturan masukan: jumlah lebih dari nol, teks dapat diubah menjadi angka, stock mencukupi, dan produk ditemukan.
- `tests/test_cashier.py`: Berisi test skenario wajib Minggu 12 dan test regresi Minggu 02–11.
- `scripts/init_db.py`: Membangun basis data dari `data/schema.sql`, lalu memindahkan data awal dari `data/products.csv` ke tabel `products`.
- `docs/uts-checkpoint.md`: Hasil pemeriksaan UTS: cakupan requirement, temuan, pemeriksaan batas lapisan, skenario demo, dan keadaan yang dibawa ke Minggu 09.
- `README.md`: Dokumentasi proyek dan perkembangan praktikum.

## Cara Menjalankan Program

Pastikan Python sudah terpasang di komputer.

1. Buka terminal pada folder utama proyek.
2. Bangun basis data terlebih dahulu (cukup sekali, aman dijalankan berulang):

```bash
python -m scripts.init_db
```

3. Jalankan program:

```bash
python main.py
```

Jika lingkungan menggunakan perintah `python3`, jalankan:

```bash
python3 -m scripts.init_db
python3 main.py
```

4. Menu Simple Cashier akan tampil. Ketik angka pilihan lalu tekan Enter, dan ketik `0` untuk keluar.
5. Perubahan data tersimpan di `data/cashier.db`. Untuk memulai dari data awal, hapus berkas tersebut lalu jalankan kembali `scripts/init_db.py`.

## Cara Menjalankan Test

Jalankan dari folder utama proyek:

```bash
python -m tests.test_cashier
```

Gunakan `python3` jika lingkungan memerlukannya. Test dijalankan sebagai module (`-m`), bukan sebagai berkas, agar `from models...` dan `from utils...` dapat ditemukan.

## Minggu 03 — Encapsulation & Modularization

- Atribut internal `_price` dan `_stock` digunakan untuk menyimpan harga dan stok produk.
- Property `price` dan `stock` memungkinkan data dibaca dari luar tanpa penulisan langsung melalui kedua property tersebut.
- Method `change_price(new_price)` menolak harga negatif dengan `ValueError`.
- Method `reduce_stock(quantity)` menolak quantity nol, negatif, atau melebihi stok yang tersedia.
- Pengujian menggunakan `try-except` memastikan percobaan yang tidak valid ditolak tanpa menghentikan program.
- Setelah pengujian, harga Indomie menjadi `3500` dan stok menjadi `15`.
- Import `Product` tetap menggunakan `from models.product import Product`.

## Weekly Progress

| Minggu | Materi | Status |
|---|---|---|
| 01 | Dasar Python dan fondasi program Simple Cashier | Selesai |
| 02 | Object-Oriented Programming: class `Product`, atribut, method, dan perhitungan subtotal | Selesai |
| 03 | Encapsulation & Modularization: property, `_price`, `_stock`, `change_price()`, dan `reduce_stock()` | Selesai |
| 04 | Inheritance & Polymorphism: `FoodProduct`, `DigitalProduct`, `super()`, method overriding, dan `get_description()` | Selesai |
| 05 | List & Dictionary: `ProductCatalog`, penyimpanan produk berdasarkan kode, pengambilan produk, penghapusan produk, dan pencarian berdasarkan nama | Selesai |
| 06 | Stack & Queue: `ActionHistory`, `OrderQueue`, LIFO, FIFO, `push()`, `pop()`, `enqueue()`, dan `dequeue()` | Selesai |
| 07 | File Handling & Persistence: CSV, JSON, `ProductRepository`, `OrderRepository`, `load()`, `save()`, dan persistensi data | Selesai |
| 08 | UTS / Project Checkpoint: pemeriksaan ulang Minggu 01–07, batas lapisan `repositories/`, `main.py` sebagai program demonstrasi, dan `docs/uts-checkpoint.md` | Selesai |
| 09 | Database Persistence (SQLite): `schema.sql`, `get_connection()`, `scripts/init_db.py`, parameterized query, `FOREIGN KEY`, dan penggantian isi `repositories/` dari CSV/JSON menjadi SQL | Selesai |
| 10 | CLI Application: menu interaktif bernomor, loop `while True`, fungsi penampil untuk daftar produk, pencarian, dan antrean order, serta penolakan pilihan yang tidak dikenal | Selesai |
| 11 | Transaction Processing: `CartItem`, `Cart`, `Order`, checkout yang memeriksa stock lebih dahulu, penyimpanan order ke basis data, dan pengaktifan menu 3, 4, serta 5 | Selesai |
| 12 | Validation, Error Handling, Debugging & Testing: `utils/validators.py`, `DatabaseUnavailable`, fungsi `tanya()`, dan `tests/test_cashier.py` | Selesai |

## Ringkasan Pengembangan

### Minggu 01 — Dasar Pemrograman

Mempelajari dasar pemrograman Python sebagai fondasi pengembangan program Simple Cashier.

### Minggu 02 — Product Model

Mengembangkan class `Product` untuk merepresentasikan produk dengan atribut seperti kode, nama, harga, dan stok. Class ini juga menyediakan method `subtotal(quantity)` untuk menghitung subtotal berdasarkan harga dan jumlah produk.

### Minggu 03 — Encapsulation & Modularization

Menerapkan encapsulation pada class `Product` dengan menyimpan harga dan stok dalam `_price` dan `_stock`.

Perubahan nilai dilakukan melalui method khusus:

- `price` dan `stock` dibaca menggunakan `@property`.
- `change_price(new_price)` menolak harga negatif.
- `reduce_stock(quantity)` menolak jumlah nol, negatif, atau melebihi stok yang tersedia.
- Percobaan perubahan yang tidak valid menghasilkan error tanpa mengubah nilai yang tersimpan.

### Minggu 04 — Inheritance & Polymorphism

Mengembangkan variasi produk melalui inheritance dan polymorphism.

- `FoodProduct` merupakan turunan `Product` dengan atribut tambahan `expiry_date`.
- `DigitalProduct` merupakan turunan `Product` untuk produk digital.
- `super().__init__()` digunakan untuk memanggil konstruktor class induk pada `FoodProduct`.
- `get_description()` digunakan untuk menunjukkan method overriding pada jenis produk yang berbeda.
- Satu list dan satu loop digunakan untuk menampilkan deskripsi berbagai jenis produk.
- Aturan encapsulation dari Minggu 03 tetap berlaku pada class turunan.

### Minggu 05 — List & Dictionary

Mengembangkan class `ProductCatalog` untuk mengelola kumpulan produk menggunakan dictionary dan list.

- Dictionary digunakan untuk menyimpan produk dengan `code` sebagai key dan objek produk sebagai value.
- Method `add(product)` menambahkan produk ke katalog berdasarkan kode produk.
- Method `get(code)` mengambil produk berdasarkan kode dan mengembalikan `None` jika kode tidak ditemukan.
- Method `remove(code)` menghapus produk berdasarkan kode tanpa menimbulkan error jika kode tidak tersedia.
- Method `all()` mengembalikan seluruh produk dalam bentuk list.
- Method `search(keyword)` mencari produk berdasarkan potongan nama tanpa membedakan huruf besar dan kecil.
- List digunakan untuk menampilkan kumpulan produk dan menampung hasil pencarian.
- Katalog mendukung berbagai jenis objek produk, termasuk `Product`, `FoodProduct`, dan `DigitalProduct`.

### Minggu 06 — Stack & Queue

Mengembangkan dua struktur data untuk mengelola urutan pekerjaan dan riwayat tindakan dalam konteks aplikasi kasir.

**1. Queue — `OrderQueue`**

Queue digunakan untuk mengelola antrean order di dapur dengan prinsip FIFO (*First In, First Out*), yaitu order yang masuk lebih dahulu akan dilayani lebih dahulu.

- Menggunakan `deque` dari modul `collections`.
- Method `enqueue(order)` menambahkan order ke belakang antrean.
- Method `dequeue()` mengambil order dari depan antrean.
- Method `is_empty()` memeriksa apakah antrean kosong.
- Jika antrean kosong, `dequeue()` mengembalikan `None` tanpa menghentikan program.
- `deque` dipilih karena penambahan di belakang dan pengambilan dari depan dapat dilakukan secara efisien.

**2. Stack — `ActionHistory`**

Stack digunakan untuk menyimpan riwayat tindakan kasir dengan prinsip LIFO (*Last In, First Out*), yaitu tindakan yang terakhir dilakukan akan diambil terlebih dahulu.

- Menggunakan list Python.
- Method `push(action)` menambahkan tindakan baru ke tumpukan.
- Method `pop()` mengambil tindakan paling terakhir dari tumpukan.
- Method `is_empty()` memeriksa apakah riwayat tindakan kosong.
- Jika riwayat kosong, `pop()` mengembalikan `None` tanpa menghentikan program.
- List dipilih karena penambahan dan pengambilan tindakan sama-sama dilakukan pada ujung list.

### Minggu 07 — File Handling & Persistence

Mengembangkan mekanisme penyimpanan data ke berkas agar data produk dan order tetap tersedia meskipun program dihentikan dan dijalankan kembali.

**1. Penyimpanan Produk — CSV**

Produk disimpan dalam `data/products.csv` dengan empat kolom, yaitu `code`, `name`, `price`, dan `stock`.

- `csv.DictReader` digunakan untuk membaca baris CSV sebagai dictionary berdasarkan nama kolom.
- `csv.DictWriter` digunakan untuk menulis data produk kembali ke CSV.
- `FIELDNAMES` menentukan nama dan urutan kolom CSV.
- Nilai `price` dan `stock` dikonversi menggunakan `int()` ketika data dimuat.
- Method `load()` membaca data dan membuat objek `Product`.
- Method `save(products)` menyimpan seluruh produk ke berkas CSV.
- Parameter `newline=""` digunakan saat membuka berkas CSV untuk menghindari baris kosong tambahan.
- Jika berkas belum ditemukan, `load()` menangani `FileNotFoundError` dan mengembalikan list kosong.

**2. Penyimpanan Order — JSON**

Order disimpan dalam `data/orders.json` menggunakan format JSON.

- Modul `json` digunakan untuk membaca dan menulis data order.
- Method `load()` membaca order menggunakan `json.load()`.
- Method `save(orders)` menyimpan order menggunakan `json.dump()` dengan `indent=4`.
- JSON digunakan karena data order dapat berbentuk struktur bersarang.
- Jika berkas belum ditemukan, `load()` mengembalikan list kosong.

**3. Repository sebagai Lapisan Penyimpanan**

Dua repository dibuat untuk memisahkan pengelolaan berkas dari bagian program lainnya.

- `ProductRepository` menangani pembacaan dan penulisan data produk dalam CSV.
- `OrderRepository` menangani pembacaan dan penulisan data order dalam JSON.
- `main.py` menggunakan repository untuk memuat dan menyimpan data.
- `ProductCatalog`, `OrderQueue`, dan `ActionHistory` tetap dipertahankan tanpa perubahan dari Minggu 06.
- Akses berkas dibatasi pada lapisan `repositories/` agar penyimpanan dapat dikembangkan atau diganti pada minggu berikutnya tanpa mengubah lapisan lain.

**4. Persistensi Data**

Program memuat produk dari CSV ketika dijalankan, memproses penjualan selama stok mencukupi, lalu menyimpan perubahan ke berkas.

- Stok Indomie pada data awal adalah `20`.
- Program memproses penjualan sebanyak `3` unit sehingga stok menjadi `17`.
- Perubahan stok disimpan ke `data/products.csv`.
- Order penjualan disimpan ke `data/orders.json`.
- Program membaca ulang data melalui repository baru untuk memeriksa bahwa perubahan benar-benar tersimpan.
- Ketika program dijalankan kembali, stok dimuat dari nilai terakhir yang tersimpan, bukan kembali ke nilai awal.

### Minggu 08 — UTS / Project Checkpoint

Minggu ini tidak menambahkan fitur baru. Minggu 01–07 diperiksa ulang, batas antar-lapisan ditegakkan, dan seluruh hasilnya dirangkai menjadi satu program demonstrasi.

**1. Pemeriksaan Tag**

- Ketujuh tag (`week-01` sampai `week-07`) dibuka satu per satu dengan `git switch --detach` dan program dijalankan.
- Ditemukan bahwa tag `week-02` sampai `week-07` menunjuk commit satu minggu lebih awal dari seharusnya.
- Tag dipindahkan dengan `git tag -f` ke commit merge masing-masing minggu, lalu didorong ulang dengan `git push -f origin <tag>`.
- Tindakan ini dicatat di `docs/uts-checkpoint.md`.

**2. Pemeriksaan Batas Lapisan**

- Seluruh akses berkas berada di dalam `repositories/`.
- Pencarian `open(`, `import csv`, dan `import json` pada `models/`, `services/`, dan `main.py` tidak menghasilkan keluaran.
- Isi `models/`, `services/`, dan `repositories/` tidak diubah pada minggu ini.

**3. Program Demonstrasi**

- `main.py` ditulis ulang menjadi program demonstrasi berurutan dengan judul bagian yang menyebut minggunya.
- Fungsi kecil `judul()` digunakan agar penulisan judul bagian tidak diulang.
- Bagian Minggu 02–03 memperagakan method pada object dan tiga percobaan yang ditolak.
- Bagian Minggu 04 memperagakan satu loop atas tiga jenis produk.
- Bagian Minggu 07, 05, dan 06 memperagakan repository, katalog, serta queue dan stack.
- Bagian penutup memperagakan alur penuh dari object sampai file dan menyebut rantai `Class → Object → Data Structure → Repository → File`.

**4. Data Awal dan `.gitignore`**

- Data awal `data/products.csv` (stok Indomie `20`) dan `data/orders.json` (kosong) dikembalikan karena berkas yang ter-commit sebelumnya sudah berubah akibat program pernah dijalankan.
- `.gitignore` menambahkan `*.db` dan `*.sqlite3` untuk berkas basis data pada Minggu 09.

**5. Dokumentasi Checkpoint**

- `docs/uts-checkpoint.md` memuat cakupan requirement per minggu, temuan beserta tindakannya, hasil pemeriksaan batas lapisan, skenario demo sepuluh langkah, rantai yang harus dapat dijelaskan, dan keadaan yang dibawa ke Minggu 09.

### Minggu 09 — Database Persistence (SQLite)

Penyimpanan berpindah dari berkas CSV dan JSON ke basis data SQLite, dan hanya lapisan `repositories/` yang berubah. Produk dan order kini tersimpan di `data/cashier.db`.

**1. Skema Basis Data**

- `data/schema.sql` mendefinisikan tiga tabel: `products`, `orders`, dan `order_items`.
- `products` memakai `code` sebagai `PRIMARY KEY`, sama seperti peran key dictionary pada `ProductCatalog` sejak Minggu 05.
- Bentuk bersarang order yang pada Minggu 07 ditangani JSON dinyatakan sebagai dua tabel, `orders` dan `order_items`, yang dihubungkan `FOREIGN KEY`.
- `CREATE TABLE IF NOT EXISTS` membuat skema aman dijalankan berulang kali.
- Yang di-commit adalah `data/schema.sql` dan `data/products.csv` sebagai data awal, bukan berkas `.db`, sehingga basis data dapat dibangun ulang dari repository yang bersih.

**2. Koneksi dan Migrasi Data Awal**

- `repositories/database.py` berisi `get_connection()` dan `create_schema()`, dan menjadi satu-satunya tempat yang menyebut `sqlite3`.
- `row_factory = sqlite3.Row` membuat hasil query dapat dibaca dengan nama kolom, misalnya `row["name"]`.
- `PRAGMA foreign_keys = ON` diperlukan karena SQLite tidak menegakkan `FOREIGN KEY` kecuali diminta.
- `scripts/init_db.py` membangun skema lalu memindahkan data awal dari `data/products.csv` menggunakan `csv.DictReader`.
- `INSERT OR IGNORE` membuat skrip aman dijalankan berulang: produk yang `code`-nya sudah ada dilewati sehingga stok yang sudah berubah tidak dikembalikan ke angka awal.

**3. Repository Berbasis SQL**

- Nama class, nama method, dan bentuk kembalian `ProductRepository` tetap sama: `load()` mengembalikan list objek `Product` dan `save()` menerima list objek.
- `load()` memakai `SELECT`, dan `save()` memakai `INSERT OR REPLACE`.
- Konversi `int()` tidak lagi diperlukan karena kolom `INTEGER` sudah dikembalikan sebagai angka.
- `sqlite3.OperationalError` ditangkap ketika tabel belum ada dan dijawab dengan list kosong.
- Method `get(code)` ditambahkan: pencarian satu produk dikerjakan basis data melalui `WHERE code = ?`, tanpa membaca seluruh berkas terlebih dahulu.
- `OrderRepository.save()` menulis satu baris ke `orders` dan satu baris per item ke `order_items` dalam satu transaksi, sehingga tidak pernah ada order tanpa item.
- `load()` pada `OrderRepository` mengembalikan dictionary dengan kunci `order_id`, `total`, `status`, dan `items`, sama seperti bentuk versi JSON Minggu 07.
- `next_order_id()` menghitung nomor order berikutnya dari jumlah baris pada tabel `orders`.

**4. Parameterized Query**

- Seluruh nilai dikirim ke basis data melalui parameter `?`, tidak pernah dengan f-string.
- Perintah SQL dan datanya dikirim terpisah sehingga isi data tidak mungkin terbaca sebagai perintah.

**5. Lapisan Lain Tidak Berubah**

- `models/` dan `services/` tidak berubah satu baris pun.
- Aturan bisnis tetap dijaga model: stok dikurangi melalui `reduce_stock()`, bukan melalui `UPDATE` pada SQL. Basis data menyimpan hasilnya, sedangkan `Product` yang memutuskan boleh atau tidaknya.

### Minggu 10 — CLI Application

Aplikasi memperoleh menu interaktif: satu loop membaca pilihan pengguna dan memanggil module yang sudah ada. Tidak ada aturan bisnis baru, dan hanya `main.py` yang berubah.

**1. Menu sebagai Teks Tetap**

- Menu ditulis satu kali sebagai konstanta `MENU` di bagian atas `main.py`, bukan dicetak baris demi baris di dalam loop.
- Tujuh pilihan mengikuti `PRD.md` §7 W10: enam pekerjaan dan `0` untuk keluar.
- Menu 3, 4, dan 5 sengaja ditampilkan dan menjawab dengan keterangan bahwa fiturnya diaktifkan pada Minggu 11.

**2. Fungsi Penampil**

- `format_product()` menentukan lebar tiap kolom, dan `show_header()` mencetak judul kolomnya. Keduanya dipakai oleh daftar produk dan hasil pencarian sehingga kedua tampilan tidak mungkin berbeda bentuk.
- `show_products()` menampilkan seluruh katalog, dan `search_product()` menangani tiga keadaan: kata kunci kosong, tidak ada hasil, dan ada hasil.
- `show_order_queue()` membaca order melalui `OrderRepository.load()`, dan antrean kosong dijawab dengan satu kalimat keterangan.
- `load_catalog()` mengubah daftar produk dari repository menjadi `ProductCatalog`, dua lapisan yang sengaja tidak disatukan.

**3. Loop Utama**

- Katalog dimuat sekali sebelum loop dimulai, bukan setiap kali menu ditampilkan, sehingga seluruh pekerjaan memakai object yang sama di memori.
- `while True` menjaga menu muncul kembali setelah setiap pekerjaan selesai. Satu-satunya jalan keluar adalah `return` dari pilihan `0`, atau dari `Ctrl+D` dan `Ctrl+C` yang ditangkap sebagai `EOFError` dan `KeyboardInterrupt`.
- Rantai `if` / `elif` membandingkan pilihan sebagai teks, bukan angka, sehingga masukan seperti huruf tidak menjatuhkan program.
- Basis data yang belum dibangun dijawab dengan dua kalimat yang menyebutkan perintah perbaikannya, lalu program berhenti.

**4. Lapisan Lain Tidak Berubah**

- `models/`, `services/`, dan `repositories/` tidak diubah pada minggu ini.
- `main.py` tidak berisi perhitungan harga, aturan stok, maupun perintah SQL. Pekerjaannya hanya membaca pilihan, mencetak hasil, dan memanggil module lain.

### Minggu 11 — Transaction Processing

Aplikasi dapat melayani satu transaksi utuh: produk dimasukkan ke keranjang beserta jumlahnya, isi keranjang dan totalnya dapat dilihat, lalu checkout menghasilkan order yang masuk antrean, tersimpan ke basis data, dan mengurangi stock. Minggu ini dikerjakan dalam tiga bagian berurutan, masing-masing dengan Pull Request sendiri.

**1. CartItem (`feature/cart-item`)**

- `CartItem` menyimpan object produk dan jumlahnya, bukan salinan nama dan harga.
- `subtotal()` menanyakan kembali harga ke produknya lewat `product.subtotal(quantity)`, sehingga perubahan harga tidak pernah membuat keranjang memakai angka yang usang.
- `quantity` disimpan di `CartItem`, bukan di `Product`, karena jumlah yang dibeli adalah milik transaksi dan bukan sifat produknya.

**2. Cart (`feature/cart-service`)**

- `Cart` diletakkan di `services/` karena ia mengatur pekerjaan (mengumpulkan, menjumlahkan, mengosongkan), sedangkan `models/` menyimpan apa yang diketahui aplikasi.
- `Cart` memakai list, bukan dictionary, karena yang penting adalah urutan barang dimasukkan, bukan pencarian cepat lewat kunci. Ini kebalikan dari `ProductCatalog` pada Minggu 05.
- `total()` menjumlahkan `subtotal()` setiap item dan dihitung setiap kali diminta, tidak disimpan selama keranjang masih dapat berubah.
- `clear()` dipakai setelah checkout agar kasir dapat langsung melayani pembeli berikutnya.

**3. Order dan Checkout (`feature/order`)**

- `Order` adalah catatan yang sudah selesai, sehingga `total` disimpan sebagai angka pada saat pembuatan dan tidak dihitung ulang. Nilai awal `status` adalah `QUEUED`, ditulis sebagai konstanta `STATUS_QUEUED`.
- `OrderRepository` kini menerima dan mengembalikan object `Order`. `data/schema.sql` tidak diubah karena bentuk tabel Minggu 09 sudah cukup.
- Item yang dibaca kembali dari basis data hanya berisi `code` dan `quantity`, bukan object produk, karena hanya itu yang tersimpan.
- Menu 3 mengambil produk lewat `catalog.get(code)`, dan nilai `None` untuk kode yang tidak dikenal dipakai sebagai pemeriksaan.
- Konversi `int(input(...))` pada menu 3 masih polos. Masukan yang bukan angka menghentikan program, dan masalah itu diselesaikan pada Minggu 12.
- `checkout()` bekerja dengan urutan tetap: keranjang kosong ditolak, seluruh item diperiksa ketersediaan stock-nya, baru setelah semuanya lolos stock dikurangi lewat `Product.reduce_stock()`.
- Order yang terbentuk dimasukkan ke `OrderQueue` lalu diambil kembali untuk disimpan, tanpa perubahan pada `services/order_queue.py`. Order disimpan lebih dahulu, kemudian seluruh produk, keduanya lewat repository.
- Menu 6 menampilkan order yang benar-benar dihasilkan aplikasi dan tetap terlihat setelah aplikasi dijalankan ulang.

### Minggu 12 — Validation, Error Handling, Debugging & Testing

Aplikasi tidak lagi berhenti karena masukan pengguna. Aturan masukan dikumpulkan di satu tempat, kegagalan basis data dilaporkan sebagai pesan, dan hasilnya diuji oleh test yang dapat dijalankan. Minggu ini dikerjakan dalam dua bagian berurutan, masing-masing dengan Pull Request sendiri.

**1. Validator (`feature/validation`)**

- `utils/validators.py` berisi `validate_quantity()`, `parse_quantity()`, `validate_stock()`, dan `validate_product_found()`.
- Setiap validator mengembalikan nilai yang sudah diperiksa, bukan sekadar `True` atau `False`.
- Seluruh validator melempar `ValueError` dan tidak mencetak apa pun. Cara menampilkan pesan adalah urusan antarmuka, sehingga aturan yang sama dapat dipakai CLI, test, dan GUI Minggu 13.
- `parse_quantity()` memakai `int()`, sehingga masukan seperti `abc` dan `3.5` ditolak. `raise ... from None` menyembunyikan jejak kesalahan `int()` yang tidak berguna bagi pengguna.

**2. Error Handling Basis Data (`feature/validation`)**

- `DatabaseUnavailable` didefinisikan di `repositories/database.py` untuk basis data yang belum dibuat, rusak, atau terkunci.
- `ProductRepository` dan `OrderRepository` menerjemahkan kegagalan `sqlite3` menjadi `DatabaseUnavailable`, sehingga pemanggil tidak perlu mengenal `sqlite3`.
- Sebelumnya `load()` produk mengembalikan list kosong ketika gagal, sehingga basis data yang rusak tidak dapat dibedakan dari basis data yang memang kosong. Sekarang kegagalannya dilaporkan.

**3. Masukan Lewat Satu Pintu (`feature/validation`)**

- Fungsi `tanya()` menggantikan `input()` pada pertanyaan di dalam menu, serta mengubah `EOFError` dan `KeyboardInterrupt` menjadi `Dibatalkan`.
- `Ctrl+D` di tengah pertanyaan hanya membatalkan menu yang sedang berjalan. Pada prompt pilihan menu utama, `Ctrl+D` dan `Ctrl+C` tetap mengakhiri program dengan rapi.
- `add_to_cart()` memakai validator, dan seluruh aturannya ditangkap oleh satu `except ValueError`.
- Loop utama menangkap `Dibatalkan` dan `DatabaseUnavailable`, lalu menampilkan menu kembali.

**4. Test Otomatis (`feature/tests`)**

- `tests/test_cashier.py` memuat enam skenario wajib `PRD.md` §7 W12: jumlah 2 berhasil, jumlah 0 ditolak, jumlah negatif ditolak, stock kurang ditolak, produk tidak ditemukan ditolak, dan basis data tidak tersedia ditangani.
- Test regresi menjaga materi Minggu 02–11 agar tidak rusak oleh perubahan berikutnya.
- Kegagalan diperiksa dengan susunan `try` / `except` / `else`, sehingga test tidak lolos ketika aturan justru tidak bekerja.
- `main()` menjalankan seluruh function `test_*`, mencetak `PASS`, `FAIL`, atau `ERROR`, dan mengembalikan status keluar.
- Test basis data memakai `tempfile.TemporaryDirectory()` sehingga tidak menyentuh `data/cashier.db`.

## Hasil Pengujian Minggu 04

Program diuji menggunakan perintah `python main.py` atau `python3 main.py`.

Hasil yang diharapkan:

- Produk biasa menampilkan nama produk.
- Produk makanan menampilkan nama dan tanggal kedaluwarsa.
- Produk digital menampilkan nama dan keterangan produk digital.
- Subtotal 3 Roti dengan harga Rp7.000 per unit menghasilkan `21000`.
- Harga produk tidak dapat diubah melalui assignment langsung ke `price`.
- Harga negatif ditolak.
- Pengurangan stok melebihi persediaan ditolak.
- Stok Roti berubah dari 8 menjadi 5 setelah dikurangi 3.

## Hasil Pengujian Minggu 05

Program diuji menggunakan perintah `python main.py` atau `python3 main.py`.

Hasil yang diharapkan:

- Katalog dapat menyimpan produk biasa, produk makanan, dan produk digital.
- Produk dapat ditampilkan melalui method `all()`.
- Produk dapat diambil berdasarkan kode menggunakan `get()`.
- Kode yang tidak tersedia menghasilkan `None`.
- Pencarian nama tidak membedakan huruf besar dan kecil, misalnya `teh` dan `TEH`.
- Pencarian dapat menghasilkan beberapa produk, satu produk, atau tidak menemukan produk.
- Produk dapat dihapus menggunakan `remove()`.
- Penghapusan kode yang tidak tersedia tidak menghentikan program.

## Hasil Pengujian Minggu 06

Program diuji menggunakan perintah `python main.py` atau `python3 main.py`.

Hasil yang diharapkan:

- Antrean menerima tiga order melalui `enqueue()`.
- Pemanggilan `dequeue()` menghasilkan order sesuai urutan masuknya, yaitu `ORD-001`, `ORD-002`, lalu `ORD-003`.
- Pemanggilan `dequeue()` ketika antrean kosong menghasilkan `None`.
- Riwayat menerima tiga tindakan melalui `push()`.
- Pemanggilan `pop()` menghasilkan tindakan dalam urutan terbalik dari urutan masuknya.
- Tindakan terakhir yang dilakukan menjadi tindakan pertama yang diambil dari riwayat.
- Pemanggilan `pop()` ketika riwayat kosong menghasilkan `None`.
- Katalog, antrean, dan riwayat dapat digunakan secara terpisah tanpa saling mengimpor.

## Hasil Pengujian Minggu 07

Program diuji menggunakan perintah `python main.py` atau `python3 main.py`.

Hasil yang diharapkan:

- Produk berhasil dimuat dari `data/products.csv`.
- Data produk menampilkan kode, nama, harga, dan stok yang sesuai.
- Berkas produk yang tidak ditemukan ditangani tanpa menghentikan program.
- Nilai harga dan stok dibaca sebagai integer.
- Penjualan Indomie sebanyak 3 unit mengurangi stok dari `20` menjadi `17` pada pengujian pertama dengan data awal.
- Perubahan stok disimpan ke `data/products.csv`.
- Order penjualan disimpan ke `data/orders.json`.
- Pembacaan ulang melalui repository baru menghasilkan stok yang sama dengan nilai setelah penjualan.
- Ketika program dijalankan kembali, stok melanjutkan nilai terakhir yang tersimpan.
- Berkas CSV memiliki header kolom dan tidak berisi baris kosong tambahan.
- Data order tersimpan dalam JSON dengan indentasi empat spasi.
- Akses berkas hanya dilakukan melalui lapisan `repositories/`; folder `models/` dan `services/` tidak mengakses CSV atau JSON secara langsung.

### Perintah Verifikasi Minggu 07

```bash
python main.py
```

Memeriksa isi data produk:

```bash
cat data/products.csv
```

Memeriksa isi data order:

```bash
cat data/orders.json
```

Memastikan kode di `models/` dan `services/` tidak mengakses berkas secara langsung:

```bash
grep -rn "open(\|csv\|json" models/ services/
```

Perintah terakhir diharapkan tidak menghasilkan keluaran.

## Hasil Pengujian Minggu 08

Data dikembalikan ke keadaan awal sebelum program dijalankan, karena program mengubah `data/products.csv` dan `data/orders.json`.

```bash
git checkout -- data/
python main.py
```

Jika lingkungan menggunakan perintah `python3`, jalankan `python3 main.py`.

Hasil yang diharapkan:

- Program berjalan sampai selesai tanpa traceback.
- Bagian Minggu 02–03: `subtotal(2)` menghasilkan `6000`; assignment langsung ke `price` ditolak; `change_price()` menolak harga negatif; `reduce_stock(999)` menghasilkan `Insufficient stock`.
- Bagian Minggu 04: satu loop menampilkan tiga deskripsi berbeda untuk `Product`, `FoodProduct`, dan `DigitalProduct`.
- Bagian Minggu 07: `Dimuat dari data/products.csv : 4 produk`, dan berkas yang tidak ada menghasilkan `[]`.
- Bagian Minggu 05: `get('P999')` menghasilkan `None`; `search('teh')` dan `search('TEH')` menghasilkan dua produk; `search('kopi')` menghasilkan `[]`.
- Bagian Minggu 06: queue mengeluarkan `A B C`, stack mengeluarkan `C B A`, dan keduanya menghasilkan `None` saat kosong.
- Alur penuh: stok Indomie `20`, setelah jual 3 menjadi `17` dan tersimpan, dibaca ulang tetap `17`, dan `Order tersimpan  : 1 order`.
- Perintah pencarian batas lapisan tidak menghasilkan keluaran.

Setelah demonstrasi, data dipulihkan dengan `git checkout -- data/`.

### Perintah Verifikasi Minggu 08

```bash
git tag -l
git status --short
```

`git tag -l` menampilkan tag `week-01` sampai `week-07` (dan `week-08-uts` setelah Pull Request di-merge). `git status --short` tidak menampilkan folder `data/` setelah data dipulihkan.

## Hasil Pengujian Minggu 09

Basis data dibangun ulang terlebih dahulu agar angka stok dapat diperkirakan, karena `data/cashier.db` tidak ter-commit dan isinya adalah sisa dari jalannya yang terakhir. Pastikan juga `data/products.csv` berisi data awal.

```bash
git checkout -- data/
rm data/cashier.db
python3 -m scripts.init_db
python3 main.py
```

Pada Windows PowerShell, gunakan `del data\cashier.db` sebagai pengganti `rm data/cashier.db`.

Hasil yang diharapkan:

- `scripts.init_db` mencetak empat baris: skema dibuat dari `data/schema.sql`, `4 produk dimigrasikan dari data/products.csv`, `Total produk di database: 4`, dan `Database siap: data/cashier.db`.
- `main.py` berjalan sampai selesai tanpa traceback dan memuat empat produk dari `data/cashier.db`.
- `repository.get('P001')` menghasilkan `Indomie`, dan `repository.get('P999')` menghasilkan `None` tanpa error.
- `catalog.get('P002')` dan `catalog.search('teh')` dari Minggu 05 tetap berfungsi.
- Penjualan Indomie sebanyak 3 unit mengurangi stok dari `20` menjadi `17`.
- Order tersimpan sebagai `ORD-001` dengan total `9000`.
- Pembacaan ulang melalui koneksi baru menghasilkan stok `17`, `Jumlah order tersimpan : 1`, dan `Order terakhir : ORD-001 QUEUED dengan 1 item`.
- Bagian penutup menyatakan bahwa yang berubah adalah `repositories/`, dan yang tetap adalah `models/` serta `services/`.
- Menghapus `data/cashier.db` lalu menjalankan `python3 -m scripts.init_db` menghasilkan basis data yang sama.
- `data/cashier.db` tidak muncul pada `git status` karena tercakup `.gitignore` sejak Minggu 08.

### Perintah Verifikasi Minggu 09

Memastikan `models/` dan `services/` tidak berubah dibandingkan checkpoint sebelumnya:

```bash
git diff week-08-uts --stat -- models services
```

Memastikan `models/` dan `services/` tidak mengandung kode SQL:

```bash
grep -rn "sqlite3\|SELECT\|INSERT" models/ services/
```

Memastikan tidak ada f-string di dalam query:

```bash
grep -rn 'execute(f' repositories/ scripts/
```

Ketiga perintah di atas diharapkan tidak menghasilkan keluaran.

## Hasil Pengujian Minggu 10

Basis data dibangun ulang terlebih dahulu agar angka stok sesuai data awal.

```bash
python3 -m scripts.init_db
python3 main.py
```

Pada Windows PowerShell, gunakan `python` sebagai pengganti `python3`.

Hasil yang diharapkan:

- Menu bernomor 1 sampai 6 dan 0 tampil, dan tampil kembali setelah setiap pekerjaan selesai.
- Pilihan `1` menampilkan empat produk dengan kolom berbaris rapi, diakhiri `4 produk.`.
- Pilihan `2` dengan kata kunci `teh` menampilkan Teh Botol dan Teh Kotak, diakhiri `2 hasil.`.
- Kata kunci kosong menghasilkan `Kata kunci kosong.`, dan kata kunci `kopi` menghasilkan keterangan bahwa tidak ada produk yang cocok.
- Pilihan `3`, `4`, dan `5` menghasilkan `Belum tersedia. Menu ini diaktifkan pada Minggu 11.`.
- Pilihan `6` pada data awal menghasilkan `Belum ada order dalam antrean.`.
- Pilihan yang tidak dikenal, huruf, dan masukan kosong ditolak dengan pesan, dan program tetap berjalan.
- Pilihan `0` menghentikan program dengan `Sampai jumpa.` tanpa jejak kesalahan.
- `Ctrl+C` dan `Ctrl+D` menghentikan program dengan pesan, bukan dengan jejak kesalahan.
- Bila `data/cashier.db` belum dibangun, program menyebutkan perintah `python -m scripts.init_db` lalu berhenti.

### Perintah Verifikasi Minggu 10

Memastikan akses penyimpanan tetap milik lapisan `repositories/`:

```bash
grep -n "execute(\|sqlite3\|open(" main.py
```

Perintah di atas diharapkan tidak menghasilkan keluaran.

## Hasil Pengujian Minggu 11

Basis data dibangun ulang terlebih dahulu agar angka stock sesuai data awal.

```bash
python3 -m scripts.init_db
python3 main.py
```

Pada Windows PowerShell, gunakan `python` sebagai pengganti `python3`.

Sesi pertama: pilihan `3` dengan `P001` jumlah `2`, pilihan `3` dengan `P003` jumlah `1`, pilihan `4`, pilihan `5`, lalu `0`.

- `Indomie x2 masuk keranjang.` dan `Teh Kotak x1 masuk keranjang.` tampil.
- Pilihan `4` menampilkan Indomie subtotal `6000`, Teh Kotak subtotal `3500`, dan `TOTAL` `9500`.
- Pilihan `5` menghasilkan `Order ORD-001 dibuat. Total 9500.` dan `2 item masuk antrean.`.

Sesi kedua dijalankan setelah aplikasi ditutup dan dibuka kembali: pilihan `6`, pilihan `3` dengan `P004` jumlah `99`, pilihan `5`, lalu `0`.

- Pilihan `6` menampilkan `ORD-001 QUEUED total 9500 2 item` dan `1 order.`, yang membuktikan order tersimpan.
- Permintaan 99 Roti dari stock 8 ditolak dengan `Checkout dibatalkan: Roti - stock 8, diminta 99.`, dan keranjang dibiarkan utuh.

Hasil lain yang diharapkan:

- Checkout yang ditolak karena stock kurang tidak mengubah stock satu pun produk, termasuk item lain yang sebenarnya mencukupi.
- Setelah checkout berhasil, menu `1` menampilkan stock yang sudah berkurang (Indomie `18`, Teh Kotak `9`), dan angka yang sama masih terlihat setelah aplikasi dijalankan ulang.
- Keranjang kosong kembali setelah checkout berhasil.
- Checkout pada keranjang kosong, kode produk yang tidak dikenal, dan jumlah nol ditolak dengan pesan tanpa menghentikan program.
- `data/schema.sql` tidak berubah dibandingkan Minggu 10.

### Perintah Verifikasi Minggu 11

Memastikan bentuk tabel tidak berubah:

```bash
git diff week-10 week-11 --stat -- data/schema.sql
```

Memastikan tidak ada perintah SQL di `main.py`, `services/`, dan `models/`:

```bash
grep -n "execute(\|sqlite3" main.py services/ models/ -r
```

Kedua perintah di atas diharapkan tidak menghasilkan keluaran.

## Hasil Pengujian Minggu 12

Test otomatis dan program diuji dari folder utama proyek.

```bash
python3 -m tests.test_cashier
python3 main.py
```

Pada Windows PowerShell, gunakan `python` sebagai pengganti `python3`.

Hasil yang diharapkan:

- Seluruh test berstatus `PASS`, diakhiri `16/16 test lolos.`.
- Kode produk `P999` menghasilkan `Gagal: Product 'P999' not found`.
- Jumlah `abc` menghasilkan `Gagal: Quantity must be a number`.
- Jumlah `0` dan `-1` menghasilkan `Gagal: Quantity must be greater than zero`.
- Setelah setiap pesan kesalahan, menu utama tampil kembali.
- `Ctrl+D` saat diminta jumlah membatalkan menu itu saja. Pada Windows, gunakan `Ctrl+Z` lalu Enter.
- Menjalankan test tidak mengubah `data/cashier.db`.

### Perintah Verifikasi Minggu 12

Memastikan validator tidak mencetak pesan sendiri:

```bash
grep -rn "print(" utils/validators.py
```

Pada Windows PowerShell:

```powershell
Select-String -Path utils\validators.py -Pattern "print\("
```

Perintah di atas diharapkan tidak menghasilkan keluaran.

## Tujuan Pembelajaran

Melalui proyek Simple Cashier, mahasiswa diharapkan memahami dasar pemrograman Python, pemodelan produk menggunakan class, encapsulation untuk menjaga validitas data, inheritance untuk menggunakan kembali perilaku class induk, polymorphism untuk menjalankan perilaku berbeda melalui method yang sama, penggunaan list dan dictionary untuk mengelola kumpulan data, penerapan stack dan queue untuk mengatur urutan tindakan, serta file handling dan persistence untuk menyimpan data secara permanen melalui CSV dan JSON. Pada Minggu 09, mahasiswa juga diharapkan memahami perpindahan penyimpanan ke basis data SQLite, penggunaan parameterized query, dan relasi antar tabel menggunakan `FOREIGN KEY`. Pada Minggu 10, mahasiswa juga diharapkan dapat menjelaskan apa yang dikerjakan dan tidak dikerjakan `main.py` sebagai lapisan interaksi, serta alasan katalog dimuat satu kali di luar loop. Pada Minggu 11, mahasiswa juga diharapkan dapat menjelaskan mengapa `Cart` memakai list sementara `ProductCatalog` memakai dictionary, mengapa `quantity` disimpan di `CartItem` dan bukan di `Product`, mengapa total order disimpan sebagai angka, dan mengapa pemeriksaan stock dipisahkan dari pengurangannya. Pada Minggu 12, mahasiswa juga diharapkan dapat menjelaskan mengapa validator melempar kesalahan alih-alih mencetak, mengapa lapisan repository membuat jenis kesalahannya sendiri, dan apa gunanya test regresi ketika fiturnya sudah berjalan. Pada checkpoint UTS, mahasiswa juga diharapkan dapat menjelaskan rantai Class → Object → Data Structure → Repository → File tanpa membuka kode.

## Version Control

Pengembangan proyek dilakukan secara bertahap menggunakan Git dan GitHub. Setiap minggu dikerjakan melalui branch tersendiri, kemudian diajukan melalui Pull Request untuk ditinjau dan digabungkan ke branch utama sesuai alur praktikum.

Checkpoint setiap minggu menggunakan tag Git, seperti `week-02`, `week-03`, `week-04`, `week-05`, `week-06`, `week-07`, `week-08-uts`, `week-09`, `week-10`, `week-11`, dan `week-12`, sesuai tahapan yang telah diselesaikan.

Untuk Minggu 07, branch yang digunakan adalah `feature/persistence`, dengan Pull Request berjudul **Week 07 — Add CSV and JSON Persistence**.

Untuk Minggu 08, branch yang digunakan adalah `chore/uts-checkpoint`, dengan Pull Request berjudul **Week 08 — UTS Project Checkpoint**.

Untuk Minggu 09, pekerjaan dipecah menjadi dua branch berurutan, yaitu `feature/database-schema` dan `feature/database-repository`. Setiap branch ditutup dengan Pull Request-nya sendiri, dan Pull Request terakhir berjudul **Week 09 — Move Persistence to SQLite**.

Untuk Minggu 10, branch yang digunakan adalah `feature/cashier-cli`, dengan Pull Request berjudul **Week 10 — Build Cashier CLI**.

Untuk Minggu 11, pekerjaan dipecah menjadi tiga branch berurutan, yaitu `feature/cart-item`, `feature/cart-service`, dan `feature/order`. Setiap branch ditutup dengan Pull Request-nya sendiri, dan Pull Request terakhir berjudul **Week 11 — Add Cart, Payment, and Order Processing**.

Untuk Minggu 12, pekerjaan dipecah menjadi dua branch berurutan, yaitu `feature/validation` dan `feature/tests`. Setiap branch ditutup dengan Pull Request-nya sendiri, dan Pull Request terakhir berjudul **Week 12 — Add Validation and Tests**.

## Status Proyek

**Minggu 01–12: Selesai.**

Proyek telah mencakup model produk dasar, encapsulation, inheritance, polymorphism, pengelolaan katalog menggunakan list dan dictionary, pengelolaan antrean order dan riwayat tindakan menggunakan queue dan stack, serta penyimpanan data produk dan order menggunakan CSV dan JSON, yang pada Minggu 09 dipindahkan ke basis data SQLite.

Checkpoint UTS (Minggu 08) telah memeriksa ulang seluruh pekerjaan Minggu 01–07 tanpa menambah fitur baru. Pada Minggu 09, penyimpanan file diganti dengan basis data SQLite dan hanya lapisan `repositories/` yang berubah; `models/` dan `services/` tidak diubah. Pada Minggu 10, program memperoleh menu interaktif yang memanggil module yang sudah ada, dengan menu keranjang dan checkout yang baru diaktifkan pada Minggu 11. Pada Minggu 11, aplikasi dapat melayani satu transaksi utuh: keranjang, checkout yang memeriksa stock lebih dahulu, order yang tersimpan ke basis data, dan stock yang berkurang. Pada Minggu 12, aturan masukan dikumpulkan di `utils/validators.py`, kegagalan basis data dilaporkan sebagai `DatabaseUnavailable`, dan perilaku aplikasi diuji oleh `tests/test_cashier.py`. Pengembangan selanjutnya mengikuti materi dan kebutuhan pada minggu praktikum berikutnya.